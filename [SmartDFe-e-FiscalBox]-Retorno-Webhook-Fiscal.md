# Webhook Fiscal — SmartDFe / FiscalBox

## Visão Geral

O Webhook fiscal é configurado durante a **instalação e ativação** do **SmartDFe** ou **FiscalBox**. Uma vez ativo, ele notifica o PDV em tempo real sobre os eventos relacionados à emissão de documentos fiscais, eliminando a necessidade de consultas periódicas ao motor fiscal.

Cada notificação é enviada via requisição HTTP POST para a URL configurada, sempre com o mesmo envelope JSON, variando apenas o campo `evento` e o conteúdo de `dados`.

---

## Eventos Disparados

| Evento                      | Disparado quando                                                  |
|-----------------------------|-------------------------------------------------------------------|
| `nota_autorizada`           | Retorno `cStat` 100 (normal) ou -100 (contingência autorizada)   |
| `nota_rejeitada`            | Retorno `cStat` diferente de 100 ou -100                         |
| `nota_cancelada`            | Cancelamento simples ou por substituição                          |
| `contingencia_ativada`      | Motor entra em modo contingência (automático ou manual)           |
| `contingencia_desativada`   | Motor sai do modo contingência (automático ou manual)             |
| `contingencia_sincronizada` | Ciclo de reenvio de contingência concluído                        |

---

## Envelope JSON

Todos os eventos seguem a mesma estrutura de envelope:

```json
{
  "agente":    "<identificador do motor fiscal>",
  "evento":    "<nome do evento>",
  "timestamp": "<data e hora ISO 8601>",
  "versao":    "1.0",
  "dados":     { }
}
```

O conteúdo do objeto `dados` varia conforme o evento, conforme detalhado nas seções abaixo.

---

## Payloads por Evento

### `nota_autorizada`

Emitido quando a SEFAZ retorna `cStat 100` (autorização normal).

```json
{
  "agente": "SmartNFCe",
  "evento": "nota_autorizada",
  "timestamp": "2026-06-23T17:17:21",
  "versao": "1.0",
  "dados": {
    "cStat": 100,
    "chNFe": "35260629720473000145651180000000671203326858",
    "dhRecbto": "23/06/2026 17:17:20",
    "modelo": "65",
    "nNF": 67,
    "nProt": "13526000007478021"
  }
}
```

| Campo      | Descrição                              |
|------------|----------------------------------------|
| `cStat`    | Código de status da SEFAZ (100)        |
| `chNFe`    | Chave de acesso da NF-e / NFC-e        |
| `dhRecbto` | Data e hora de recebimento pela SEFAZ  |
| `modelo`   | Modelo do documento (55 = NF-e, 65 = NFC-e) |
| `nNF`      | Número da nota fiscal                  |
| `nProt`    | Número do protocolo de autorização     |

---

### `nota_emitida_contingencia`

Emitido quando a nota é gravada em contingência offline (`cStat -100`), antes da transmissão à SEFAZ.

```json
{
  "agente": "SmartNFCe",
  "evento": "nota_emitida_contingencia",
  "timestamp": "2026-06-23T17:11:17",
  "versao": "1.0",
  "dados": {
    "cStat": -100,
    "chNFe": "35260629720473000145651180000000659749434718",
    "modelo": "65",
    "nNF": 65
  }
}
```

> **Atenção:** uma nota com `cStat -100` ainda não foi autorizada pela SEFAZ. Aguarde o evento `nota_autorizada` após a sincronização da contingência.

---

### `nota_rejeitada`

Emitido quando a SEFAZ retorna um código de status diferente de 100 ou -100.

```json
{
  "agente": "SmartNFCe",
  "evento": "nota_rejeitada",
  "timestamp": "2026-06-23T17:25:03",
  "versao": "1.0",
  "dados": {
    "cStat": 778,
    "nNF": 69,
    "xMotivo": "Rejeição: Informado NCM inexistente [nItem:1]"
  }
}
```

| Campo     | Descrição                                  |
|-----------|--------------------------------------------|
| `cStat`   | Código de rejeição retornado pela SEFAZ    |
| `nNF`     | Número da nota rejeitada                   |
| `xMotivo` | Descrição textual do motivo da rejeição    |

---

### `nota_cancelada`

Emitido após um cancelamento simples ou por substituição ser processado com sucesso.

```json
{
  "agente": "SmartNFCe",
  "evento": "nota_cancelada",
  "timestamp": "2026-06-23T17:18:59",
  "versao": "1.0",
  "dados": {
    "chNFe": "35260629720473000145651180000000661414796598"
  }
}
```

---

### `contingencia_ativada`

Emitido quando o motor entra em modo contingência, seja por falha de comunicação (automático) ou por ação do operador via dashboard (manual).

```json
{
  "agente": "SmartNFCe",
  "evento": "contingencia_ativada",
  "timestamp": "2026-06-23T17:14:21",
  "versao": "1.0",
  "dados": {
    "motivo": "Dashboard local"
  }
}
```

---

### `contingencia_desativada`

Emitido quando o motor retorna ao modo online, encerrando o período de contingência.

```json
{
  "agente": "SmartNFCe",
  "evento": "contingencia_desativada",
  "timestamp": "2026-06-23T17:14:21",
  "versao": "1.0",
  "dados": {
    "motivo": "Dashboard local"
  }
}
```

---

### `contingencia_sincronizada`

Emitido ao final de cada ciclo de reenvio das notas emitidas em contingência, informando quantas foram sincronizadas e quantas ainda aguardam transmissão.

```json
{
  "agente": "SmartNFCe",
  "evento": "contingencia_sincronizada",
  "timestamp": "2026-06-23T17:18:31",
  "versao": "1.0",
  "dados": {
    "sincronizadas": 0,
    "ainda_pendentes": 1
  }
}
```

| Campo              | Descrição                                              |
|--------------------|--------------------------------------------------------|
| `sincronizadas`    | Quantidade de notas transmitidas com sucesso neste ciclo |
| `ainda_pendentes`  | Quantidade de notas que ainda aguardam transmissão     |

---

## Observações

- O campo `agente` identifica o módulo emissor (ex.: `SmartNFCe`, `SmartNFe`, `FiscalBox`).
- O campo `versao` indica a versão do contrato do payload. Mudanças de versão serão comunicadas antecipadamente.
- O PDV deve responder com HTTP `200` para confirmar o recebimento. Falhas de entrega poderão gerar retentativas conforme a política configurada no motor.

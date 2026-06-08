# API FiscalBox — Documentação de Integração

## Visão Geral

API responsável pela comunicação com o software **SmartDFe** e o dispositivo **FiscalBox** para emissão e gerenciamento de documentos fiscais.

| Versão | Base URL |
|--------|----------|
| Software (SmartDFe) | `http://localhost:3001` |
| Hardware (FiscalBox) | `http://[IP_FISCALBOX]:3001` |

> **Exemplo:** `http://192.168.0.19:3001` — utilize o IP configurado na sua rede.

---

## Retornos

As respostas dos endpoints retornam um JSON com o campo `cStat`, que é o código de status oficial da Sefaz. Recomenda-se utilizar os campos `xMotivo` e `data` para entender rejeições e o conteúdo da resposta.

Referências úteis:

- [Campos JSON disponíveis no retorno do emissor](https://github.com/ElginDeveloperCommunity/SmartDFeElgin/wiki/%5BSmartDFe-e-FiscalBox%5D-Campos-Json-Retorno-Emissor)
- [Tabela de retornos Sefaz](https://github.com/ElginDeveloperCommunity/SmartDFeElgin/wiki/%5BSmartDFe%5D-Tabela-de-Retornos)

---

## Endpoints

### 1. EmitirNota

Envia o XML de uma NFC-e ou NF-e para emissão.

**Método:** `POST`

**URL:**
`http://192.168.0.19:3001/api/v1/nfce/xml/uuid`

**Headers:**

```
Content-Type: multipart/form-data
```

**Body (form-data):**

| Campo | Tipo             | Obrigatório | Descrição                                                                     |
| ----- | ---------------- | ----------- | ----------------------------------------------------------------------------- |
| xml   | Arquivo ou Texto | Sim         | Pode ser enviado como um arquivo `.xml` ou como o conteúdo XML em texto puro. |
| uuid  | String           | Sim         | Identificador único da requisição.                                            |

**Exemplo 1 – Envio de arquivo**

* Chave: `xml`
* Tipo: `File`
* Valor: `nota.xml`

**Exemplo 2 – Envio de XML em texto**

* Chave: `xml`
* Tipo: `Text`
* Valor:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<NFe>
    ...
</NFe>
```

**Resposta:**
Retorna o resultado do processamento contendo o código de status (`cStat`), mensagem de retorno e demais informações da NFC-e/NF-e emitida ou rejeitada.

---

### 2. ConsultarNota

Consulta o status de uma NFC-e pela chave de acesso.

- **Método:** `GET`
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/{{Chave NFCE}}`

**Resposta:** Retorna o `cStat` com o resultado e os dados pertinentes ao documento fiscal.

---

### 3. CancelarNota

Cancela uma NFC-e autorizada.

- **Método:** `POST`
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/{{Chave NFCE}}/cancel`
- **Body (JSON):**

```json
{
  "justificativa": "cancelado pelo emissor",
  "protocolo": "135250001475224"
}
```

**Resposta:** Retorna o `cStat` com o resultado e os dados pertinentes ao cancelamento.

---

### 4. CancelamentoPorSubstituição

Cancela a NFC-e substituindo por outra nota.

- **Método:** `POST`
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/{{Chave NFCE}}/cancellationBySubstitution`
- **Body (JSON):**

```json
{
  "chCFeRef": "Chave da chCFeRef",
  "tpAutor": 3,
  "xJust": "emitida com erro 'Justificativa'"
}
```

**Resposta:** Retorna o `cStat` com o resultado e os dados pertinentes ao documento fiscal.

---

### 5. CartaDeSubstituição

Emite uma Carta de Correção Eletrônica (CC-e).

- **Método:** `POST`
- **URL:** `http://192.168.0.19:3001/api/v1/nfe/{{Chave NFCE}}/electronicCorrectionLetter`
- **Body (JSON):**

```json
{
  "xCorrecao": "ncm invalido"
}
```

**Resposta:** Retorna o `cStat` com o resultado e os dados pertinentes ao documento fiscal.

---

### 6. InutilizarNumeracao

Solicita a inutilização de numeração de notas não utilizadas.

- **Método:** `POST`
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/discard`
- **Body (JSON):**

```json
{
  "ano": "25",
  "cnpj": "63238976000117",
  "justificativa": "Justificativa da inutilizacao",
  "numeroFinal": 29364,
  "numeroInitial": 29364,
  "serie": 102,
  "tpAmb": 2,
  "uf": "29"
}
```

**Resposta:** Retorna o `cStat` com o resultado e os dados pertinentes à numeração inutilizada.

---

### 7. ProcessamentoContingencia

Consulta notas emitidas em contingência.

- **Método:** `GET`
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/processamentocontigencia`

**Resposta:** Retorna os documentos processados em contingência pelo SmartDFe ou FiscalBox. A execução apaga o histórico.

---

### 8. ConsultarStatusUUID

Consulta o status da emissão por UUID. Armazena as 100 últimas emissões.

- **Método:** `GET`
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/authorization/status/uuid`

**Resposta:** Retorna os dados completos da transação pelo UUID enviado (emissão, rejeição, contingência, etc.).

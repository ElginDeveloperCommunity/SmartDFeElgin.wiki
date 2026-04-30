# API FiscalBox 

## Visão Geral

API responsável pela comunicação com o software SmartDFe e o dispositivo FiscalBox para emissão e gerenciamento de documentos fiscais.

Quando utilizar a versão software - SmartDFe  :🌐 Base URL http://localhost:3001

Quando utilizar a versão hardware - FiscalBox :🌐 Base URL http://[IP_FISCALBOX]:3001

ℹ️ **Exemplo:** `http://192.168.0.19:3001`
Utilize o IP configurado na sua rede.

---

## Autenticação

- **Tipo:** Bearer Token

Token deve ser solicitado para o time de suporte no📱 +55 11 99851-9559 — selecione a opção 2

---

## Endpoints

### 1. EmitirNota

**Função**
Envia o XML de uma NFCe e NFe para emissão.

**Requisição**
- **Método:** POST
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/xml/uuid`
- **Headers:**
  - `Authorization: Bearer {{Token}}`
  - `Content-Type: multipart/form-data`
- **Body:**
  - `xml`: Arquivo `.xml` da NFC-e.
  - `uuid`: Identificador único.

**Resposta**
- `200 OK` → Retorna a chave da NFCe (chNFe) e status da emissão.

---

### 2. ConsultarNota

**Função**
Consulta o status de uma NFC-e pela chave.

**Requisição**
- **Método:** GET
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/{{Chave NFCE}}`

**Resposta**
- Retorna os dados completos da NFCe (XML autorizado, protocolo, status).

---

### 3. CancelarNota

**Função**
Cancela uma NFC-e autorizada.

**Requisição**
- **Método:** POST
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/{{Chave NFCE}}/cancel`
- **Body (JSON):**
```json
{
  "justificativa": "cancelado pelo emissor",
  "protocolo": "135250001475224"
}
```

**Resposta**
- Confirmação do cancelamento com protocolo da SEFAZ.

---

### 4. CancelamentoPorSubstituicao

**Função**
Cancela a NFC-e substituindo por outra nota.

**Requisição**
- **Método:** POST
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/{{Chave NFCE}}/cancellationBySubstitution`
- **Body (JSON):**
```json
{
  "chCFeRef": "Chave da chCFeRef",
  "tpAutor": 3,
  "xJust": "emitida com erro 'Justificativa'"
}
```

---

### 5. CartaDeSubstituição

**Função**
Emite uma Carta de Correção Eletrônica (CC-e).

**Requisição**
- **Método:** POST
- **URL:** `http://192.168.0.19:3001/api/v1/nfe/{{Chave NFCE}}/electronicCorrectionLetter`
- **Body (JSON):**
```json
{
  "xCorrecao": "ncm invalido"
}
```

---

### 6. InutilizarNumeracao

**Função**
Solicita a inutilização de numeração de notas não utilizadas.

**Requisição**
- **Método:** POST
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

---

### 7. ProcessamentoContingencia

**Função**
Consulta notas emitidas em contingência.

**Requisição**
- **Método:** GET
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/processamentocontigencia`

---

### 8. ConsultarStatusUUID

**Função**
Consulta o status da emissão por uuid, armazena as 100 últimas emissões.

**Requisição**
- **Método:** GET
- **URL:** `http://192.168.0.19:3001/api/v1/nfce/authorization/status/uuid`

**Resposta**
- Retorna os dados completos da transação pelo uuid enviado, seja emissão, rejeição, contingência, etc.

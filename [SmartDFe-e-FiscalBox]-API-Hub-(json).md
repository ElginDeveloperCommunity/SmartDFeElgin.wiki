# Documentação e Integração: SmartDFe API Hub - json
Colecao completa da API nativa do SmartDFe Hub (porta 8780). NFC-e (mod 65) e NF-e (mod 55): emitir, simular, consultar, XML, DANFE, cancelar, inutilizar e eventos.

# Visão Geral

API responsável pela comunicação com o **SmartDFe** e o **FiscalBox**, permitindo a emissão e o gerenciamento de documentos fiscais.

## URL Base

| Ambiente | URL Base |
|----------|----------|
| **Software (SmartDFe)** | `http://localhost:3001` |
| **Hardware (FiscalBox)** | `http://[IP_FISCALBOX]:3001` |

**Exemplo:**

```text
http://192.168.0.19:3001 - > Substitua `IP_FISCALBOX` pelo endereço IP configurado do FiscalBox na sua rede local.

```

**Formato de Envio (Payload)**

Esta API foi projetada para receber requisições utilizando exclusivamente o formato **JSON**. 
Os dados de emissão devem ser enviados diretamente no corpo da requisição (`body`) em formato bruto (`raw`), utilizando o cabeçalho `Content-Type: application/json`.


Variaveis de ambiente:

- base = [http://127.0.0.1:8780/api/v1](http://127.0.0.1:8780/api/v1)
    
- token = seu token (multi-empresa)
    
- chave = preenchida automaticamente pelo 'emitir' (via test script)
    

Contrato: {{base}}/openapi.json | Docs: {{base}}/docs

## Guia de Integração Rápida
**1. Primeiro Passo:** A primeira ação obrigatória é **Configurar o Emitente** (`/config/emitente`). Sem isso, as emissões não funcionarão.

**2. Fluxo Principal:** A partir da configuração do emitente, você já pode seguir para a emissão de notas (NFC-e ou NF-e).

**3. Funcionalidades Opcionais:** Endpoints referentes a **SMTP**, **Webhook** e **Serviços** são complementares.

---

## Categoria: 1. Configuração

### Sub-categoria: Utilidades

### Capacidades da API

**Método:** `GET` | **Endpoint:** `{{base}}/capacidades`

Retorna os recursos e capacidades suportados pelo SmartDFe Hub, como status de serviços e módulos habilitados.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/capacidades' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Health Check

**Método:** `GET` | **Endpoint:** `{{base}}/health`

Verifica a saúde e disponibilidade da API e seus serviços dependentes.

Retorna o status atual de operação do sistema.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/health'
```

---
### Contrato OpenAPI

**Método:** `GET` | **Endpoint:** `{{base}}/openapi.json`

Retorna o contrato completo da API no formato OpenAPI (Swagger), contendo a especificação técnica de todos os endpoints disponíveis.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/openapi.json'
```

---
### Sub-categoria: Configurar Emitente

### Configurar Emitente

**Método:** `POST` | **Endpoint:** `{{base}}/config/emitente`

Cadastra ou atualiza os dados da empresa emitente (CNPJ, Inscrição Estadual, Endereço, etc) associada ao token de acesso.

Os dados fiscais e de endereço devem ser precisos, pois serão validados pela SEFAZ.

### Exemplo de Body
```json
{
  "emitente": {
    "CEP": "03679000",
    "CNPJ": "29720473000145",
    "CRT": "1",
    "IE": "128237060114",
    "UF": "SP",
    "cMun": "3550308",
    "cPais": "1058",
    "cUF": "35",
    "fone": "",
    "nro": "871",
    "xBairro": "VILA SAO FRANCISCO (ZONA LESTE)",
    "xCpl": "",
    "xFant": "29.720.473 FERNANDA SERAFIM ABRANTES",
    "xLgr": "RUA JOAO JOSE DE QUEIROZ",
    "xMun": "SAO PAULO",
    "xNome": "29.720.473 FERNANDA SERAFIM ABRANTES",
    "xPais": "Brasil"
  },
  "status": "ok"
}
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/config/emitente' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "emitente": {
    "CEP": "03679000",
    "CNPJ": "29720473000145",
    "CRT": "1",
    "IE": "128237060114",
    "UF": "SP",
    "cMun": "3550308",
    "cPais": "1058",
    "cUF": "35",
    "fone": "",
    "nro": "871",
    "xBairro": "VILA SAO FRANCISCO (ZONA LESTE)",
    "xCpl": "",
    "xFant": "29.720.473 FERNANDA SERAFIM ABRANTES",
    "xLgr": "RUA JOAO JOSE DE QUEIROZ",
    "xMun": "SAO PAULO",
    "xNome": "29.720.473 FERNANDA SERAFIM ABRANTES",
    "xPais": "Brasil"
  },
  "status": "ok"
}'
```

---
### Consultar Configuração do Emitente

**Método:** `GET` | **Endpoint:** `{{base}}/config/emitente`

Retorna os dados cadastrais da empresa emitente atual vinculada ao token.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/config/emitente' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Sub-categoria: Webhook 

### Configurar Webhook

**Método:** `POST` | **Endpoint:** `{{base}}/webhook`

Define a URL de Webhook para recebimento de notificações assíncronas do SmartDFe Hub, como retornos da Sefaz (autorização, rejeição, etc).

Você deve enviar no body (JSON) a URL que receberá os POSTs de notificação.

### Exemplo de Body
```json
{
    "Agent version": "01.03.48",
    "ativo": true,
    "command": "",
    "retryMax": 3,
    "secret": "",
    "timeoutMs": 5000,
    "url": "http://127.0.0.1:8780/api/v1/webhook/inbound/"
}
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/webhook' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
    "Agent version": "01.03.48",
    "ativo": true,
    "command": "",
    "retryMax": 3,
    "secret": "",
    "timeoutMs": 5000,
    "url": "http://127.0.0.1:8780/api/v1/webhook/inbound/"
}'
```

---
### Consultar Configuração de Webhook

**Método:** `GET` | **Endpoint:** `{{base}}/webhook`

Retorna a URL do Webhook atualmente configurada no sistema para o token ativo.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/webhook' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Sub-categoria: SMTP (OPCIONAL)

### Consultar Configuração SMTP

**Método:** `GET` | **Endpoint:** `{{base}}/smtp`

Retorna as configurações atuais do servidor SMTP utilizado para envio automático de e-mails de notas autorizadas.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/smtp' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Configurar SMTP

**Método:** `POST` | **Endpoint:** `{{base}}/smtp`

Configura as credenciais e parâmetros do servidor SMTP (como Host, Porta, Usuário e Senha) para o envio de e-mails com XML e PDF para os clientes.

#### Body

O body em formato JSON deve conter os parâmetros de envio de email conforme o exemplo fornecido.

### Exemplo de Body
```json
{
  "smtp_host":       "smtp.gmail.com",                  // Endereço do servidor SMTP
  "smtp_porta":      465,                               // numero da porta configurada no smtp
  "smtp_usuario":    "botautomacaopedidos@gmail.com",   // Usuário no servidor SMTP
  "smtp_senha":      "****",                            // App Password
  "smtp_tls":        false,                             // Conexão TLS
  "remetente_email": "botautomacaopedidos@gmail.com",   // E-mail remetente
  "remetente_nome":  "Empresa Fiscal",                  // Nome exibido no e-mail
  "assunto":         "Sua NFC-e nº {nNF}",              // Assunto
  "ativo":           true                               //SMTP Está habilitada?
}
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/smtp' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "smtp_host":       "smtp.gmail.com",
  "smtp_porta":      465,
  "smtp_usuario":    "botautomacaopedidos@gmail.com",
  "smtp_senha":      "****",
  "smtp_tls":        false,
  "remetente_email": "botautomacaopedidos@gmail.com",
  "remetente_nome":  "Empresa Fiscal",
  "assunto":         "Sua NFC-e nº {nNF}",
  "ativo":           true
}'
```

---
## Categoria: 2. NFC-e (mod 65)

### Emitir NFC-e

**Método:** `POST` | **Endpoint:** `{{base}}/nfce`

Emite uma **Nota Fiscal de Consumidor Eletrônica (NFC-e)** através da API SmartDFe Hub.

---

### Headers

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

---

### Exemplo de Body

O corpo da requisição deve ser enviado em JSON com os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `ref` | string | Referência única do pedido. Suporta a variável dinâmica `{{$timestamp}}` para garantir unicidade. |
| `ambiente` | string | Ambiente de emissão. Use `homologacao` para testes ou `producao` para emissão real. |
| `itens` | array | Lista de itens da nota fiscal. |
| `pagamentos` | array | Lista de formas de pagamento. |

#### Objeto `itens[]`

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `descricao` | string | Descrição do produto. |
| `quantidade` | number | Quantidade do item. |
| `valor_unitario` | number | Valor unitário do item. |
| `ncm` | string | Código NCM (Nomenclatura Comum do Mercosul) do produto. |
| `cfop` | string | Código Fiscal de Operações e Prestações (CFOP). |
| `gtin` | string | Código de barras GTIN do produto. Use `"SEM GTIN"` quando não houver. |
| `tributacao.icms.csosn` | string | Código de Situação da Operação no Simples Nacional (CSOSN). |

#### Objeto `pagamentos[]`

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `forma` | string | Forma de pagamento (ex: `dinheiro`, `cartao_credito`, `cartao_debito`, `pix`). |
| `valor` | number | Valor pago nesta forma de pagamento. |

---

### Exemplo de Body

``` json
{
  "ref": "PEDIDO-{{$timestamp}}",
  "ambiente": "homologacao",
  "itens": [
    {
      "descricao": "REFRIGERANTE LATA 350ML",
      "quantidade": 1,
      "valor_unitario": 5.0,
      "ncm": "22021000",
      "cfop": "5102",
      "gtin": "SEM GTIN",
      "tributacao": { "icms": { "csosn": "102" } }
    }
  ],
  "pagamentos": [
    { "forma": "dinheiro", "valor": 5.0 }
  ]
}

 ```

---

### Resposta de Sucesso

Quando a NFC-e é autorizada, a resposta contém o campo `status` com o valor `"autorizado"` e o campo `chave` com a chave de acesso da nota. A chave é automaticamente salva na variável de coleção `chave` pelo script de testes.

``` json
{
    "certificado": {
        "dias_para_vencer": 163,
        "validade": "2027-01-15 12:39:25"
    },
    "chave": "35260829720473000145650270000013461232717455",
    "contingencia": {
        "pendentes": 0
    },
    "id": "NFE-1785870087",
    "licenca": {
        "validade": "Perpetual"
    },
    "links": {
        "pdf": "/api/v1/nfce/35260829720473000145650270000013461232717455/pdf",
        "xml": "/api/v1/nfce/35260829720473000145650270000013461232717455/xml"
    },
    "numero": "1346",
    "protocolo": "13526000009074823",
    "ref": "NFE-1785870087",
    "sefaz": {
        "codigo": "100",
        "mensagem": "Autorizado o uso da NF-e"
    },
    "status": "autorizado",
    "tempo": {
        "Tempo comando(ms)": "467",
        "Tempo médio SEFAZ(ms)": "396"
    },
    "tipo": "nfce"
}

 ```

---

### Scripts de Teste

Após a resposta, o script de testes executa automaticamente:

- Salva o valor de `chave` na variável de coleção `chave` (se presente na resposta).
    
- Valida que o campo `status` da resposta é igual a `"autorizado"`.

### Exemplo de Body
```json
{
  "ref": "NFE-{{$timestamp}}",
  "ambiente": "homologacao",
  "itens": [
    {
      "descricao": "Bolo de Limão",
      "quantidade": 2.0,
      "valor_unitario": 2.86,
      "ncm": "22030000",
      "cfop": "5102",
      "gtin": "SEM GTIN",
      "tributacao": {
        "origem": 0,
        "icms": {
          "csosn": "400",
          "modalidade_base": 0
        },
        "pis": {
          "cst": "99",
          "aliquota": 1.65
        },
        "cofins": {
          "cst": "01",
          "aliquota": 7.6
        },
        "ibs_cbs": {
  "cst": "000",
  "cClassTrib": "000001",
  "gIBSUF": {
    "pIBSUF": 0.10,
    "pRedAliq": 50.00
  },
  "gCBS": {
    "pCBS": 0.45,
    "pRedAliq": 50.00
  }
}
      }
    }
  ],
  "pagamentos": [
    {
      "forma": "debito",
      "valor": 5.72,
      "bandeira": "01",
      "cnpj_credenciadora": "45984642000100",
      "autorizacao": "123456",
      "integrado": true
    }
  ]
}
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "ref": "NFE-123456789",
  "ambiente": "homologacao",
  "itens": [
    {
      "descricao": "Bolo de Limão",
      "quantidade": 2.0,
      "valor_unitario": 2.86,
      "ncm": "22030000",
      "cfop": "5102",
      "gtin": "SEM GTIN",
      "tributacao": {
        "origem": 0,
        "icms": { "csosn": "400", "modalidade_base": 0 },
        "pis": { "cst": "99", "aliquota": 1.65 },
        "cofins": { "cst": "01", "aliquota": 7.6 }
      }
    }
  ],
  "pagamentos": [
    {
      "forma": "debito",
      "valor": 5.72,
      "bandeira": "01",
      "cnpj_credenciadora": "45984642000100",
      "autorizacao": "123456",
      "integrado": true
    }
  ]
}'
```

---
### Cancelar NFC-e
**Método:** `POST`  
**URL:** `{{base}}/nfce/{{chave}}/cancelamento`

Cancela uma **NFC-e (Nota Fiscal de Consumidor Eletrônica – mod. 65)** previamente autorizada pela SEFAZ.

#### Pré-requisitos

- A NFC-e deve estar com status **autorizado**.
    
- O cancelamento deve ser solicitado dentro do prazo legal permitido pela SEFAZ (geralmente 30 minutos após a autorização, podendo variar por UF).
    
- A variável `{{chave}}` deve conter a chave de acesso (44 dígitos) da NFC-e a ser cancelada. Ela é preenchida automaticamente pelo script de teste da requisição **Emitir NFC-e**.
    

#### Autenticação

Utiliza Bearer Token herdado da coleção. Certifique-se de que a variável `{{token}}` está configurada no ambiente ativo.

#### URL

`POST {{base}}/nfce/{{chave}}/cancelamento`

| Variável | Descrição |
| --- | --- |
| `{{base}}` | URL base da API (ex.: `http://127.0.0.1:8780/api/v1`) |
| `{{chave}}` | Chave de acesso de 44 dígitos da NFC-e |

#### Body (JSON)

``` json
{
  "justificativa": "cancelamento de teste via colecao postman"
}

 ```

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `justificativa` | string | Sim | Motivo do cancelamento. Mínimo de 15 caracteres conforme exigência da SEFAZ. |

#### Respostas esperadas

| Status | Descrição |
| --- | --- |
| `200 OK` | Cancelamento registrado com sucesso na SEFAZ. |
| `400 Bad Request` | Dados inválidos ou justificativa fora do padrão. |
| `422 Unprocessable Entity` | NFC-e não elegível para cancelamento (prazo expirado, status inválido, etc.). |

### Exemplo de retorno (200 OK)

``` json
{
  "chave": "35260829720473000145650270000013451235796910",
  "protocolo": "13526000009074374",
  "sefaz": {
    "codigo": "135",
    "mensagem": "Evento registrado e vinculado a NF-e"
  },
  "status": "cancelado",
  "tipo": "nfce"
}

 ```

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `chave` | string | Chave de acesso de 44 dígitos da NFC-e cancelada. |
| `protocolo` | string | Número do protocolo de registro do evento na SEFAZ. |
| `sefaz.codigo` | string | Código de retorno da SEFAZ. `135` indica evento registrado com sucesso. |
| `sefaz.mensagem` | string | Mensagem descritiva do retorno da SEFAZ. |
| `status` | string | Status final da NFC-e após o processamento. Esperado: `cancelado`. |
| `tipo` | string | Tipo do documento fiscal. Valor fixo: `nfce`. |

> **Sugestão de tratamento:** Capture os campos `sefaz.codigo`, `sefaz.mensagem` e `status` para validar se o cancelamento foi concluído com sucesso ou para identificar possíveis falhas no processamento. 
  

#### Observações

- Após o cancelamento, a NFC-e não pode ser reativada.
    
- O evento de cancelamento é transmitido à SEFAZ e o XML do evento fica disponível para consulta.
    
- Para cancelar uma **NF-e (mod. 55)**, utilize a requisição **Cancelar NF-e** (`POST {{base}}/nfe/{{chave}}/cancelamento`).

### Exemplo de Body
```json
{ "justificativa": "cancelamento de teste via colecao postman" }
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/SUA_CHAVE_AQUI/cancelamento' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "justificativa": "cancelamento de teste via colecao postman"
}'
```

---
### Inutilizar Faixa de Numeração NFC-e

**Método:** `POST` | **Endpoint:** `{{base}}/nfce/inutilizacao`

Este endpoint realiza a **inutilização de uma faixa de números de série de NFC-e** junto à SEFAZ. Utilize-o quando determinados números de uma série não forem utilizados e precisarem ser inutilizados para manter a sequência fiscal correta.

---

#### Método e URL

```
POST {{base}}/nfce/inutilizacao
```

---

#### Cabeçalhos

| Chave          | Valor            |
|----------------|------------------|
| Content-Type   | application/json |

---

#### Corpo da Requisição (JSON)

```json
{
  "serie": 1,
  "inicial": 900,
  "final": 902,
  "justificativa": "inutilizacao de teste via colecao postman"
}
```

#### Descrição dos Campos

| Campo          | Tipo    | Descrição                                                                 |
|----------------|---------|---------------------------------------------------------------------------|
| `serie`        | inteiro | Número da série da NFC-e a ser inutilizada.                               |
| `inicial`      | inteiro | Número inicial da faixa de numeração a ser inutilizada.                   |
| `final`        | inteiro | Número final da faixa de numeração a ser inutilizada.                     |
| `justificativa`| string  | Texto com a justificativa da inutilização (mínimo de 15 caracteres).      |

---

#### Caso de Uso

Utilize este endpoint quando houver números de NFC-e que não foram emitidos e não serão mais utilizados — por exemplo, após falhas no sistema, cancelamentos de contingência ou reorganização de séries. A inutilização é obrigatória para evitar inconsistências na numeração fiscal perante a SEFAZ.

### Exemplo de Body
```json
{ "serie": 1, "inicial": 900, "final": 902, "justificativa": "inutilizacao de teste via colecao postman" }
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/inutilizacao' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "serie": 1,
  "inicial": 900,
  "final": 902,
  "justificativa": "inutilizacao de teste via colecao postman"
}'
```

---
### Consultar Situação de NFC-e na Sefaz

**Método:** `GET` | **Endpoint:** `{{base}}/nfce/{{chave}}/situacao`

Consulta a situação de uma **NFC-e (Nota Fiscal de Consumidor Eletrônica)** diretamente na Sefaz, retornando o status atual do documento fiscal na base de dados do fisco.

#### Endpoint

```
GET {{base}}/nfce/{{chave}}/situacao

 ```

#### Variáveis utilizadas

| Variável | Descrição |
| --- | --- |
| `{{base}}` | URL base da API SmartDFe Hub |
| `{{chave}}` | Chave de acesso da NFC-e (44 dígitos) |
| `{{token}}` | Token de autenticação (utilizado nos headers de autenticação) |

#### Resposta de exemplo

``` json
{
    "chave": "35260829720473000145650270000013471131355156",
    "protocolo": "13526000009075715",
    "sefaz": {
        "codigo": "101",
        "mensagem": "Cancelamento de NF-e homologado"
    },
    "situacao": "cancelado",
    "tipo": "nfce"
}

 ```

#### Campos da resposta

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `chave` | string | Chave de acesso da NFC-e consultada |
| `sefaz.codigo` | string | Código de retorno da Sefaz |
| `sefaz.mensagem` | string | Mensagem descritiva retornada pela Sefaz |
| `situacao` | string | Situação atual do documento (ex: `autorizado`, `cancelado`, `desconhecido`) |
| `tipo` | string | Tipo do documento fiscal (`nfce`) |

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/SUA_CHAVE_AQUI/situacao' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Consultar NFC-e-Ref/uuid
**Método:** `GET`  
**URL:** `{{base}}/nfce/{{chave}}`

Consulta os dados de uma **NFC-e (Nota Fiscal de Consumidor Eletrônica, modelo 65)** localmente no emissor, identificada pela sua chave de acesso ou UUID interno.

#### Endpoint

`GET {{base}}/nfce/{{chave}}`

#### Variáveis de ambiente

| Variável | Descrição |
| --- | --- |
| `{{base}}` | URL base da API (ex.: `http://127.0.0.1:8780/api/v1`) |
| `{{chave}}` | Chave de acesso (44 dígitos) ou UUID interno da NFC-e. Preenchida automaticamente pelo script de teste da requisição **Emitir NFC-e**. |

#### Autenticação

Bearer token via variável `{{token}}` (configurado na coleção).

#### Resposta

Retorna os dados completos da NFC-e consultada, incluindo status de autorização, XML e informações do documento.

#### Observações

- A variável `{{chave}}` é populada automaticamente após a emissão de uma NFC-e pelo endpoint **Emitir NFC-e**, por meio do test script daquela requisição.
    
- Certifique-se de que o ambiente correto está selecionado com as variáveis `base` preenchidas antes de executar esta requisição.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/SUA_CHAVE_AQUI' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### XML autorizado

**Método:** `GET` | **Endpoint:** `{{base}}/nfce/{{chave}}/xml`

Retorna o arquivo XML da NFC-e (Nota Fiscal de Consumidor Eletrônica, modelo 65) **autorizada** pela SEFAZ, identificada pela chave de acesso informada.

Este endpoint é utilizado para obter o XML oficial da nota após a autorização fiscal, podendo ser usado para armazenamento, reenvio ao consumidor ou integração com outros sistemas.

---

#### Variáveis utilizadas

| Variável | Descrição |
| --- | --- |
| `{{base}}` | URL base da API SmartDFe Hub. Exemplo: `http://127.0.0.1:8780/api/v1` |
| `{{chave}}` | Chave de acesso da NFC-e (44 dígitos) ou UUID interno. Preenchida automaticamente pelo endpoint de emissão via script de teste. |
| `{{token}}` | Token de autenticação multi-empresa (Bearer). Herdado da autenticação da coleção. |

---

### Autenticação

Utiliza **Bearer Token** herdado da coleção (`{{token}}`).

---

### Resposta esperada

- **200 OK** — Retorna o conteúdo XML da NFC-e autorizada.
    
- **404 Not Found** — Chave de acesso não encontrada ou nota não autorizada.
    
- **401 Unauthorized** — Token inválido ou ausente.
    

---

### Observações

- A variável `{{chave}}` é preenchida automaticamente pelo script de teste do endpoint **Emitir NFC-e**, dispensando preenchimento manual no fluxo padrão.
    
- O XML retornado é o documento fiscal oficial assinado digitalmente pela SEFAZ.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/SUA_CHAVE_AQUI/xml' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### DANFE (PDF)

**Método:** `GET` | **Endpoint:** `{{base}}/{nfe_ou_nfce}/{{chave}}/pdf`

Gera e retorna o arquivo PDF do Documento Auxiliar da Nota Fiscal (DANFE) correspondente à nota informada.

É necessário que a nota esteja autorizada ou em contingência.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/SUA_CHAVE_AQUI/pdf' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Escpos (Impressão Térmica)

**Método:** `GET` | **Endpoint:** `{{base fiscalbox}}/nfce/{{chave}}/escpos`

Retorna os comandos Esc/POS para impressão direta em impressoras térmicas não-fiscais.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfce/SUA_CHAVE_AQUI/escpos' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
## Categoria: 3. NF-e (mod 55)

### Emitir NF-e (mod 55)

**Método:** `POST` | **Endpoint:** `{{base}}/nfe`

Emite uma **Nota Fiscal Eletrônica (NF-e)** de modelo 55. Diferente da NFC-e, a NF-e normalmente requer dados completos do destinatário e transporte.

### Observações

- Requer emitente com CRT 3 (Regime Normal) dependendo da configuração tributária, ou CRT 1 com as devidas CSOSN.
    
- A tributação deve ser detalhada por item (CST/CSOSN + alíquotas).
    
- Para emissão em produção, altere o campo `ambiente` de `homologacao` para `producao`.

### Exemplo de Body
```json
{
  "ref": "NFE-NORMAL-{{$timestamp}}",
  "ambiente": "homologacao", "natureza_operacao": "venda",
  "finalidade": "normal",
  "presenca": "presencial",

  "destinatario": {
    "documento": "45762835880",
    "nome": "NF-E EMITIDA EM AMBIENTE DE HOMOLOGACAO - SEM VALOR FISCAL",
    "indicador_ie": "nao_contribuinte",
    "endereco": {
      "logradouro": "Rua das Flores",
      "numero": "123",
      "bairro": "Centro",
      "codigo_municipio": "3550308",
      "municipio": "São Paulo",
      "uf": "SP",
      "cep": "01001000"
    }
  },

  "itens": [
    {
      "codigo": "123",
      "descricao": "NFCe - Homologacao",
      "quantidade": 1,
      "valor_unitario": 1.00,
      "unidade": "UN",
      "gtin": "SEM GTIN",
      "ncm": "22030000",
      "cfop": "5102",
      "cest": "0302100",

      "tributacao": {
        "origem": "0",

        "icms": {
          "csosn": "102"
        },

        "pis": {
          "cst": "99",
          "aliquota": 1.65
        },

        "cofins": {
          "cst": "01",
          "aliquota": 7.60
        },

        "ibs_cbs": {
          "cst": "000",
          "cClassTrib": "000001",
          "pIBSUF": 0.10,
          "pIBSMun": 0.00,
          "pCBS": 0.90,

          "uf": {
            "pRedAliq": 0,
            "pAliqEfet": 0,
            "pDif": 0,
            "vDif": 0,
            "vDevTrib": 0
          },

          "mun": {
            "pRedAliq": 0,
            "pAliqEfet": 0,
            "pDif": 0,
            "vDif": 0,
            "vDevTrib": 0
          },

          "cbs": {
            "pRedAliq": 0,
            "pAliqEfet": 0,
            "pDif": 0,
            "vDif": 0,
            "vDevTrib": 0
          }
        }
      }
    }
  ],

  "pagamentos": [
    {
      "forma": "dinheiro",
      "valor": 100.00
    }
  ],

  "transporte": {
    "modFrete": "9"
  }
}
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "ref": "NFE-NORMAL-123456789",
  "ambiente": "homologacao",
  "natureza_operacao": "venda",
  "finalidade": "normal",
  "presenca": "presencial",
  "destinatario": {
    "documento": "45762835880",
    "nome": "NF-E EMITIDA EM HOMOLOGACAO",
    "indicador_ie": "nao_contribuinte",
    "endereco": {
      "logradouro": "Rua das Flores",
      "numero": "123",
      "bairro": "Centro",
      "codigo_municipio": "3550308",
      "municipio": "São Paulo",
      "uf": "SP",
      "cep": "01001000"
    }
  },
  "itens": [
    {
      "codigo": "123",
      "descricao": "Item de Teste",
      "quantidade": 1,
      "valor_unitario": 1.00,
      "unidade": "UN",
      "gtin": "SEM GTIN",
      "ncm": "22030000",
      "cfop": "5102",
      "cest": "0302100",
      "tributacao": {
        "origem": "0",
        "icms": { "csosn": "102" },
        "pis": { "cst": "99", "aliquota": 1.65 },
        "cofins": { "cst": "01", "aliquota": 7.60 }
      }
    }
  ],
  "pagamentos": [
    {
      "forma": "dinheiro",
      "valor": 1.00
    }
  ],
  "transporte": {
    "modFrete": "9"
  }
}'
```

---
### Cancelar NF-e

**Método:** `POST` | **Endpoint:** `{{base}}/nfe/{{chave}}/cancelamento`

Cancela uma **NF-e (Nota Fiscal Eletrônica – mod. 55)** previamente autorizada pela SEFAZ.

#### Body
Envie um JSON com a `justificativa` (mínimo de 15 caracteres) explicando o motivo do cancelamento.

### Exemplo de Body
```json
{ "justificativa": "cancelamento de teste da nf-e em homologacao via colecao" }
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe/SUA_CHAVE_AQUI/cancelamento' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "justificativa": "cancelamento de teste da nf-e em homologacao via colecao"
}'
```

---
### Consultar Situação da NF-e na Sefaz

**Método:** `GET` | **Endpoint:** `{{base}}/nfe/{{chave}}/situacao`

Consulta o status oficial da NF-e (mod 55) na Sefaz.

Retorna se a nota está autorizada, cancelada ou rejeitada.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe/SUA_CHAVE_AQUI/situacao' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Consultar NF-e Local

**Método:** `GET` | **Endpoint:** `{{base}}/nfe/{{chave}}`

Consulta os dados completos de uma NF-e localmente no hub da API, sem bater na SEFAZ.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe/SUA_CHAVE_AQUI' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### XML Autorizado

**Método:** `GET` | **Endpoint:** `{{base}}/{nfe_ou_nfce}/{{chave}}/xml`

Retorna o arquivo XML oficial da nota, devidamente assinado e com o protocolo de autorização da Sefaz anexado.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe/SUA_CHAVE_AQUI/xml' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### DANFE (PDF)

**Método:** `GET` | **Endpoint:** `{{base}}/{nfe_ou_nfce}/{{chave}}/pdf`

Gera e retorna o arquivo PDF do Documento Auxiliar da Nota Fiscal (DANFE) correspondente à nota informada.

É necessário que a nota esteja autorizada.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe/SUA_CHAVE_AQUI/pdf' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
### Carta de Correção (CC-e)

**Método:** `POST` | **Endpoint:** `{{base}}/nfe/{{chave}}/eventos`

Registra um evento de Carta de Correção para retificar erros em campos específicos da NF-e que não invalidam o documento.

#### Body
O campo `evento` deve ser `"carta_correcao"` e o campo `correcao` deve conter o texto detalhando o que está sendo ajustado.

### Exemplo de Body
```json
{ "evento": "carta_correcao", "correcao": "correcao de dados nao fiscais do documento em homologacao" }
```

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/nfe/SUA_CHAVE_AQUI/eventos' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI' \
--data '{
  "evento": "carta_correcao",
  "correcao": "correcao de dados nao fiscais do documento em homologacao"
}'
```

---
## Categoria: 4. Extras

### Consultar IE por CNPJ

**Método:** `GET` | **Endpoint:** `{{base}}/util/ie/{cnpj}/?uf={uf}`

Consulta a Inscrição Estadual e o status cadastral de uma empresa na Sefaz a partir do seu CNPJ.

### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8780/api/v1/util/ie/29720473000145/?uf=sp' \
--header 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---
# Documentação e Integração: SmartDFe API Nativa - xml
**API para comunicação com o SmartDFe e FiscalBox, utilizada na emissão e no gerenciamento de documentos fiscais eletrônicos.**

# Visão Geral

API responsável pela comunicação com o **SmartDFe** e o **FiscalBox**, permitindo a emissão e o gerenciamento de documentos fiscais.

## URL Base

| Ambiente | URL Base |
|----------|----------|
| **Software (SmartDFe)** | `http://127.0.0.1:8781` |
| **Hardware (FiscalBox)** | `http://[IP_FISCALBOX]:8781` |

**Exemplo:**

```text
http://192.168.0.19:8781 - > Substitua `IP_FISCALBOX` pelo endereço IP configurado do FiscalBox na sua rede local.

```

**Formas de envio - XML:**

Essa API aceita somente xml para realizar as emissões.
-   
    Como arquivo XML (`multipart/form-data`);  
    
-   
    Diretamente no corpo (`body`) da requisição (`application/xml`).

## Guia de Integração Rápida

O que facilita a integração nesta API é que, se o seu software já gera o arquivo XML da nota, você só precisa enviá-lo.

**1. Primeiro Passo:** Baixe os exemplos de XML no repositório do GitHub para comparar e entender exatamente a estrutura esperada pela API.
**2. Fluxo Principal:** Siga diretamente para a emissão de notas enviando seu XML para o endpoint de emissão (`/api/v1/nfce/xml/`).
**3. Funcionalidades Opcionais:** Endpoints referentes a **SMTP** e **Webhook** são complementares e opcionais.

---

## Categoria: Emissão,consulta,etc

### 🟢 [POST] Emitir Nota

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/nfce/xml/{{$guid}}`

Emite uma Nota Fiscal de Consumidor Eletrônica NFC-e ou NFe a partir de um XML da nota, utilizando um UUID gerado dinamicamente como identificador único da requisição.

Documentos aceitos na rota:

\- NFe  
\- NFCe

##### Requisitos de Envio

Para realizar a emissão através deste endpoint, é obrigatório enviar os dois parâmetros a seguir:

| Parâmetro | Local | Obrigatório | Descrição |
| :--- | :--- | :---: | :--- |
| **UUID** | Path (URL) | **Sim** | Identificador único (GUID/UUID) gerado dinamicamente, passado diretamente na URL da requisição. Garante a unicidade da operação e evita duplicidade. |
| **XML** | Body | **Sim** | O conteúdo ou arquivo do XML da nota fiscal a ser emitida. Veja a seção de Body abaixo para os formatos suportados. |

**Status HTTP = 200** indica apenas que a comunicação entre o software e a API foi realizada com sucesso. Para determinar se a operação foi efetivamente processada, deve-se analisar o valor do campo **`cStat`**, que contém o resultado da operação e deve ser utilizado para o tratamento de erros e validações de negócio.

##### Endpoint

`POST {{URL Base}}/api/v1/nfce/xml/{{$guid}}`

O `{{$guid}}` na URL é substituído automaticamente por um UUID gerado pelo Postman a cada execução.

##### Autenticação

Nenhuma autenticação configurada nesta requisição.

### Body

Esta requisição aceita duas formas de envio do XML, ambas via `form-data ou xml no body usando raw`. Habilite apenas uma por vez:

#### Opção 1 — Upload de arquivo

| Campo | Tipo | Descrição |
| --- | --- | --- |
| Arquivo xml | file | Arquivo `.xml` da NFC-e / NF-e enviado diretamente do sistema de arquivos |

Use esta opção quando o XML já estiver salvo em disco.

#### Opção 2 — XML como texto (raw)

| Campo | Tipo | Descrição |
| --- | --- | --- |
| Texto puro xml | text ou xml | Conteúdo XML da NFC-e / NF-e enviado diretamente como texto |

Use esta opção para enviar o XML inline, sem necessidade de um arquivo físico. O conteúdo deve ser um XML válido no padrão NFC-e (modelo 65) ou NF-e (modelo 55), com encoding UTF-8.

**Exemplo de estrutura esperada:**

``` xml
<NFe xmlns="http://www.portalfiscal.inf.br/nfe">
  <infNFe Id="..." versao="4.00">
    ...
  </infNFe>
</NFe>

```

##### Exemplo cURL

**Opção 1 (Upload de arquivo):**
```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/xml/seu-uuid-aqui' \
--form 'Arquivo xml=@"/caminho/para/seu/arquivo.xml"'
```

**Opção 2 (XML como texto - raw):**
```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/xml/seu-uuid-aqui' \
--header 'Content-Type: application/xml' \
--data '<NFe xmlns="http://www.portalfiscal.inf.br/nfe">
  <infNFe Id="..." versao="4.00">
    ...
  </infNFe>
</NFe>'
```

**Respostas Esperadas:**

- **Nome:** 100 - Autorizado o uso da NF-e
  **Status:** 200 OK

```json
{
  "Agent version": "01.03.38",
  "Error": "100",
  "IpPDV": "::1",
  "Tempo comando(ms)": "433",
  "Tempo médio SEFAZ(ms)": "354",
  "cNF": "18075986",
  "cStat": "100",  //Codigo oficial Sefaz 
  "xMotivo": "Autorizado o uso da NF-e",  // Motivo do sucesso ou rejeição
  "chNFe": "35260729720473000145650270000013241180759860",
  "command": "EmitirNota",
  "dhRecibo": "31/07/2026 11:12:58",
  "modeloDFe": "65",
  "nNF": "1324",
  "nProto": "13526000008999199",
  "pendingContingencyInvoices": "0",
  "serie": "27",
  "totalNF": "15.11",
  "tpAmb": "2",
  "tpEmis": "1",
  "uuid": "49783142-0c86-45e4-9c6e-8fc154e543d1",
  "versao_base": "2026.07-multi-r2",
  "data": "<XML autorizado em base64>",
  "danfe_base64": "<DANFE em base64>",
  "digVal": "bmVZIrIwg9z2DAo9IOcJRxjcXMg=",
  "SignatureValue": "<assinatura digital>",
  "certificateExpirationDate": "2027-01-15 12:39:25",
  "certificareExpiryCountdown": "168",
  "licenseExpiryCountdown": "Perpetual"
}
```

---
### 🟢 [POST] CancelarNota

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/nfce/{{Chave NFCE}}/cancel`

Cancela uma NFC-e / NF-e previamente emitida, registrando o evento de cancelamento junto à SEFAZ.

---

##### Endpoint

``` 
POST {{URL Base}}/api/v1/nfce/{{Chave NFCE}}/cancel

```

---

### Variáveis de Ambiente

| Variável | Descrição |
| --- | --- |
| `URL Base` | URL base da API SmartDFe Nativa |
| `Chave NFCE` | Chave de acesso da NFC-e a ser cancelada (44 dígitos) |
| `Protocolo NFCE` | Número do protocolo de autorização da NFC-e |

---

### Corpo da Requisição (JSON)

``` json
{
  "justificativa": "Cancelamento para testes",
  "protocolo": "{{Protocolo NFCE}}"
}

```

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `justificativa` | string | Motivo do cancelamento. Deve ter entre 15 e 255 caracteres. |
| `protocolo` | string | Número do protocolo de autorização da NFC-e. |

---

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/SUA_CHAVE_NFCE_AQUI/cancel' \
--header 'Content-Type: application/json' \
--data '{
  "justificativa": "Cancelamento para testes",
  "protocolo": "13526000009004569"
}'
```

---

### Resposta de Sucesso

``` json
{
    "Agent version": "01.03.38",
    "chNFe": "35260729720473000145650270000013251451581997",
    "infEvento": "{\"cOrgao\":\"35\",\"cStat\":\"135\",\"chNFe\":\"35260729720473000145650270000013251451581997\",\"dhRegEvento\":\"2026-07-31T13:31:30-03:00\",\"nProt\":\"13526000009004569\",\"nSeqEvento\":\"1\",\"tpAmb\":\"2\",\"tpEvento\":\"110111\",\"verAplic\":\"SP_EVENTOS_PL_100\",\"xEvento\":\"Cancelamento registrado\",\"xMotivo\":\"Evento registrado e vinculado a NF-e\"}",
    "ok": true
}

```

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `Agent version` | string | Versão do agente SmartDFe utilizado no processamento. |
| `chNFe` | string | Chave de acesso da NFC-e cancelada (44 dígitos). |
| `infEvento` | string (JSON serializado) | Informações do evento de cancelamento retornadas pela SEFAZ. Contém os campos abaixo: |
| `infEvento.cOrgao` | string | Código do órgão da SEFAZ que processou o evento. |
| `infEvento.cStat` | string | Código do status do evento (`135` = Evento registrado e vinculado à NF-e). |
| `infEvento.chNFe` | string | Chave de acesso da NFC-e. |
| `infEvento.dhRegEvento` | string (ISO 8601) | Data e hora do registro do evento na SEFAZ. |
| `infEvento.nProt` | string | Número do protocolo do evento de cancelamento. |
| `infEvento.nSeqEvento` | string | Número sequencial do evento. |
| `infEvento.tpAmb` | string | Tipo de ambiente: `1` = Produção, `2` = Homologação. |
| `infEvento.tpEvento` | string | Tipo do evento: `110111` = Cancelamento. |
| `infEvento.verAplic` | string | Versão do aplicativo da SEFAZ que processou o evento. |
| `infEvento.xEvento` | string | Descrição do evento registrado. |
| `infEvento.xMotivo` | string | Motivo/descrição do resultado do processamento. |
| `ok` | boolean | Indica se a operação foi concluída com sucesso. |

---
### 🔵 [GET] ConsultaNota

**Método:** `GET` | **Endpoint:** `{{URL Base}}/api/v1/nfce/{{Chave NFCE}}`

Consulta os dados de uma **NFC-e (Nota Fiscal de Consumidor Eletrônica)** a partir de sua chave de acesso.

##### Endpoint

`GET {{URL Base}}/api/v1/nfce/{{Chave NFCE}}`

### Variáveis de Ambiente

| Variável | Descrição |
| --- | --- |
| `{{URL Base}}` | URL base da API SmartDFe Nativa |
| `{{Chave NFCE}}` | Chave de acesso da NFC-e (44 dígitos) |

### Descrição

Este endpoint retorna as informações detalhadas de uma NFC-e identificada pela sua chave de acesso. A chave de acesso é um código numérico de 44 dígitos que identifica unicamente cada documento fiscal eletrônico.

### Respostas

| Código | Descrição |
| --- | --- |
| cStat | Deve considerar o campo cStat que é o retorno oficial Sefaz. |

---

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/SUA_CHAVE_NFCE_AQUI'
```

---
### 🟢 [POST] CancelamentoPorSubstituicao

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/nfce/{{Chave NFCE}}/cancellationBySubstitution`

Cancela uma NFC-e já autorizada por meio de substituição, emitindo uma nova nota fiscal para corrigir a original. Este endpoint deve ser utilizado quando a nota a ser cancelada já foi enviada ao consumidor e o prazo regular de cancelamento simples foi ultrapassado.

---

##### Endpoint

`POST {{URL Base}}/api/v1/nfce/{{Chave NFCE}}/cancellationBySubstitution`

---

### Path Parameters

| Parâmetro | Descrição |
| --- | --- |
| `{{Chave NFCE}}` | Chave de acesso da NFC-e a ser cancelada (44 dígitos). |

---

### Request Headers

| Header | Valor |
| --- | --- |
| `Content-Type` | `application/json` |
| `Accept` | `application/json` |

---

### Request Body

``` json
{
  "chCFeRef": "Chave da chCFeRef",
  "tpAutor": 3,
  "xJust": "emitida com erro 'Justificativa'"
}

```

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `chCFeRef` | `string` | Chave de acesso do CF-e de referência (nota substituída). |
| `tpAutor` | `integer` | Tipo do autor do cancelamento. `3` = Contribuinte. |
| `xJust` | `string` | Justificativa do cancelamento por substituição (mínimo 15 caracteres). |

---

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/SUA_CHAVE_NFCE_AQUI/cancellationBySubstitution' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Accept-Encoding: application/gzip' \
--data '{
  "chCFeRef": "Chave da chCFeRef",
  "tpAutor": 3,
  "xJust": "emitida com erro Justificativa"
}'
```

---

### Responses

| cStat | Descrição | Tratamento sugerido |
| --- | --- | --- |
| **135** | Evento registrado e vinculado à NF-e | **Sucesso.** Cancelamento por substituição homologado. |
| **136** | Evento registrado, mas não vinculado à NF-e | O evento foi recebido, porém não foi associado à NFC-e. Verificar o motivo retornado. |
| **155** | Cancelamento homologado fora de prazo | **Sucesso**, porém realizado fora do prazo permitido pela UF. |

---
### 🟢 [POST] CartaDeSubstituição

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/nfe/{{Chave NFCE}}/electronicCorrectionLetter`

Emite uma **Carta de Correção Eletrônica (CC-e)** para uma NF-e ou NFC-e previamente autorizada. A CC-e permite a correção de determinados campos do documento fiscal após a sua autorização, sem a necessidade de cancelamento e reemissão do documento.

> **Atenção:** Nem todos os campos podem ser corrigidos via CC-e. Campos como valores de impostos, dados do destinatário e quantidades de itens geralmente não são elegíveis para correção. Consulte as regras da SEFAZ para a lista completa de campos corrigíveis.

---

#### Endpoint

```
POST {{URL Base}}/api/v1/nfe/{{Chave NFCE}}/electronicCorrectionLetter
```

---

#### Parâmetros de Rota

| Parâmetro | Descrição |
|-----------|-----------|
| `{{Chave NFCE}}` | Chave de acesso de 44 dígitos da NF-e/NFC-e a ser corrigida. |

---

#### Cabeçalhos da Requisição

| Cabeçalho | Valor | Descrição |
|-----------|-------|----------|
| `Content-Type` | `application/json` | O corpo da requisição deve estar em JSON. |
| `Accept` | `application/json` | A resposta será retornada em JSON. |

---

#### Corpo da Requisição

```json
{
  "xCorrecao": "ncm invalido"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|----------|
| `xCorrecao` | `string` | Sim | Texto da correção descrevendo o que está sendo corrigido no documento fiscal. Mínimo de 15 caracteres conforme as regras da SEFAZ. |

---

#### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfe/SUA_CHAVE_NFCE_AQUI/electronicCorrectionLetter' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Accept-Encoding: application/gzip' \
--data '{
  "xCorrecao": "ncm invalido"
}'
```

---

#### Resposta

Retorna um objeto JSON com o resultado do envio da CC-e à SEFAZ, incluindo o protocolo de autorização e os detalhes do evento em caso de sucesso.

---

#### Autenticação

Nenhum cabeçalho de autenticação está configurado diretamente nesta requisição. A autenticação pode ser tratada no nível do ambiente ou da coleção (por exemplo, via `{{URL Base}}` ou middleware).

---
### 🟢 [POST] InutilizarNumeracao

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/nfce/discard`

Inutiliza uma faixa de números de NFC-e que nunca serão utilizados, registrando a lacuna na SEFAZ para manter a sequência de numeração consistente.

**Endpoint:** `POST {{URL Base}}/api/v1/nfce/discard`

---

##### Corpo da Requisição

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `ano` | string | Ano com dois dígitos da sequência de numeração a ser inutilizada (ex.: `"26"` para 2026). |
| `cnpj` | string | CNPJ da empresa emitente (somente números, sem formatação). |
| `justificativa` | string | Motivo/justificativa para a inutilização dos números (mínimo de 15 caracteres, conforme exigido pela SEFAZ). |
| `numeroInicial` | integer | Primeiro número do documento na faixa a ser inutilizada. |
| `numeroFinal` | integer | Último número do documento na faixa a ser inutilizada. Use o mesmo valor de `numeroInicial` para inutilizar um único número. |
| `serie` | integer | Número de série do documento. |
| `tpAmb` | integer | Tipo de ambiente: `1` = Produção, `2` = Homologação (testes). |
| `uf` | string | Código IBGE do estado (UF) onde os documentos foram emitidos (ex.: `"35"` para São Paulo). |

---

### Exemplo de Corpo da Requisição

``` json
{
  "ano": "26",
  "cnpj": "29720473000145",
  "justificativa": "inutilização para testes",
  "numeroInicial": 28,
  "numeroFinal": 28,
  "serie": 506,
  "tpAmb": 2,
  "uf": "35"
}

```

---

### Cabeçalhos

| Cabeçalho | Valor |
| --- | --- |
| `Content-Type` | `application/json` |
| `Accept` | `application/json` |

---

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/discard' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Accept-Encoding: application/gzip' \
--data '{
  "ano": "26",
  "cnpj": "29720473000145",
  "justificativa": "inutilizacao para testes",
  "numeroInicial": 28,
  "numeroFinal": 28,
  "serie": 506,
  "tpAmb": 2,
  "uf": "35"
}'
```

---

### Observações

- Esta operação é **irreversível**. Uma vez que os números são inutilizados na SEFAZ, eles não podem ser reutilizados.
    
- Utilize `tpAmb: 2` para testes no ambiente de homologação antes de usar em produção (`tpAmb: 1`).
    
- O campo `justificativa` deve conter no mínimo 15 caracteres para ser aceito pela SEFAZ.

---
### 🔵 [GET] ConsultarProcessamentoContigencia

**Método:** `GET` | **Endpoint:** `{{URL Base}}/api/v1/nfce/processamentocontigencia`

Consulta o status do processamento das NFC-e emitidas em **modo de contingência** (off-line). Utilize este endpoint para verificar se as notas fiscais emitidas durante uma indisponibilidade da SEFAZ foram transmitidas e autorizadas com sucesso após o retorno da conectividade.  
**Ou desconsidere caso queira utilizar o Webhook para essa função.**

---

##### Endpoint

`GET {{URL Base}}/api/v1/nfce/processamentocontigencia`

---

##### Autenticação

Nenhuma autenticação configurada nesta requisição.

---

### Parâmetros

Esta requisição não requer parâmetros de rota, query string ou corpo (body).

---

##### Cabeçalhos da Requisição

| Cabeçalho | Valor |
| --- | --- |
| `Accept` | `\\*/\\*` |

---

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/processamentocontigencia' \
--header 'Accept: */*' \
--header 'Connection: keep-alive' \
--header 'Accept-Encoding: application/gzip, deflate, br'
```

---

##### Resposta

**Status HTTP = 200** indica que a comunicação com a API foi realizada com sucesso. Para determinar se o processamento das notas em contingência foi concluído, analise os campos retornados no corpo da resposta, como `cStat` (código de status) e `xMotivo` (descrição do resultado).

#### Campos esperados na resposta

|  |  |  |
| --- | --- | --- |
|  |  |  |
|  |  |  |

---

### Variáveis Utilizadas

| Variável | Descrição |
| --- | --- |
| `{{URL Base}}` | URL base da API SmartDFe Nativa (ex.: `http://localhost:porta`). |

---

### Observações

- Este endpoint deve ser consultado após o restabelecimento da conexão com a SEFAZ para confirmar a autorização das notas emitidas em contingência.
    
- Notas não autorizadas podem exigir reenvio ou cancelamento, conforme as regras da SEFAZ.

---
### 🔵 [GET] ConsultaStatusUUID

**Método:** `GET` | **Endpoint:** `{{URL Base}}/api/v1/nfce/authorization/status/{{UUID NFCE}}`

Consulta o status da emissão de uma NFC-e pelo seu UUID. O sistema armazena as últimas 100 emissões.

##### Variáveis de Rota

| Variável | Descrição |
| --- | --- |
| `{{UUID NFCE}}` | UUID da requisição de emissão |

##### Resposta
Retorna os dados completos da transação pelo UUID (emissão, rejeição, contingência, etc.).

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfce/authorization/status/SEU_UUID_AQUI'
```

---
## Categoria: Webhook (OPCIONAL)

O SmartDFe dispara notificações para a URL configurada nos eventos de emissão.

### 🟢 [POST] Configurar webhook SmartDFe (OPCIONAL)

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/webhook/config`

Configura o webhook para receber notificações de eventos fiscais.

##### Body (JSON)

```json
{
  "url": "http://127.0.0.1:5050/webhook",
  "ativo": true,
  "retryMax": 3,
  "timeoutMs": 5000
}
```

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/webhook/config' \
--header 'Content-Type: application/json' \
--data '{
  "url": "http://127.0.0.1:5050/webhook",
  "ativo": true,
  "retryMax": 3,
  "timeoutMs": 5000
}'
```

---
### 🔵 [GET] Consultar configuração Webhook (OPCIONAL)

**Método:** `GET` | **Endpoint:** `{{URL Base}}/api/v1/webhook/config`

Retorna a configuração atual do webhook (URL, status, retry, timeout).

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/webhook/config'
```

---
## Categoria: Servidor SMTP (OPCIONAL)

Configuração e consulta do servidor SMTP para envio de e-mails com os documentos fiscais emitidos.

### 🟢 [POST] Configurar email

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/email/config`

Configura o servidor SMTP para envio de e-mails com os documentos fiscais emitidos.

##### Body (JSON)

```json
{
  "smtp_host": "smtp.gmail.com",
  "smtp_porta": 465,
  "smtp_usuario": "seuemail@gmail.com",
  "smtp_senha": "sua_app_password",
  "smtp_tls": false,
  "remetente_email": "seuemail@gmail.com",
  "remetente_nome": "Empresa Fiscal",
  "assunto": "Sua NFC-e nº {nNF}",
  "ativo": true
}
```

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/email/config' \
--header 'Content-Type: application/json' \
--data '{
  "smtp_host": "smtp.gmail.com",
  "smtp_porta": 465,
  "smtp_usuario": "seuemail@gmail.com",
  "smtp_senha": "sua_app_password",
  "smtp_tls": false,
  "remetente_email": "seuemail@gmail.com",
  "remetente_nome": "Empresa Fiscal",
  "assunto": "Sua NFC-e nº {nNF}",
  "ativo": true
}'
```

---
### 🔵 [GET] Consultar configuração de email

**Método:** `GET` | **Endpoint:** `{{URL Base}}/api/v1/email/config`

Retorna os dados da configuração SMTP cadastrada (host, porta, usuário, remetente, status).

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/email/config'
```

---
## Categoria: DANFE

### 🟢 [POST] Pré-visualização da DANFE modelo 55 (NF-e)

**Método:** `POST` | **Endpoint:** `{{URL Base}}/api/v1/nfe/danfe_preview`

Gera uma prévia da DANFE de uma NF-e antes de sua emissão definitiva, permitindo validar as informações do documento e evitar cancelamentos decorrentes de erros.
📌 Disponível exclusivamente para o modelo 55 (NF-e).

##### Body (form-data)

| Campo | Tipo | Descrição |
| --- | --- | --- |
| Arquivo xml | file | Arquivo `.xml` da NF-e enviado diretamente do sistema de arquivos |

##### Exemplo cURL

```bash
curl --location 'http://127.0.0.1:8781/api/v1/nfe/danfe_preview' \
--form 'Arquivo xml=@"/caminho/para/seu/arquivo.xml"'
```

---
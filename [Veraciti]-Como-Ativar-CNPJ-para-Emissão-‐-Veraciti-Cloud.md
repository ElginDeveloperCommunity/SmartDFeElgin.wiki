> [!NOTE]
> **Convenções:** Menus e telas são indicados entre parênteses (ex.: **Empresas** — `/companies`). Botões aparecem em **negrito**.

---

## Sumário

1. [Objetivo e Formas de Cadastro](#1-objetivo-e-formas-de-cadastro)
2. [Cadastro da Empresa no Console](#2-cadastro-da-empresa-no-console)
3. [Certificado Digital (Envio Posterior)](#3-certificado-digital-envio-posterior)
4. [Credencial de Emissão (API Integrada)](#4-credencial-de-emissão-api-integrada)
5. [Requisitos para Emissão](#5-requisitos-para-emissão)
6. [Checklist do Fluxo de Implantação](#6-checklist-do-fluxo-de-implantação)

---

## 1. Objetivo e Formas de Cadastro

Este documento orienta o **parceiro** na implantação inicial de uma empresa para emissão no **Veraciti Cloud via API**.

> [!WARNING]
> **Atenção: Duas formas de cadastrar a empresa**  
> Antes de iniciar, confirme com seu time qual caminho seu software utiliza:
> 1. **Via Portal Veraciti**: cadastro manual realizado no console (passo a passo detalhado na **Seção 2**).
> 2. **Via API diretamente do seu software**: cadastro feito automaticamente pela integração do seu ERP/PDV (não requer cadastro manual no console).

---

## 2. Cadastro da Empresa no Console

**Acesso:** [https://console.veraciti.com.br/](https://console.veraciti.com.br/) (ou URL personalizada da sua empresa)  
**Caminho:** `Empresas` (`/companies`)

### 2.1 Informações necessárias

- **Com Certificado Digital (A1) — Recomendado:**  
  O sistema extrai os dados cadastrais diretamente do arquivo (CNPJ, Razão Social, Endereço etc.). O operador só precisa informar:
  - **Regime Tributário**
  - **Inscrição Estadual (IE)**

- **Cadastro Manual (sem certificado no momento):**  
  Exige o preenchimento manual dos blocos:
  - **Gerais:** Razão Social, Nome Fantasia, CNPJ e Telefone
  - **Fiscais:** IE, Inscrição Municipal (IM) e Regime Tributário
  - **Endereço:** Endereço completo e Código IBGE do Município

### 2.2 Passo a passo do cadastro

1. Acesse o **Portal Veraciti** e entre em **Empresas** (`/companies`).
2. Clique na ação para cadastrar nova empresa.
3. Escolha a forma de preenchimento:
   - **Opção A (Com Certificado A1 — Recomendada):** Arraste o arquivo `.pfx`/`.p12` do certificado (ou clique para selecionar). O sistema preencherá os dados automaticamente; complete apenas a **IE** e o **Regime Tributário**. A empresa já nasce com o certificado vinculado.
   - **Opção B (Manual):** Digite os dados das abas **Informações Gerais**, **Fiscais** e **Endereço**. O certificado deverá ser enviado posteriormente.
4. Confira as informações e clique em **Salvar**.

### 2.3 Situação após o cadastro

A empresa constará na listagem com CNPJ, localização, validade do certificado (se já enviado) e status. Para iniciar as emissões, siga para os passos seguintes.

---

## 3. Certificado Digital (Envio Posterior)

*(Se você já vinculou o certificado A1 durante o cadastro da Seção 2, **avance para a Seção 4**).*

O certificado digital (A1) é obrigatório para emissão de NF-e/NFC-e. Caso não tenha sido enviado no cadastro inicial, escolha **um dos dois caminhos** abaixo:

- **Opção 1 — Pelo console da empresa (Recomendada):**  
  Acesse **Empresas** (`/companies`) > abra a empresa (pelo mapa ou lista) > localize o quadro **Certificado Registrado** > clique nos **três pontos** > selecione **Substituir** e faça o upload.
- **Opção 2 — Direto nos dispositivos:**  
  Acesse **Dispositivos** (`/devices`) > aba **Histórico de Comandos** > **Enviar Comando** > selecione **Atualizar Certificado Digital**.

> [!IMPORTANT]
> **Não execute as duas opções para o mesmo certificado.** A duplicidade gera comandos redundantes nos dispositivos.

---

## 4. Credencial de Emissão (API Integrada)

**Caminho:** **Integrações** > [**Credenciais**](https://console.veraciti.com.br/credenciais) (`/credenciais`)

A credencial é o token de autenticação utilizado pela sua aplicação para emitir documentos fiscais via API. No Veraciti Cloud, **os parâmetros de ambiente, séries e numeração fiscal são configurados diretamente nesta etapa**, dispensando comandos externos.

> [!NOTE]
> **Escopo da credencial:** Dependendo da API e das regras escolhidas, você pode optar entre:
> - **Credencial por empresa:** token exclusivo e isolado para um CNPJ específico;
> - **Credencial para todas as empresas:** token único válido para emitir por todas as empresas da sua conta.

### Passo a passo para criar a credencial:

1. No menu lateral, acesse a seção **Integrações** e clique em [**Credenciais**](https://console.veraciti.com.br/credenciais).
2. Selecione a **API integrada** correspondente à emissão.
3. Escolha o **escopo da credencial** (por empresa ou para todas as empresas, conforme o modelo adotado).
4. Configure os **parâmetros fiscais de emissão**:
   - **Ambiente:** **Homologação** (testes) ou **Produção** (emissão real);
   - **Série:** Séries de NF-e e NFC-e que serão utilizadas;
   - **Última nota emitida:** Número da última emissão fiscal (ou em branco se for início de numeração).
5. Clique em gerar a **credencial** (token).
6. Copie a chave gerada e salve em um cofre seguro.
7. *(Opcional)* Configure os **webhooks** de retorno na seção de integrações, se sua aplicação receber eventos assíncronos.

---

## 5. Requisitos para Emissão

Para liberar a emissão no Veraciti Cloud, verifique os pré-requisitos essenciais:

| # | Item | Status | Observação |
| :-: | :--- | :---: | :--- |
| 1 | Empresa cadastrada | Obrigatório | Via console ou via API |
| 2 | Certificado digital A1 válido | Obrigatório | Vinculado no cadastro ou atualizado |
| 3 | Dispositivo/Emissor ativado | Obrigatório | Ativado por código e vinculado ao CNPJ |
| 4 | Credencial de API criada | Obrigatório | Token gerado com ambiente, séries e numeração |

---

## 6. Checklist do Fluxo de Implantação

Utilize este roteiro para acompanhar cada etapa da ativação:

- [ ] **1. Cadastro do CNPJ:** Empresa cadastrada no console ou via API
- [ ] **2. Certificado Digital:** Certificado A1 enviado e data de validade conferida
- [ ] **3. Dispositivo/Emissor:** Emissor ativado por código e associado à empresa
- [ ] **4. Credencial de API e Parâmetros:** Token gerado na API com ambiente (Homologação/Produção), série e última nota configurados
- [ ] **5. Teste de Emissão:** Nota emitida com sucesso em **Homologação**
- [ ] **6. Liberação para Produção:** Credencial em ambiente de Produção e emissões fiscais liberadas

---

*Documento interno de treinamento — Veraciti. Complementa o **Manual Veraciti** e os guias `Atualizacao_Certificado_Digital` e `Gestao_Usuarios_Acessos`.*

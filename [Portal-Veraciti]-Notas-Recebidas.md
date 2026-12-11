
> [!NOTE]
> **Convenções:** Menus e telas são indicados entre parênteses (ex.: **Notas Recebidas** — `/nfces/received`). Botões e opções aparecem em **negrito**.

---

## Sumário

1. [Objetivo](#1-objetivo)
2. [Pré-requisitos Obrigatórios](#2-pré-requisitos-obrigatórios)
3. [Passo a Passo para Ativação no Portal](#3-passo-a-passo-para-ativação-no-portal)
4. [Manifestação Manual e Custódia](#4-manifestação-manual-e-custódia)
5. [Regras da SEFAZ, Periodicidade e Comportamento do Histórico (NSU)](#5-regras-da-sefaz-periodicidade-e-comportamento-do-histórico-nsu)
6. [Checklist de Ativação](#6-checklist-de-ativação)

---

## 1. Objetivo

Este documento orienta como ativar e operar o módulo **Notas Recebidas** no **Portal Veraciti**, permitindo capturar, manifestar e armazenar automaticamente sob custódia as notas fiscais eletrônicas (NF-e) emitidas contra o CNPJ da empresa, para consulta via Portal ou consumo via API.

---

## 2. Pré-requisitos Obrigatórios

Antes de ativar o recebimento para um CNPJ, garanta que todos os itens abaixo foram atendidos:

1. **Empresa cadastrada e Certificado Digital A1 válido:** o CNPJ deve estar cadastrado no Portal Veraciti com o certificado digital A1 enviado e ativo.
2. **Identificação do CNPJ:** confirme exatamente qual CNPJ será habilitado.
3. **Desativar outros serviços de busca na SEFAZ (Obrigatório):** desligue qualquer outro software, ERP ou serviço que esteja realizando consultas de distribuição de DF-e na SEFAZ para esse mesmo CNPJ.
4. **Exclusividade de consulta no Veraciti:** garanta que **apenas o Veraciti** faça o gerenciamento das consultas na SEFAZ. As aplicações integradas devem consumir os documentos diretamente do Veraciti (via API ou Portal), nunca consultando a SEFAZ diretamente para o mesmo CNPJ.

> [!WARNING]
> **Por que desativar outros softwares antes de ativar?**  
> A SEFAZ impõe limite de **20 consultas por hora por CNPJ** e bloqueia consultas concorrentes (`cStat 656`). Manter outro sistema consultando simultaneamente divide essa cota, gera recusas e atrasa a entrega das notas no Veraciti.

---

## 3. Passo a Passo para Ativação no Portal

**Acesso:** [https://console.veraciti.com.br/](https://console.veraciti.com.br/) (ou URL personalizada da sua empresa)  
**Caminho:** `NFe / NFCe > Notas Recebidas` (`/nfces/received`)

1. No menu lateral, acesse **Notas Recebidas**.
2. Selecione a **empresa (CNPJ)** que deseja configurar.
3. Clique em **Ativar cadastro da empresa**.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e3e4be36-3f97-46b9-a190-d9dc80458c68" />

4. Na tela de configuração, defina as duas opções de funcionamento:

   - **Busca automática na SEFAZ:** quando habilitada, o Veraciti consulta periodicamente a SEFAZ em busca de novas NF-e emitidas contra o CNPJ.
   - **Confirmar ciência automaticamente:** quando habilitada, o sistema realiza automaticamente a manifestação de **Ciência da Operação**, liberando o acesso ao **XML completo** assim que a nota é localizada.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/589f7353-8c3d-4a97-b0a1-030abb464771" />

> [!IMPORTANT]
> Se a opção **Confirmar ciência automaticamente** permanecer desativada, o Veraciti notificará quando uma nova nota for localizada, mas o **XML completo** só ficará disponível após a manifestação manual da ciência da operação (pelo Portal ou via endpoints da API).

---

## 4. Manifestação Manual e Custódia

### Manifestação manual (quando a ciência automática estiver desativada)
1. Acesse o módulo **Notas Recebidas** e localize o documento desejado (ou realize a operação via API).

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7d603328-a90e-4541-a2c0-be599de5379b" />

2. Execute a manifestação de **Ciência da Operação**.
3. Após a confirmação na SEFAZ, o **XML completo** será baixado e liberado para consulta e download.

### Custódia dos documentos
Após a obtenção do XML completo, o documento permanece disponível no Veraciti para consulta, download e consumo via API, armazenado sob custódia pelo prazo previsto na legislação vigente.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fdeaddd5-41b3-4e26-8071-8cfce2aaacaa" />

---

## 5. Regras da SEFAZ, Periodicidade e Comportamento do Histórico (NSU)

### Como funciona a consulta após a ativação
- **Primeira consulta e intervalo:** a primeira consulta à SEFAZ ocorre **no momento da ativação**, a partir do **NSU 0**, e as consultas seguintes acontecem automaticamente a cada **2 horas**.
- **Controle de NSU:** o controle é **100% automático** — o Veraciti segue o `ultNSU` de cada resposta da SEFAZ (ou a posição informada em uma recusa `cStat 656`). Atualmente não há configuração manual de NSU inicial *(a edição manual de NSU está planejada para versões futuras)*.

### O que esperar do histórico ao ativar um CNPJ
O Veraciti **não realiza uma busca separada de histórico**. Os documentos recebidos na ativação dependem do estado da fila do CNPJ no Ambiente Nacional da SEFAZ:

| Situação do CNPJ antes da ativação | Comportamento da SEFAZ e o que chega no Veraciti |
| :--- | :--- |
| **Sem consultas de distribuição nos últimos 60 dias** | A SEFAZ não gera NSU retroativo (NT 2014.002, item 3.4). Chegam **apenas as notas emitidas após** a primeira consulta do Veraciti. |
| **Consultado por outro sistema há mais de 1 hora** | A SEFAZ atende a partir do NSU 0 e entrega os documentos que ainda estão na fila (a fila da SEFAZ mantém documentos por cerca de **90 dias**, apenas para CNPJs que consultaram nos últimos 60 dias). |
| **Consultado por outro sistema na última hora** | A SEFAZ recusa a consulta inicial (`cStat 656`) e informa a posição atual da fila. O Veraciti passa a consultar dessa posição em diante; as notas anteriores ficam com o sistema anterior. |

### Perguntas frequentes sobre NSU e histórico
- **O Veraciti aproveita o último NSU de outro software?**  
  Não. O Veraciti não recebe nem utiliza o último NSU registrado por sistemas terceiros. As consultas partem do NSU 0 e se ajustam pela posição oficial retornada pela SEFAZ.
- **O que acontece se outro software continuar consultando após a ativação?**  
  Parte das consultas do Veraciti será recusada pela SEFAZ. O Veraciti avançará até a posição informada e tentará buscar uma a uma as notas baixadas pelo outro sistema (até 1.000 NSUs por avanço), porém com atrasos devido à divisão do limite de 20 consultas/hora.
- **É possível solicitar recuperação de histórico anterior à ativação?**  
  Ainda não. Quando a edição manual de NSU for disponibilizada, permitirá consultar a partir de um NSU anterior, mas sempre limitado à retenção da fila da SEFAZ (~90 dias para CNPJs ativos nos últimos 60 dias).

---

## 6. Checklist de Ativação

- [ ] **1. Cadastro e Certificado:** Empresa cadastrada no Portal Veraciti com certificado digital A1 válido
- [ ] **2. Exclusividade SEFAZ:** Consultas de distribuição desativadas em qualquer outro software para o CNPJ
- [ ] **3. Ativação no Portal:** Módulo **Notas Recebidas** acessado e opção **Ativar cadastro da empresa** habilitada
- [ ] **4. Regras definidas:** **Busca automática na SEFAZ** ativada e **Confirmar ciência automaticamente** configurada conforme necessidade (ou fluxo via API preparado para manifestação manual)
- [ ] **5. Integração configurada:** Aplicação consumindo os documentos exclusivamente pelo Veraciti

---


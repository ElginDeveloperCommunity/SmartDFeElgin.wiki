# Tabela de Retornos (`cStat`) — SmartDFe, FiscalBox e SEFAZ

Nesta documentação você encontrará os códigos de retorno do software de emissão da Elgin (**SmartDFe / SmartNFCe / FiscalBox**) e os códigos de retorno padrão da **SEFAZ** para NF-e (modelo 55) e NFC-e (modelo 65).

Para entender em detalhes os campos JSON retornados pelas requisições síncronas do emissor, consulte a documentação oficial na Wiki:
- [[SmartDFe e FiscalBox] Retorno das requisições pelo SmartDFe e FiscalBox](https://github.com/ElginDeveloperCommunity/SmartDFeElgin/wiki/%5BSmartDFe-e-FiscalBox%5D-Retorno-das-requisi%C3%A7%C3%B5es-pelo-SmartDFe-e-FiscalBox)
- [[SmartDFe] Tabela de Retornos](https://github.com/ElginDeveloperCommunity/SmartDFeElgin/wiki/%5BSmartDFe%5D-Tabela-de-Retornos)

---

## Principais Campos JSON de Retorno

| Campo | Descrição |
|-------|-----------|
| `cStat` | Código de status numérico retornado pelo emissor (valores negativos) ou pela SEFAZ (valores positivos de 3 ou 4 dígitos). |
| `xMotivo` | Descrição textual detalhando o motivo do status, rejeição ou erro ocorrido. |
| `chNFe` | Chave de acesso de 44 dígitos do documento fiscal eletrônico. |
| `nProt` | Número do protocolo de autorização, cancelamento ou inutilização gerado pela SEFAZ. |
| `dhRecbto` | Data e hora do recebimento/processamento pela SEFAZ. |
| `nNF` | Número do documento fiscal gerado/emitido. |
| `uuid` | Identificador único da requisição enviado pelo PDV/ERP. |

### Fluxo de Tratamento de Retorno

![Fluxo_retorno_SmartDFe](https://github.com/user-attachments/assets/f439b6ea-13a5-4c89-b777-2a9821c28906)

> **Dica de integração:** Utilize o retorno síncrono da API como fluxo principal no PDV. Quando ocorrer emissão em contingência (`cStat = -100`), grave os dados retornados (`nNF`, `chNFe`, `uuid`) e acompanhe a autorização ou rejeição definitiva via **Webhook Fiscal** (`nota_autorizada` / `nota_rejeitada`). Veja detalhes em [webhook_fiscal_v2.md](file:///c:/Users/HP/Desktop/Documenta%C3%A7%C3%B5es%20novas/Documenta%C3%A7%C3%A3o%20para%20treinamento%20interno/Troubleshooting%20SmartDFe/Windows/webhook_fiscal_v2.md).

---

## Retorno do Emissor (SmartDFe / SmartNFCe / FiscalBox)

Códigos negativos são gerados localmente pelo software emissor antes da autorização definitiva na SEFAZ.

| Código | Descrição | Ação Recomendada |
|--------|-----------|------------------|
| `-1` | Licença expirada ou timeout. Validar no campo `xMotivo` | Verificar `xMotivo`, status da licença no Veraciti ou conectividade/timeout com a SEFAZ |
| `-2` | Certificado digital vencido | Atualizar o certificado digital A1 (PFX) no emissor e no portal Veraciti |
| `-3` | Erro de schema – XML contém erros | Validar a estrutura XML/JSON enviada pelo PDV antes da transmissão |
| `-4` | UUID já utilizado | Gerar um novo UUID único para cada nova requisição de emissão |
| `-100` | Documento fiscal emitido em contingência | Armazenar a nota localmente e aguardar sincronização automática (acompanhar via Webhook) |

---

## Retorno da SEFAZ

### Códigos de Status (100–199) — Processamento e Eventos

| Código | Descrição |
|--------|-----------|
| `100` | Autorizado o uso da NF-e / NFC-e |
| `101` | Cancelamento de NF-e homologado |
| `102` | Inutilização de número homologado |
| `103` | Lote recebido com sucesso |
| `104` | Lote processado |
| `105` | Lote em processamento |
| `106` | Lote não localizado |
| `107` | Serviço em Operação |
| `108` | Serviço Paralisado Momentaneamente (curto prazo) |
| `109` | Serviço Paralisado sem Previsão |
| `110` | Uso Denegado |
| `111` | Consulta cadastro com uma ocorrência |
| `112` | Consulta cadastro com mais de uma ocorrência |
| `113` | SCAN será desabilitado para a UF às hh:mm |
| `114` | SCAN desabilitado pela SEFAZ Origem |
| `128` | Lote de Evento Processado |
| `135` | Evento registrado e vinculado a NF-e |
| `136` | Evento registrado, mas não vinculado a NF-e |
| `137` | Nenhum documento localizado para o Destinatário |
| `138` | Documento localizado para o Destinatário |
| `139` | Pedido de Download processado |
| `140` | Download disponibilizado |
| `150` | Autorizado o uso da NF-e (autorização fora de prazo) |
| `151` | Cancelamento de NF-e homologado fora de prazo |
| `155` | Cancelamento de NF-e homologado fora de prazo (evento extemporâneo) |

---

### Códigos de Rejeição (200–299) — Dados Cadastrais, Schema, Prazos e Certificado

| Código | Descrição |
|--------|-----------|
| `201` | Rejeição: O número máximo de numeração de NF-e a inutilizar ultrapassou o limite |
| `202` | Rejeição: Falha no reconhecimento da autoria ou integridade do arquivo digital |
| `203` | Rejeição: Emissor não habilitado para emissão de NF-e |
| `204` | Rejeição: Duplicidade de NF-e |
| `205` | Rejeição: NF-e está denegada na base de dados da SEFAZ |
| `206` | Rejeição: NF-e já está inutilizada na Base de dados da SEFAZ |
| `207` | Rejeição: CNPJ do emitente inválido |
| `208` | Rejeição: CNPJ do destinatário inválido |
| `209` | Rejeição: IE do emitente inválida |
| `210` | Rejeição: IE do destinatário inválida |
| `211` | Rejeição: IE do substituto inválida |
| `212` | Rejeição: Data de emissão NF-e posterior à data de recebimento |
| `213` | Rejeição: CNPJ-Base do Emitente difere do CNPJ-Base do Certificado Digital |
| `214` | Rejeição: Tamanho da mensagem excedeu o limite estabelecido |
| `215` | Rejeição: Falha no schema XML |
| `216` | Rejeição: Chave de Acesso difere da cadastrada |
| `217` | Rejeição: NF-e não consta na base de dados da SEFAZ |
| `218` | Rejeição: NF-e já está cancelada na base de dados da SEFAZ |
| `219` | Rejeição: Circulação da NF-e verificada |
| `220` | Rejeição: Prazo de Cancelamento superior ao previsto na Legislação |
| `221` | Rejeição: Confirmado o recebimento da NF-e pelo destinatário |
| `222` | Rejeição: Protocolo de Autorização de Uso difere do cadastrado |
| `223` | Rejeição: CNPJ do transmissor do lote difere do CNPJ do transmissor da consulta |
| `224` | Rejeição: A faixa inicial é maior que a faixa final |
| `225` | Rejeição: Falha no Schema XML da NF-e |
| `226` | Rejeição: Código da UF do Emitente diverge da UF autorizadora |
| `227` | Rejeição: Erro na Chave de Acesso - Campo ID |
| `228` | Rejeição: Data de Emissão muito atrasada |
| `229` | Rejeição: IE do emitente não informada |
| `230` | Rejeição: IE do emitente não cadastrada |
| `231` | Rejeição: IE do emitente não vinculada ao CNPJ |
| `232` | Rejeição: IE do destinatário não informada |
| `233` | Rejeição: IE do destinatário não cadastrada |
| `234` | Rejeição: IE do destinatário não vinculada ao CNPJ |
| `235` | Rejeição: Inscrição SUFRAMA inválida |
| `236` | Rejeição: Chave de Acesso com dígito verificador inválido |
| `237` | Rejeição: CPF do destinatário inválido |
| `238` | Rejeição: Cabeçalho - Versão do arquivo XML superior à Versão vigente |
| `239` | Rejeição: Cabeçalho - Versão do arquivo XML não suportada |
| `240` | Rejeição: Cancelamento/Inutilização - Irregularidade Fiscal do Emitente |
| `245` | Rejeição: CNPJ Emitente não cadastrado |
| `246` | Rejeição: CNPJ Destinatário não cadastrado |
| `247` | Rejeição: Sigla da UF do Emitente diverge da UF autorizadora |
| `248` | Rejeição: UF do Recibo diverge da UF autorizadora |
| `249` | Rejeição: UF da Chave de Acesso diverge da UF autorizadora |
| `250` | Rejeição: UF diverge da UF autorizadora |
| `251` | Rejeição: UF/Município destinatário não pertence à SUFRAMA |
| `252` | Rejeição: Ambiente informado diverge do Ambiente de recebimento |
| `253` | Rejeição: Dígito Verificador da chave de acesso composta inválido |
| `254` | Rejeição: NF-e complementar não possui NF referenciada |
| `280` | Rejeição: Certificado Transmissor inválido |
| `290` | Rejeição: Certificado Assinatura inválido |
| `291` | Rejeição: Certificado Assinatura Data Validade |
| `292` | Rejeição: Certificado Assinatura sem CNPJ |
| `293` | Rejeição: Certificado Assinatura - erro Cadeia de Certificação |
| `294` | Rejeição: Certificado Assinatura revogado |

---

### Códigos de Rejeição e Denegação (300–399) — Validações de Cadastro e QR-Code

| Código | Descrição |
|--------|-----------|
| `300` | Uso Denegado: Irregularidade fiscal do emitente |
| `301` | Uso Denegado: Irregularidade fiscal do emitente (IE suspensa/baixada/impedida) |
| `302` | Uso Denegado: Irregularidade fiscal do destinatário |
| `303` | Uso Denegado: Destinatário não habilitado a operar na UF |
| `305` | Rejeição: Destinatário bloqueado na UF |
| `306` | Rejeição: IE do destinatário não está ativa na UF |
| `320` | Rejeição: Contranota de Produtor referencia somente NF de outro emitente |
| `321` | Rejeição: NF-e de devolução de mercadoria não possui documento fiscal referenciado |
| `327` | Rejeição: CFOP inválido para Nota Fiscal com finalidade de devolução de mercadoria `[nItem:nnn]` |
| `328` | Rejeição: CFOP de devolução de mercadoria para NF-e que não tem finalidade de devolução de mercadoria |
| `344` | Rejeição: Duplicidade de NF-e informada na Exportação Indireta |
| `345` | Rejeição: Chave de Acesso informada na Exportação Indireta não consta como NF-e referenciada |
| `346` | Rejeição: Somatório das quantidades informadas na Exportação Indireta não corresponde à quantidade total do item |
| `347` | Rejeição: Descrição do combustível diverge da descrição adotada pela ANP |
| `352` | Rejeição: Valor do ICMS Diferido no CST=51 difere do produto Valor ICMS Operação e percentual diferimento |
| `353` | Rejeição: Valor do ICMS no CST=51 não corresponde à diferença do ICMS operação e ICMS diferido |
| `354` | Rejeição: Informado grupo de devolução de tributos para NF-e que não tem finalidade de devolução de mercadoria |
| `355` | Rejeição: Informar o local de saída do País no caso da exportação |
| `356` | Rejeição: Informar o local de saída do País somente no caso da exportação |
| `357` | Rejeição: Chave de Acesso do grupo de Exportação Indireta inexistente `[nRef: xxx]` |
| `358` | Rejeição: Chave de Acesso do grupo de Exportação Indireta cancelada ou denegada `[nRef: xxx]` |
| `359` | Rejeição: NF-e de venda a Órgão Público sem informar a Nota de Empenho |
| `360` | Rejeição: NF-e com Nota de Empenho inválida para a UF |
| `361` | Rejeição: NF-e com Nota de Empenho inexistente na UF |
| `362` | Rejeição: Venda de combustível sem informação do Transportador |
| `364` | Rejeição: Total do valor da dedução do ISS difere do somatório dos itens |
| `365` | Rejeição: Total de outras retenções difere do somatório dos itens |
| `374` | Rejeição: CFOP incompatível com o grupo de tributação `[nItem:nnn]` |
| `388` | Rejeição: Código de Situação Tributária do IPI incompatível com o Código de Enquadramento Legal do IPI |
| `389` | Rejeição: Código Município ISSQN inexistente `[nItem:nnn]` |
| `390` | Rejeição: Nota Fiscal com grupo de devolução de tributos `[nItem:nnn]` |
| `391` | Rejeição: Não informados os dados do cartão de crédito/débito nas Formas de Pagamento |
| `392` | Rejeição: Não informados os dados da operação de pagamento por cartão de crédito/débito |
| `393` | Rejeição: NF-e com o grupo de Informações Suplementares |
| `394` | Rejeição: Nota Fiscal sem a informação do QR-Code |
| `395` | Rejeição: Endereço do site da UF da Consulta via QRCode diverge do previsto |
| `396` | Rejeição: Parâmetro do QR-Code inexistente (chAcesso) |
| `397` | Rejeição: Parâmetro do QR-Code divergente da Nota Fiscal (chAcesso) |
| `398` | Rejeição: Parâmetro nVersao do QR-Code difere do previsto |
| `399` | Rejeição: Parâmetro de Identificação do destinatário no QR-Code para Nota Fiscal sem identificação do destinatário |

---

### Códigos de Rejeição (400–499) — Validações Técnicas

| Código | Descrição |
|--------|-----------|
| `400` | Rejeição: Parâmetro do QR-Code não está no formato hexadecimal (dhEmi) |
| `402` | Rejeição: XML da área de dados com codificação diferente de UTF-8 |
| `403` | Rejeição: O grupo de informações da NF-e avulsa é de uso exclusivo do Fisco |
| `404` | Rejeição: Uso de prefixo de namespace não permitido |
| `405` | Rejeição: Código do país do emitente: dígito inválido |
| `406` | Rejeição: Código do país do destinatário: dígito inválido |
| `407` | Rejeição: O CPF só pode ser informado no campo emitente para a NF-e avulsa |
| `408` | Rejeição: Evento não disponível para Autor pessoa física |
| `409` | Rejeição: Campo cUF inexistente no elemento nfeCabecMsg do SOAP Header |
| `410` | Rejeição: UF informada no campo cUF não é atendida pelo Web Service |
| `411` | Rejeição: Campo versaoDados inexistente no elemento nfeCabecMsg do SOAP Header |
| `417` | Rejeição: Total do ICMS superior ao valor limite estabelecido |
| `418` | Rejeição: Total do ICMS ST superior ao valor limite estabelecido |
| `420` | Rejeição: Cancelamento para NF-e já cancelada |
| `450` | Rejeição: Modelo da NF-e diferente de 55 |
| `451` | Rejeição: Processo de emissão informado inválido |
| `452` | Rejeição: Solicitada resposta assíncrona para lote com somente uma NFC-e |
| `479` | Rejeição: Data de Emissão anterior à data de credenciamento ou anterior à Data de Abertura do estabelecimento |
| `480` | Rejeição: Código Município do Emitente diverge do cadastrado na UF |
| `481` | Rejeição: Código Regime Tributário do emitente diverge do cadastro na SEFAZ |
| `482` | Rejeição: Código do Município do Destinatário diverge do cadastrado na UF |
| `483` | Rejeição: Valor do desconto maior que valor do produto `[nItem:nnn]` |
| `484` | Rejeição: Chave de Acesso com tipo de emissão diferente de 4 |
| `485` | Rejeição: Duplicidade de numeração do EPEC (Modelo, CNPJ, Série e Número) |
| `486` | Rejeição: Não informado o Grupo de Autorização para UF que exige a identificação |
| `487` | Rejeição: Escritório de Contabilidade não cadastrado na SEFAZ |
| `488` | Rejeição: Vendas do Emitente incompatíveis com o Porte da Empresa |
| `489` | Rejeição: CNPJ informado inválido (DV ou zeros) |
| `490` | Rejeição: CPF informado inválido (DV ou zeros) |
| `491` | Rejeição: O tpEvento informado inválido |
| `492` | Rejeição: O verEvento informado inválido |
| `496` | Rejeição: Não informado o tipo de integração no pagamento com cartão de crédito/débito |

---

### Códigos de Rejeição (500–599) — Validações de Dados, Cálculos e Somatórios

| Código | Descrição |
|--------|-----------|
| `501` | Rejeição: Pedido de Cancelamento intempestivo (NF-e autorizada há mais de 7 dias / prazo estadual) |
| `502` | Rejeição: Erro na Chave de Acesso - Campo Id não corresponde à concatenação dos campos correspondentes |
| `503` | Rejeição: Série utilizada fora da faixa permitida no SCAN (900-999) |
| `504` | Rejeição: Data de Entrada/Saída posterior ao permitido |
| `505` | Rejeição: Data de Entrada/Saída anterior ao permitido |
| `506` | Rejeição: Data de Saída menor que a Data de Emissão |
| `507` | Rejeição: O CNPJ do destinatário/remetente não deve ser informado em operação com o exterior |
| `508` | Rejeição: CST incompatível na operação com Não Contribuinte |
| `509` | Rejeição: Informado código de município diferente de "9999999" para operação com o exterior |
| `510` | Rejeição: Operação com Exterior e Código País destinatário é 1058 (Brasil) ou não informado |
| `511` | Rejeição: Não é de Operação com Exterior e Código País destinatário difere de 1058 (Brasil) |
| `512` | Rejeição: CNPJ do Local de Retirada inválido |
| `513` | Rejeição: Código Município do Local de Retirada deve ser 9999999 para UF retirada = EX |
| `528` | Rejeição: Valor do ICMS difere do produto BC e Alíquota |
| `529` | Rejeição: CST incompatível na operação com Contribuinte Isento de Inscrição Estadual |
| `530` | Rejeição: Operação com tributação de ISSQN sem informar a Inscrição Municipal |
| `531` | Rejeição: Total da BC ICMS difere do somatório dos itens |
| `532` | Rejeição: Total do ICMS difere do somatório dos itens |
| `533` | Rejeição: Total da BC ICMS-ST difere do somatório dos itens |
| `534` | Rejeição: Total do ICMS-ST difere do somatório dos itens |
| `535` | Rejeição: Total do Frete difere do somatório dos itens |
| `536` | Rejeição: Total do Seguro difere do somatório dos itens |
| `537` | Rejeição: Total do Desconto difere do somatório dos itens |
| `538` | Rejeição: Total do IPI difere do somatório dos itens |
| `539` | Rejeição: Duplicidade de NF-e, com diferença na Chave de Acesso |
| `546` | Rejeição: NF-e de devolução com valor do ICMS superior à NF-e devolvida |
| `566` | Rejeição: NF-e de devolução com valor do FCP superior à NF-e devolvida |
| `570` | Rejeição: Tipo de Emissão 3, 6 ou 7 só é válido nas contingências SCAN/SVC |
| `587` | Rejeição: Usar somente o namespace padrão da NF-e |
| `588` | Rejeição: Não é permitida a presença de caracteres de edição no início/fim da mensagem |
| `589` | Rejeição: Número do NSU informado superior ao maior NSU da base de dados da SEFAZ |
| `590` | Rejeição: Informado CST para emissor do Simples Nacional (CRT=1) |
| `591` | Rejeição: Informado CSOSN para emissor que não é do Simples Nacional (CRT diferente de 1) |
| `592` | Rejeição: A NF-e deve ter pelo menos um item de produto sujeito ao ICMS |
| `593` | Rejeição: CNPJ-Base consultado difere do CNPJ-Base do Certificado Digital |
| `594` | Rejeição: O número de sequência do evento informado é maior que o permitido |
| `595` | Rejeição: Obrigatória a informação da justificativa do evento |
| `596` | Rejeição: Evento apresentado fora do prazo |
| `597` | Rejeição: CFOP de Importação e não informado dados de IPI |

---

### Códigos de Rejeição (600–699) — Validações de Operações e Totais

| Código | Descrição |
|--------|-----------|
| `600` | Rejeição: CSOSN incompatível na operação com Não Contribuinte |
| `601` | Rejeição: Total do II difere do somatório dos itens |
| `602` | Rejeição: Total do PIS difere do somatório dos itens sujeitos ao ICMS |
| `604` | Rejeição: Total do COFINS difere do somatório dos itens sujeitos ao ICMS |
| `607` | Rejeição: Total do ISS difere do somatório dos itens |
| `608` | Rejeição: Total do PIS difere do somatório dos itens sujeitos ao ISSQN |
| `609` | Rejeição: Total do COFINS difere do somatório dos itens sujeitos ao ISSQN |
| `610` | Rejeição: Total da NF difere do somatório dos valores que compõem o valor total da NF |
| `613` | Rejeição: Chave de Acesso difere da existente em BD |
| `614` | Rejeição: Chave de Acesso inválida (Código UF inválido) |
| `615` | Rejeição: Chave de Acesso inválida (Ano menor que 06 ou Ano maior que Ano corrente) |
| `616` | Rejeição: Chave de Acesso inválida (Mês < 1 ou Mês > 12) |
| `622` | Rejeição: Chave de acesso de NF-e inválida (Ano < 2005 ou Ano maior que Ano corrente) |
| `623` | Rejeição: Chave de acesso de NF-e inválida (Mês = 0 ou Mês > 12) |
| `624` | Rejeição: Chave de acesso de NF-e inválida (CNPJ zerado ou dígito inválido) |
| `625` | Rejeição: Chave de acesso de NF-e inválida (modelo diferente de 55) |
| `626` | Rejeição: Chave de acesso de NF-e inválida (número NF = 0) / CFOP de operação isenta para ZFM diferente do previsto |
| `628` | Rejeição: Total da NF superior ao valor limite estabelecido pela SEFAZ |
| `660` | Rejeição: CFOP de Combustível e não informado grupo de combustível da NF-e |
| `673` | Rejeição: CT-e informado não pode estar cancelado/denegado na base da SEFAZ |
| `690` | Rejeição: Pedido de cancelamento para NF-e com CT-e ou MDF-e |
| `693` | Rejeição: Alíquota de ICMS superior à definida para a operação interestadual |
| `694` | Rejeição: Não informado o grupo de ICMS para a UF de destino |
| `696` | Rejeição: Operação com não contribuinte deve indicar operação com consumidor final |

---

### Códigos de Rejeição (700–799) — Validações de Tributos e Regras NFC-e

| Código | Descrição |
|--------|-----------|
| `700` | Rejeição: Total da quantidade tributada do ICMS monofásico próprio difere do somatório dos itens |
| `701` | Rejeição: Não informada Nota Fiscal referenciada |
| `702` | Rejeição: NFC-e não é aceita pela UF do Emitente |
| `703` | Rejeição: Data-Hora de Emissão posterior ao horário de recebimento |
| `704` | Rejeição: NFC-e com Data-Hora de emissão atrasada |
| `705` | Rejeição: NFC-e com data de entrada/saída |
| `706` | Rejeição: NFC-e para operação de entrada |
| `707` | Rejeição: NFC-e para operação interestadual ou com o exterior |
| `708` | Rejeição: NFC-e não pode referenciar documento fiscal |
| `709` | Rejeição: NFC-e com formato de DANFE inválido |
| `710` | Rejeição: NF-e com formato de DANFE inválido |
| `711` | Rejeição: NF-e com contingência off-line |
| `712` | Rejeição: NFC-e com contingência off-line para a UF |
| `720` | Rejeição: Na operação com Exterior deve ser informada tag idEstrangeiro |
| `721` | Rejeição: Informado idEstrangeiro e Operação não é com consumidor final |
| `725` | Rejeição: NFC-e com CFOP inválido |
| `728` | Rejeição: NF-e sem informação da IE do destinatário |
| `730` | Rejeição: NFC-e com Inscrição Suframa |
| `750` | Rejeição: NFC-e com valor total superior ao permitido para destinatário não identificado |
| `781` | Rejeição: Emissor não habilitado para emissão da NFC-e / NF-e |
| `797` | Rejeição: Valor total do ICMS Interestadual da UF de destino difere do somatório dos itens |
| `798` | Rejeição: Valor total do ICMS relativo ao Fundo de Combate à Pobreza (FCP) da UF de destino difere do somatório do valor dos itens |
| `799` | Rejeição: Valor total do ICMS Interestadual da UF de destino difere do somatório dos itens |

---

### Códigos de Rejeição (800–899) — Validações Diversas (CEST, FCP, Pagamento e QR-Code)

| Código | Descrição |
|--------|-----------|
| `801` | Rejeição: CST incompatível com o grupo de tributação do ICMS |
| `802` | Rejeição: Código CEST não informado |
| `803` | Rejeição: Código CEST inválido / Valor do ICMS relativo ao FCP informado difere do calculado |
| `804` | Rejeição: Informado CEST com NCM incompatível |
| `805` | Rejeição: A SEFAZ do destinatário não permite Contribuinte Isento de Inscrição Estadual |
| `806` | Rejeição: Operação com ICMS-ST sem informação do CEST |
| `807` | Rejeição: NFC-e com grupo de ICMS para a UF do destinatário |
| `817` | Rejeição: Unidade Tributável incompatível com o NCM informado na operação com Comércio Exterior `[nItem:nnn]` |
| `861` | Rejeição: Total do FCP difere do somatório dos itens |
| `862` | Rejeição: Total do FCP ST difere do somatório dos itens |
| `866` | Rejeição: Ausência de troco quando o valor dos pagamentos informados for maior que o total da nota |
| `869` | Rejeição: Valor do troco incorreto |
| `870` | Rejeição: Data de validade incompatível com data de fabricação `[nItem:nnn]` |
| `871` | Rejeição: O campo Forma de Pagamento deve ser preenchido com a opção "Sem Pagamento" |
| `872` | Rejeição: Informado Duplicata Mercantil como Forma de Pagamento |
| `873` | Rejeição: Operação com medicamentos não informados os campos de rastreabilidade `[nItem:nnn]` |
| `874` | Rejeição: Percentual de FCP inválido `[nItem:nnn]` |
| `875` | Rejeição: Percentual de FCP ST inválido `[nItem:nnn]` |
| `876` | Rejeição: Operação interestadual para Consumidor Final e valor do FCP informado |
| `877` | Rejeição: Nota Fiscal sem a informação da URL de consulta por chave de acesso |
| `878` | Rejeição: Endereço do site da UF da Consulta por chave de acesso diverge do previsto |
| `879` | Rejeição: Informado item "Produzido em Escala NÃO Relevante" e não informado CNPJ do Fabricante |
| `897` | Rejeição: Código numérico em formato inválido |

---

### Códigos de Rejeição (900–999) — Validações Específicas

| Código | Descrição |
|--------|-----------|
| `900` | Rejeição: Data de vencimento da parcela não informada ou menor que a data de emissão |
| `904` | Rejeição: Informado indevidamente campo valor de pagamento |
| `922` | Rejeição: Contranota de Produtor só pode referenciar NF-e ou NF de Produtor Modelo 4 |
| `923` | Rejeição: Referenciado documento de operação interna em operação interestadual ou com o exterior |
| `924` | Rejeição: Informado Cupom Fiscal referenciado |
| `925` | Rejeição: NF-e com identificação de estrangeiro e inscrição estadual informada para destinatário |
| `926` | Rejeição: Operação com Exterior e país de destino igual a Brasil |
| `927` | Rejeição: Número do item fora da ordem sequencial |
| `928` | Rejeição: Informado código de benefício fiscal para CST sem benefício fiscal `[nItem:nnn]` |
| `929` | Rejeição: Informado CST de diferimento sem as informações de diferimento `[nItem:nnn]` |
| `930` | Rejeição: CST com benefício fiscal e não informado o código de benefício fiscal `[nItem:nnn]` |
| `931` | Rejeição: CST não corresponde ao tipo de código de benefício fiscal `[nItem:nnn]` |
| `932` | Rejeição: Informada modalidade de determinação da BC da ST como MVA e não informado o campo pMVAST `[nItem:nnn]` |
| `933` | Rejeição: Informada modalidade de determinação da BC da ST diferente de MVA e informado o campo pMVAST `[nItem:nnn]` |
| `934` | Rejeição: Não informado valor do ICMS desonerado ou o Motivo de desoneração `[nItem:nnn]` |
| `935` | Rejeição: Valor total da Base de Cálculo superior ao valor limite estabelecido |
| `936` | Rejeição: Razão Social do emitente diverge do informado no cadastro da SEFAZ |
| `938` | Rejeição: Não informada vBCSTRet, pST, vICMSSubstituto e vICMSSTRet |
| `946` | Rejeição: Informado código de benefício fiscal incorreto ou inexistente na UF `[nItem:nnn]` |
| `958` | Rejeição: Somatório dos percentuais originários para a UF do combustível diverge de 100 |
| `960` | Rejeição: Obrigatório o preenchimento de Grupo de Tributação do ICMS monofásica sobre combustíveis |
| `963` | Rejeição: Tipo de pagamento não aceita o grupo de cartões ou boletos `[nOcor:999]` |
| `965` | Rejeição: Valor do troco acima do permitido |
| `972` | Rejeição: Obrigatórias as informações do responsável técnico |
| `977` | Rejeição: Identificador do CSRT revogado |
| `997` | Rejeição: Série já vinculada a outra Inscrição Estadual deste CNPJ |
| `998` | Uso Denegado: Emissão monitorada de NF-e |
| `999` | Rejeição: Erro não catalogado (informar a mensagem de erro capturado no tratamento da exceção) |

---

### Códigos de Rejeição (1000+) — Reforma Tributária (IBS / CBS / IS — NT 2025.002-RTC)

Com a Reforma Tributária do Consumo (NT 2025.002-RTC e atualizações), a SEFAZ passou a utilizar códigos `cStat` de 4 dígitos a partir de `1000` para validar os novos tributos (**IBS**, **CBS** e **Imposto Seletivo**).

| Código | Descrição |
|--------|-----------|
| `1000` | Rejeição: Município do fato gerador do IBS (`cMunFGIBS`) informado indevidamente |
| `1001` | Rejeição: NF-e com finalidade de débito ou crédito somente para IBS/CBS |
| `1002` | Rejeição: NF-e sem informação de ICMS / ISSQN |
| `1003` | Rejeição: NF-e de crédito faz referência a documento fiscal diferente de NF-e modelo 55 |
| `1004` | Rejeição: Valor total da NF-e com IBS / CBS / IS (`vNFTot`) não informado |
| `1005` | Rejeição: Operação presencial fora do estabelecimento sem informação do município do fato gerador do IBS |
| `1010` | Rejeição: NF-e com referenciamento de documento em nível de nota e em nível de item |
| `1026` | Rejeição: Alíquota do IBS da UF (`pIBSUF`) inválida (deve ser igual a 0,1% para documento emitido em 2026) |
| `1037` | Rejeição: Alíquota da CBS (`pCBS`) inválida (deve ser igual a 0,9% para documento emitido em 2026) |
| `1050` | Rejeição: Inconsistência no Código de Classificação Tributária (`cClassTrib`) |
| `1115` | Rejeição: Grupo `IBSCBS` não informado |
| `1148` | Rejeição: NF-e referenciada de pagamento antecipado informada indevidamente |
| `1149` | Rejeição: NF-e referenciada de pagamento antecipado inexistente |
| `1150` | Rejeição: NF-e referenciada de pagamento antecipado deve ser do tipo débito |

---

## Observações Importantes

1. **Códigos negativos (`-1` a `-100`)**: Retornos locais do emissor SmartDFe/FiscalBox (não chegam a representar autorização definitiva na SEFAZ). No caso de `-100`, a nota foi gravada em contingência offline e será sincronizada automaticamente.
2. **Códigos `100–199`**: Indicam processamento bem-sucedido, autorização, cancelamento, inutilização ou status da operação/lote na SEFAZ.
3. **Códigos `200–999` e `1000+`**: Indicam rejeições que impedem a autorização da NF-e/NFC-e (com exceção dos códigos de denegação). Como a nota rejeitada não tem valor fiscal, o erro deve ser corrigido no ERP/PDV e a nota pode ser retransmitida com a mesma numeração.
4. **Códigos com `[nItem:nnn]`**: Indicam o número sequencial do item específico da nota que apresenta problema.
5. **Códigos `300–303` e `110`**: Indicam **Denegação de Uso** (irregularidade fiscal do emitente ou destinatário na SEFAZ). Diferente da rejeição, uma nota denegada **não** pode ter seu número reutilizado.

---

## Fontes e Atualizações

Esta tabela é baseada na Wiki oficial da Elgin e nas Notas Técnicas vigentes da SEFAZ (incluindo o MOC e a NT 2025.002-RTC), podendo sofrer alterações conforme novas publicações do Fisco:

- **Wiki SmartDFe Elgin**: https://github.com/ElginDeveloperCommunity/SmartDFeElgin/wiki
- **Portal Nacional da NF-e**: https://www.nfe.fazenda.gov.br
- **Manual de Orientação do Contribuinte (MOC)** e **Notas Técnicas vigentes**

**Última atualização**: Dezembro 2026
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Retorno do envio de XML pelo SmartDFe</h1>
<p>Ao enviar um XML de NF-e (modelo 55) ou NFC-e (modelo 65) utilizando o SmartDFe, o sistema retornará um conjunto de informações contendo dados de processamento interno, validações da SEFAZ e informações do documento fiscal.</p>
<hr>
<h2>Campos retornados</h2>

Campo | Descrição
-- | --
Error | Código de status retornado pelo emissor ou pela SEFAZ indicando sucesso ou erro no processamento.
SignatureValue | Assinatura digital da NF-e/NFC-e gerada a partir do certificado digital, garantindo autenticidade e integridade do documento.
Tempo comando (ms) | Tempo total, em milissegundos, que o sistema interno levou para executar o comando solicitado.
Tempo médio SEFAZ (ms) | Tempo médio de resposta da SEFAZ durante o envio ou consulta do documento fiscal.
TpAmb | Tipo de ambiente: 1 = Produção, 2 = Homologação.
Version Agent | Versão do agente emissor SmartDFe utilizada na operação.
cStat | Código de status retornado pela SEFAZ ou pelo emissor.
certificateExpiryCountdown | Quantidade de dias restantes para a expiração do certificado digital.
certificateExpirationDate | Data de expiração do certificado digital utilizado na assinatura.
chNFe | Chave de acesso da NF-e/NFC-e (44 dígitos), identificador único do documento fiscal.
command | Comando executado no processo (ex.: emitir, consultar, cancelar).
data | Dados adicionais enviados ou retornados durante o processamento da operação.
dhRecibo | Data e hora do recibo retornado pela SEFAZ quando o documento é autorizado.
digVal | Hash do XML assinado (Digital Value), utilizado pela SEFAZ para validação da integridade.
licenseExpiryCountdown | Quantidade de dias restantes para a expiração da licença do software emissor.
modeloDFe | Modelo do documento fiscal: 65 = NFC-e, 55 = NF-e.
nNF | Número da nota fiscal (ex.: 12345).
nProto | Número do protocolo de autorização retornado pela SEFAZ.
pdfBase64 | Conteúdo do DANFE em formato PDF codificado em Base64, quando gerado no processo.
pdfStatus | Status da geração do PDF (ex.: Success, Error, Pending).
pendingContingencyInvoices | Quantidade de notas emitidas em contingência que ainda aguardam envio à SEFAZ.
serie | Série da nota fiscal.
totalNF | Valor total da nota fiscal.
tpEmis | Tipo de emissão: 1 = Normal, 9 = Contingência Offline, entre outros.
uuid | Identificador único interno da operação no sistema emissor.
xMotivo | Mensagem descritiva retornada pela SEFAZ referente ao código cStat (ex.: "Autorizado o uso da NF-e").


<hr>
<p>Essas informações permitem ao integrador acompanhar o status da nota, validar autorizações, capturar xml autorizado para impressão, monitorar tempos de resposta e tratar cenários de erro ou contingência.</p></body></html><!--EndFragment-->
</body>
</html>
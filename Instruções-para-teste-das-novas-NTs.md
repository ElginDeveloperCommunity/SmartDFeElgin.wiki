# Instruções para teste das novas NTs

## 1. Atualizar o software

- Acesse o **Portal Veraciti**.
- Selecione o dispositivo desejado.
- Acesse **Histórico de Comando**.
- Clique em **Enviar Comando** e selecione **Atualizar Software**.
- Aguarde até que o status do comando seja **Sucesso**.

## 2. Habilitar as novas configurações

Após a atualização, acesse o caminho:

`C:\SmartNFCe\emissor`

Abra o arquivo **SmartNFCeConfig** e, dentro do bloco `"NFCe"`, acrescente as seguintes linhas:

```json
"ValorLiquidoItem": "on",
"SimplesNacional": "on",
```

**Importante:** Após salvar o arquivo, reinicie o serviço **SmartNFCe - Emissor Fiscal** para que as novas configurações sejam aplicadas.

## 3. Realizar os testes

Após reiniciar o serviço, já é possível realizar os testes utilizando as novas tags em **ambiente de homologação**.

**Observação:** Por padrão, essas funcionalidades estão configuradas para serem habilitadas automaticamente em **14/12/2026**, data prevista para a liberação das NTs em produção. Portanto, a configuração manual é necessária apenas para antecipar os testes em homologação.

---

## 4. Alteração de porta – E1APINotas

**Importante:** A E1APINotas foi incorporada ao serviço **SmartDFe Hub**.

A partir de agora, substitua a porta **4001** pela porta **8776** nas requisições.

Todos os endpoints, tags, parâmetros, formatos de resposta e comportamentos permanecem exatamente iguais.

**A única alteração necessária na integração é a porta de comunicação.**
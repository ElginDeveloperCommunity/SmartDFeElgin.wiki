# Instruções para Teste das Novas NTs e Migração de Porta

Guia passo a passo para atualização do software, liberação das flags em ambiente de homologação e ajuste da porta de comunicação da API.

---

## 1. Atualizar o Software

1. Acesse o **Portal Veraciti**.
2. Selecione o dispositivo desejado.
3. Acesse a aba **Histórico de Comando**.
4. Clique em **Enviar Comando** e selecione a opção **Atualizar Software**.
5. Aguarde até que o status da execução mude para **Sucesso**.

---

## 2. Habilitar as Novas Configurações

Após a conclusão da atualização no dispositivo:

1. Acesse o diretório:
   ```text
   C:\SmartNFCe\emissor
   ```
2. Abra o arquivo de configuração **`SmartNFCeConfig`** (formato JSON).
3. Localize o bloco `"NFCe"` e adicione as seguintes propriedades:
   ```json
   "ValorLiquidoItem": "on",
   "SimplesNacional": "on",
   ```
4. Salve o arquivo.

> [!IMPORTANT]
> **Reinício do Serviço:**  
> Após salvar as alterações no arquivo de configuração, reinicie o serviço do Windows **SmartNFCe - Emissor Fiscal** para que as novas diretivas entrem em vigor.

---

## 3. Alteração de Porta — E1APINotas (Pré-requisito para os testes)

> [!IMPORTANT]
> **Incorporação ao SmartDFe Hub:**  
> O serviço **E1APINotas** foi incorporado ao **SmartDFe Hub**. Para que as novas tags sejam processadas corretamente nos testes, é obrigatório alterar a porta de comunicação na sua aplicação antes de enviar as notas.  
> Nas requisições HTTP, substitua a porta antiga **`4001`** pela nova porta **`8776`**.

* **O que muda na integração:** Apenas a porta no endereço base da URL (exemplo: de `http://localhost:4001/...` para `http://localhost:8776/...`).
* **O que permanece inalterado:** Todos os endpoints, rotas, tags, parâmetros enviados, formatos de resposta e regras de negócio permanecem 100% idênticos.

---

## 4. Realizar os Testes em Homologação

Com o serviço reiniciado e a porta atualizada para **`8776`**, o ambiente está pronto para os testes das novas tags da Reforma Tributária em **ambiente de homologação**.

> [!NOTE]
> **Ativação Automática em Produção:**  
> Por padrão, essas funcionalidades serão ativadas de forma automática em **14/12/2026** (data prevista para a entrada em produção das NTs na SEFAZ). Portanto, a configuração manual no arquivo `SmartNFCeConfig` é requerida exclusivamente para **antecipar os testes em homologação**.
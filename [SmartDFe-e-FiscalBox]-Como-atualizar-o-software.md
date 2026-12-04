# Guia de Atualização de Software de Dispositivos

No Console Veraciti, manter os dispositivos (como o SmartNFCe) e os agentes integradores atualizados é fundamental para garantir a estabilidade das emissões, a segurança dos dados e o cumprimento das normativas fiscais.

## Como identificar uma atualização disponível

Na tela de **Dispositivos** (`/devices`), observe a coluna de *Status*. Quando um equipamento estiver desatualizado, aparecerá uma tag indicativa azul com a mensagem **"Atualização disponível"** logo ao lado do seu status atual. Esse ícone é o aviso de que uma nova versão do software já pode ser instalada.

<img src="/knowledge/imagens/6b12f22a706b00a30ce87b03" alt="Tag de atualização disponível na tela de Dispositivos" width="800" />

<img src="/knowledge/imagens/6b12f23a706b00a30ce87b04" alt="Detalhe do aviso de atualização disponível" width="800" />

---

## Métodos de Atualização

Para realizar a atualização, o sistema utiliza a arquitetura de **Comandos Remotos**. Existem duas maneiras de executar esse procedimento: individualmente ou em lote.

### Método 1: Atualização Individual (Por Dispositivo)

Recomendado quando você precisa testar a atualização em um caixa específico ou atualizar um único terminal isolado.

1. Acesse a aba **Dispositivos** (`/devices`) no menu lateral.
2. Identifique o equipamento que possui o aviso de atualização disponível.
3. Clique sobre o nome/ID do dispositivo para abrir a sua tela de detalhes.
4. Dentro do perfil do dispositivo, acesse a área de **Histórico de comandos** (ou aba de ações).

   <img src="/knowledge/imagens/6b12f269706b00a30ce87b05" alt="Histórico de comandos no perfil do dispositivo" width="800" />

5. Utilize o botão para **Enviar Comando**.
6. Na lista de ações, selecione o comando para **Atualização de software** e confirme o envio.

   <img src="/knowledge/imagens/6b12f285706b00a30ce87b06" alt="Botão Enviar Comando no dispositivo" width="800" />

   <img src="/knowledge/imagens/6b12f2b3706b00a30ce87b07" alt="Seleção do comando de atualização de software" width="800" />

   <img src="/knowledge/imagens/6b12f2ba706b00a30ce87b08" alt="Confirmação do envio do comando" width="800" />

### Método 2: Atualização em Lote (Menu Comandos)

Recomendado para rotinas de manutenção onde é necessário atualizar todos os caixas de uma empresa ou fazer uma atualização geral.

1. Acesse a aba **Comandos** (`/commands`) no menu principal.
2. Clique no botão de **Enviar Comando**.

   <img src="/knowledge/imagens/6b12f2d4706b00a30ce87b09" alt="Tela de Comandos com botão Enviar Comando" width="800" />

3. No formulário de envio, configure a ação:
   * **Comando**: Selecione a opção para atualizar o software/agente.
   * **Alvo/Filtro**: Escolha se o comando será disparado para uma **Empresa específica** (atualizando todos os dispositivos dela) ou se será um comando mais abrangente.

   <img src="/knowledge/imagens/6b12f2e5706b00a30ce87b0a" alt="Formulário de envio de comando em lote" width="800" />

4. **Execução**: Escolha se deseja que a atualização ocorra imediatamente ou faça o **agendamento** para um horário fora do expediente (evitando paradas de caixa).
5. Envie o comando.

> **Dica:** Independentemente do método escolhido, você pode acompanhar o progresso das atualizações acessando os detalhes do comando na tela `/commands`. Lá você verá o histórico individual informando se a atualização foi bem-sucedida ou se houve falha em cada equipamento.

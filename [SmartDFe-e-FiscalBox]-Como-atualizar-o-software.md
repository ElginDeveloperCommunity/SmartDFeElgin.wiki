# Guia de Atualização de Software de Dispositivos

No Console Veraciti, manter os dispositivos (como o SmartNFCe) e os agentes integradores atualizados é fundamental para garantir a estabilidade das emissões, a segurança dos dados e o cumprimento das normativas fiscais.

## Como identificar uma atualização disponível

Na tela de **Dispositivos** (`/devices`), observe a coluna de *Status*. Quando um equipamento estiver desatualizado, aparecerá uma tag indicativa azul com a mensagem **"Atualização disponível"** logo ao lado do seu status atual. Esse ícone é o aviso de que uma nova versão do software já pode ser instalada.

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/f9bfbed7-7fae-487f-aac8-641e5f18a2c9" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/eba36191-569b-4014-a6a6-069e322fa0ca" />


---

## Métodos de Atualização

Para realizar a atualização, o sistema utiliza a arquitetura de **Comandos Remotos**. Existem duas maneiras de executar esse procedimento: individualmente ou em lote.

### Método 1: Atualização Individual (Por Dispositivo)

Recomendado quando você precisa testar a atualização em um caixa específico ou atualizar um único terminal isolado.

1. Acesse a aba **Dispositivos** (`/devices`) no menu lateral.
2. Identifique o equipamento que possui o aviso de atualização disponível.
3. Clique sobre o nome/ID do dispositivo para abrir a sua tela de detalhes.
4. Dentro do perfil do dispositivo, acesse a área de **Histórico de comandos** (ou aba de ações).

   <img src="https://github.com/user-attachments/assets/91df5d51-a94e-49e6-adf6-1c97df766e60" alt="Histórico de comandos no perfil do dispositivo" width="800" />

5. Utilize o botão para **Enviar Comando**.
6. Na lista de ações, selecione o comando para **Atualização de software** e confirme o envio.

   <img src="https://github.com/user-attachments/assets/d81e4a1a-c2ad-4925-91d3-9d766a3983f2" alt="Botão Enviar Comando no dispositivo" width="800" />


   <img src="https://github.com/user-attachments/assets/4f4dae37-5e35-4bae-ae28-cf92d8c4708a" alt="Seleção do comando de atualização de software" width="800" />


   <img src="https://github.com/user-attachments/assets/71149884-8ba2-428f-ab51-3e42973f225d"  alt="Confirmação do envio do comando" width="800" />



### Método 2: Atualização em Lote (Menu Comandos)

Recomendado para rotinas de manutenção onde é necessário atualizar todos os caixas de uma empresa ou fazer uma atualização geral.

1. Acesse a aba **Comandos** (`/commands`) no menu principal.
2. Clique no botão de **Enviar Comando**.

   <img src="https://github.com/user-attachments/assets/b5f42f34-9d4a-44bb-a499-8eea5d9a5d4b"  alt="Tela de Comandos com botão Enviar Comando" width="800" />


3. No formulário de envio, configure a ação:
   * **Comando**: Selecione a opção para atualizar o software/agente.
   * **Alvo/Filtro**: Escolha se o comando será disparado para uma **Empresa específica** (atualizando todos os dispositivos dela) ou se será um comando mais abrangente.

   <img src="https://github.com/user-attachments/assets/df81adf6-5a7a-46bf-905e-8bcc2a3628bf" alt="Formulário de envio de comando em lote" width="800" />


4. **Execução**: Escolha se deseja que a atualização ocorra imediatamente ou faça o **agendamento** para um horário fora do expediente (evitando paradas de caixa).
5. Envie o comando.

> **Dica:** Independentemente do método escolhido, você pode acompanhar o progresso das atualizações acessando os detalhes do comando na tela `/commands`. Lá você verá o histórico individual informando se a atualização foi bem-sucedida ou se houve falha em cada equipamento.

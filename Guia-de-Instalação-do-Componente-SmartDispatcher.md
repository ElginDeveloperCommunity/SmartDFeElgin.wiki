# Guia de Instalação do Componente SmartDispatcher

## Antes de iniciar a instalação

É importante compreender o funcionamento da solução e seus principais componentes.

### Portal Veraciti
<img src="https://github.com/user-attachments/assets/11cc8e9e-f866-4c81-b446-27341c1ca364" width="600">

O Portal Veraciti é uma plataforma em nuvem para gestão de documentos fiscais eletrônicos. Por meio dela, é possível acessar as notas custodiadas, visualizar dashboards, realizar atualizações de certificado digital, entre outras funcionalidades administrativas e de monitoramento.

### SmartDispatcher
<img src="https://github.com/user-attachments/assets/90471de9-9226-4e0e-ae2a-56724bc14563" width="600">

O SmartDispatcher é o agente instalado localmente no PDV ou em um servidor, responsável por capturar os documentos fiscais eletrônicos. Ele monitora uma pasta configurada durante a instalação, onde identifica e custodiará os arquivos XML autorizados. Esses XMLs serão então disponibilizados no Portal Veraciti, com atualização automática de status, desde que os eventos fiscais também estejam presentes na pasta monitorada.

### Pasta Monitorada
<img src="https://github.com/user-attachments/assets/e8b4bd03-e261-4ae0-81df-d6ef3cd90b69" width="600">

A pasta monitorada deve conter apenas os XMLs emitidos por um único CNPJ. Durante a ativação da licença, o SmartDispatcher habilita apenas um CNPJ por instalação/licença. Caso sua estrutura contenha documentos de vários CNPJs em uma mesma pasta, será necessário realizar uma adequação prévia antes de iniciar o processo de instalação.

## Etapas de Instalação

1. Instalação local  
2. Configuração inicial  
3. Ativação e validação da licença  
4. Autorização do dispositivo na plataforma Veraciti  

## Vídeo Tutorial

Assista ao vídeo tutorial para acompanhar o passo a passo completo da instalação:

<a href="https://youtu.be/iyzJwYkczeA">
  <img src="https://img.youtube.com/vi/iyzJwYkczeA/maxresdefault.jpg" alt="Vídeo Tutorial de Instalação" width="600">
</a>

**[▶️ Assistir no YouTube](https://youtu.be/iyzJwYkczeA)**

# Guia de Integração — Elgin Veraciti: Emissores Terceiros

A linha completa de documentos fiscais da Elgin oferece praticidade e segurança para que a Software House possa focar no principal objetivo do seu software. Disponibilizamos um software para Windows que monitora o diretório onde seu sistema armazena os XMLs, realizando a custódia dos documentos fiscais de forma automática.

<img height="300" alt="WhatsApp Image 2026-04-28 at 14 43 57 (1)" src="https://github.com/user-attachments/assets/0e900d08-a4c6-4fad-b477-7a54d9670279" />

---

## Visão Geral

O **Elgin SmartDispatcher** é um software instalado no sistema operacional Windows que monitora diretórios configurados e captura os XMLs dos documentos fiscais e seus eventos relacionados.

**Características principais:**

- Compatível exclusivamente com sistemas operacionais **Windows**
- Pode ser instalado localmente no computador PDV do estabelecimento ou em um servidor local dedicado
- Realiza a captura e custódia de documentos fiscais **NFe** e **NFCe** no portal Veraciti
- Armazena os documentos em nuvem segura com retenção de **11 anos**
- Não requer integração — apenas a instalação do componente

---

## Como Iniciar

### 1. Contato com a Equipe Elgin

Entre em contato com nosso time de especialistas pelo canal oficial de WhatsApp:

> 📱 **+55 11 99851-9559** — selecione a **opção 2**

Um especialista irá criar seu cadastro no portal **Veraciti** e gerar:

- **Client ID** — código da sua empresa gerado pela plataforma
- **Licença de teste** — licença para ativação do software

### 2. Instalação do Componente

Com o Client ID em mãos, faça o download do instalador:

🔗 [Baixar Instalador](https://github.com/ElginDeveloperCommunity/SmartDFeElgin/tree/master/PortalVeraciti)

Em seguida, siga o tutorial oficial de instalação e ativação:

🔗 [Guia de Instalação do Elgin SmartDispatcher](#)

---

## Procedimento de Instalação

### Pré-requisitos

Antes de iniciar, certifique-se de ter em mãos:

- **Licença** fornecida pela Elgin
- **Client ID** gerado no portal Veraciti
- **Certificado digital** do cliente e respectiva senha
- Permissão de administrador no sistema operacional Windows

---

### Passo 1 — Download e Instalação

1. Acesse o repositório oficial da Elgin no GitHub e baixe o instalador **SmartDispatcher**
2. Após o download, clique com o **botão direito** sobre o arquivo e selecione **"Executar como administrador"**
3. Na tela do instalador, aceite os termos de uso
4. Clique em **"Avançar"** e em seguida em **"Instalar"**
5. Aguarde até que a instalação seja concluída

---

### Passo 2 — Configuração Inicial

Ao término da instalação, a tela de configuração do aplicativo será exibida automaticamente. Preencha os campos conforme abaixo:

| Campo | Descrição |
|---|---|
| **Diretório NF-e / NFC-e** | Caminho onde seu software armazena os XMLs dos documentos fiscais |
| **Licença** | Código de licença fornecido pela Elgin |
| **Client ID** | Código gerado pela Elgin ao cadastrar sua empresa no portal Veraciti |
| **Certificado** | Veja as opções abaixo |

**Opções de certificado digital:**

- **Opção A:** Selecione manualmente o local onde o certificado digital está armazenado e informe a senha correspondente
- **Opção B:** Utilize o diretório padrão `C:\SmartDispatcher\certificados` com a senha `12345678`

Após preencher todos os campos, clique em **"Salvar"** e depois em **"Concluir"**

---

### Passo 3 — Ativação do Serviço

1. Abra o **Gerenciador de Serviços do Windows**
   - Atalho: `Win + R` → digite `services.msc` → pressione Enter
2. Localize o serviço chamado **"SmartDispatcher"**
3. Clique em **"Iniciar"** para ativá-lo

---

### Passo 4 — Validação da Licença

1. Acesse a pasta `C:\SmartDispatcher`
2. Abra o arquivo **`logs.txt`**
3. Verifique se as seguintes confirmações estão presentes no log:
   - ✅ Licença ativada com sucesso
   - ✅ Sistema operacional e em execução
   - ✅ Token enviado corretamente para a plataforma Veraciti

---

### Passo 5 — Autorização na Plataforma Veraciti

1. Acesse a plataforma **Veraciti**
2. Navegue até a aba **"Dispositivos"**
3. Localize os tokens exibidos na lista e clique em **"Autorizar"**

✅ O SmartDispatcher estará totalmente ativo e integrado à plataforma Veraciti.

---

## Funcionalidades

O SmartDispatcher realiza automaticamente:

- Captura dos XMLs de documentos fiscais
- Atualização de XMLs de eventos e cancelamentos
- Monitoramento do certificado digital
- Suporte para gestão do certificado digital em arquitetura local
- Custódia dos documentos na nuvem

---

## Suporte

Em caso de dúvidas durante a instalação ou uso do SmartDispatcher, entre em contato com a equipe de especialistas Elgin:

> 📱 **+55 11 99851-9559** — **opção 2**


## Vídeo Tutorial

Assista ao vídeo tutorial para acompanhar o passo a passo completo da instalação:

<a href="https://youtu.be/iyzJwYkczeA">
  <img src="https://img.youtube.com/vi/iyzJwYkczeA/maxresdefault.jpg" alt="Vídeo Tutorial de Instalação" width="600">
</a>

**[▶️ Assistir no YouTube](https://youtu.be/iyzJwYkczeA)**

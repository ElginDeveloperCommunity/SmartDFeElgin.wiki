# Procedimento de Instalação — Elgin SmartDispatcher

<img height="250" alt="WhatsApp Image 2026-04-28 at 14 43 57 (1)" src="https://github.com/user-attachments/assets/b58e831d-60f1-4111-8252-4856518318d7" />


---

## Pré-requisitos

Antes de iniciar, certifique-se de ter em mãos:

- **Licença** fornecida pela Elgin
- **Client ID** gerado no portal Veraciti
- **Certificado digital** do cliente e respectiva senha
- Permissão de **administrador** no sistema operacional Windows

---

## Passo 1 — Download e Instalação

1. Acesse o repositório oficial da Elgin no GitHub e baixe o instalador **SmartDispatcher**

🔗 [Baixar Instalador](https://github.com/ElginDeveloperCommunity/SmartDFeElgin/tree/master/PortalVeraciti)

2. Após o download, clique com o **botão direito** sobre o arquivo e selecione **"Executar como administrador"**
3. Na tela do instalador, aceite os termos de uso
4. Clique em **"Avançar"** e em seguida em **"Instalar"**
5. Aguarde até que a instalação seja concluída

---

## Passo 2 — Configuração Inicial

Ao término da instalação, a tela de configuração do aplicativo será exibida automaticamente. Preencha os campos conforme abaixo:

| Campo | Descrição |
|---|---|
| **Diretório NF-e / NFC-e** | Caminho onde seu software armazena os XMLs dos documentos fiscais |
| **Licença** | Código de licença fornecido pela Elgin |
| **Client ID** | Código gerado pela Elgin ao cadastrar sua empresa no portal Veraciti |
| **Certificado** | Veja as opções abaixo. Função para PDV com arquitetura de certificado digital local |

**Opções de certificado digital:**

- **Opção A:** Quando a arquitetura do PDV utilizar certificado digital local. Selecione o local onde o certificado digital está armazenado e informe a senha correspondente
- **Opção B:** Quando for utilizar o diretório padrão. Selecione `C:\SmartDispatcher\certificados` com a senha `12345678`

Após preencher todos os campos, clique em **"Salvar"** e depois em **"Concluir"**

---

## Passo 3 — Ativação do Serviço

1. Abra o **Gerenciador de Serviços do Windows**
   - Atalho: `Win + R` → digite `services.msc` → pressione Enter
2. Localize o serviço chamado **"SmartDispatcher"**
3. Clique em **"Iniciar"** para ativá-lo

---

## Passo 4 — Validação da Licença

1. Acesse a pasta `C:\SmartDispatcher`
2. Abra o arquivo **`logs.txt`**
3. Verifique se as seguintes confirmações estão presentes no log:
   - ✅ Licença ativada com sucesso
   - ✅ Sistema operacional e em execução
   - ✅ Token enviado corretamente para a plataforma Veraciti

---

## Passo 5 — Autorização na Plataforma Veraciti

1. Acesse a plataforma **Veraciti**
2. Navegue até a aba **"Dispositivos"**
3. Localize os tokens exibidos na lista e clique em **"Autorizar"**

✅ O SmartDispatcher estará totalmente ativo e integrado à plataforma Veraciti.

---

## Vídeo Tutorial

Assista ao vídeo tutorial para acompanhar o passo a passo completo da instalação:

<a href="https://youtu.be/iyzJwYkczeA">
  <img src="https://img.youtube.com/vi/iyzJwYkczeA/maxresdefault.jpg" alt="Vídeo Tutorial de Instalação" width="600">
</a>

**[▶️ Assistir no YouTube](https://youtu.be/iyzJwYkczeA)**

---

## Suporte

Em caso de dúvidas durante a instalação, entre em contato com a equipe de especialistas Elgin:

> 📱 **+55 11 99851-9559** — **opção 2**


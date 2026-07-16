# Procedimento de Instalação — Elgin SmartDispatcher

<img height="250" alt="WhatsApp Image 2026-04-28 at 14 43 57 (1)" src="https://github.com/user-attachments/assets/b58e831d-60f1-4111-8252-4856518318d7" />


---

> Software responsável por capturar os XMLs de documentos fiscais emitidos por sistemas de terceiros.

## Sobre o SmartDispatcher

O **SmartDispatcher** é um serviço para Windows que monitora um ou mais diretórios configurados, capturando automaticamente os XMLs dos documentos fiscais e seus respectivos eventos.

### Características

- Compatível exclusivamente com sistemas operacionais Windows.
- Pode ser instalado no computador (PDV) ou em um servidor local dedicado.
- Captura documentos fiscais **NF-e** e **NFC-e**.
- Armazena os documentos em nuvem por até **11 anos**.
- Instalação autônoma, sem necessidade de integração por código.

### Documentos capturados

Todos os XMLs devem permanecer no mesmo diretório monitorado, incluindo documentos autorizados e seus respectivos eventos.

O SmartDispatcher captura:

- NF-e autorizadas;
- NFC-e autorizadas;
- NFC-e e NFe sem autorização (Caso não obtenha protocolo por erro de resposta da Sefaz)
- Documentos emitidos em contingência;
- Eventos de cancelamento;
- Eventos de inutilização.

OBS: Os documentos que não possuírem protocolo de autorização serão consultados no Veraciti, que realizará a obtenção e a inserção do protocolo de autorização, desde que o certificado digital da empresa tenha sido previamente carregado (upload) no portal.

Recomenda-se que a pasta monitorada contenha apenas documentos fiscais já emitidos, ou seja, que já tenham sido transmitidos à SEFAZ para autorização.
---

# Pré-requisitos

Antes de iniciar a instalação, tenha em mãos:

- Licença fornecida pela Elgin;
- Client ID fornecido pela Elgin;
- CNPJ do cliente;
- Caminho da pasta onde os XMLs são armazenados.

---

# Passo 1 — Download e Instalação

1. Acesse o repositório oficial da Elgin no GitHub e faça o download do instalador do **SmartDispatcher**.

   🔗 https://github.com/ElginDeveloperCommunity/SmartDFeElgin

2. Clique com o botão direito sobre o instalador e selecione **Executar como administrador**.

3. Aceite os termos de uso.

4. Clique em **Avançar**.

5. Na tela **Componentes**, selecione **Dispatcher (HUB)** e clique em **Avançar**.

Após concluir esta etapa, prossiga para o **Passo 2**.

---

# Passo 2 — Configuração Inicial

Preencha os campos conforme a tabela abaixo.

| Campo | Descrição |
|--------|-----------|
| **Client ID** | Código gerado pela Elgin ao cadastrar a empresa na plataforma Veraciti. |
| **Licença** | Código de licença fornecido pela Elgin. |
| **CNPJ do Cliente** | CNPJ da empresa que utilizará o SmartDispatcher. |
| **Diretório Monitorado** | Pasta onde o sistema emissor grava os XMLs dos documentos fiscais. |

1. Informe o **Client ID**, a **Licença** e o **CNPJ do Cliente**.

2. Clique em **Avançar**.

3. Informe o **Diretório Monitorado**.

> **Importante**
>
> O SmartDispatcher monitora a pasta selecionada e todas as suas subpastas.
>
> Caso o sistema emissor organize os XMLs em várias pastas, selecione apenas a pasta principal que contém todas elas.

4. Clique em **Avançar**.

5. Clique em **Instalar**.

6. Ao término da instalação, clique em **Concluir**.

Em seguida, prossiga para o **Passo 3**.

---

# Passo 3 — Autorização na Plataforma Veraciti

1. Acesse a plataforma **Veraciti**.

2. Abra a aba **Dispositivos**.

3. Localize o dispositivo recém-instalado.

4. Clique em **Autorizar**.

5. Selecione a opção **Apenas autorizar**.

✅ Após a autorização, o SmartDispatcher iniciará automaticamente o monitoramento da pasta configurada e enviará os XMLs para a plataforma Veraciti, onde ficarão armazenados para consulta.

---

## Suporte

Em caso de dúvidas durante a instalação, entre em contato com a equipe de especialistas Elgin:

> 📱 **+55 11 99851-9559** — **opção 2**


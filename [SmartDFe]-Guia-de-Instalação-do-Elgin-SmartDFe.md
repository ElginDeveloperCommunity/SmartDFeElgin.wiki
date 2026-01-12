# Instalação do Elgin SmartDFe

Para instalar o **Elgin SmartDFe**, você pode escolher entre duas opções de tutorial:

- **Assistir ao vídeo de instalação e ativação**, que demonstra todo o processo de forma prática.  
- **Acompanhar o tutorial escrito**, com o passo a passo detalhado.

> ⚠️ **Importante:**  
> Antes de iniciar, tenha em mãos:
> - Certificado digital do cliente emissor  
> - Inscrição Estadual (IE)  
> - Regime Tributário  
> - Cliente devidamente credenciado para emissão de **NFC-e** na **SEFAZ** do seu estado  

---

## 🎥 Vídeo Tutorial

Assista ao vídeo tutorial para acompanhar o passo a passo completo da instalação.

<a href="https://youtu.be/eMpv0Ky9rK4">

<img width="1920" height="1080" alt="videoframe_2004" src="https://github.com/user-attachments/assets/5f087eb8-91a5-4ca6-b8a5-ce84d0ac8295" />

</a>

**[▶️ Assistir no YouTube](https://www.youtube.com/watch?v=eMpv0Ky9rK4)**


---

## 1. Instalação Local (PDV)

1. Após baixar o instalador do **SmartDFe** no Git da Elgin, localize o arquivo no computador.  
2. Clique com o botão direito do mouse sobre o instalador e selecione **“Executar como administrador”**.  
3. A tela de instalação será exibida:
   - Leia atentamente os termos de uso.  
   - Aceite os termos e clique em **Avançar**.  
4. Ao concluir a primeira etapa da instalação, será aberta automaticamente uma tela de configuração.  
5. Nessa tela:
   - Insira o **Client ID** fornecido pela Elgin para sua empresa.  
   - Clique em **Salvar**.  
6. Feche a janela de configuração.  
7. Aguarde a finalização do processo de instalação e clique em **Concluir**.

---

## 2. Configuração no Veraciti

### 2.1 Autorização do Dispositivo

1. Acesse o **Veraciti**.  
2. Vá até a aba **Dispositivos**.  
3. Clique em **Autorizar** no dispositivo desejado.  
4. Atualize a página.  
5. Após a atualização, clique em **Vincular**.

---

### 2.2 Configuração da Empresa

1. Acesse a aba **Empresa**.  
2. Selecione o certificado digital do cliente.  
3. Informe a senha do certificado.  
4. Preencha:
   - Inscrição Estadual (IE)  
   - Regime Tributário  
5. Clique em **Próximo**.

---

### 2.3 Configuração de Série

1. Na aba **Série**, selecione a série que será utilizada para emissão.  
2. Caso a série já esteja em uso, informe:
   - Último número da **NFC-e**  
   - Último número da **NF-e**  
3. Caso seja uma série nova, deixe os campos em branco.  
4. Clique em **Próximo**.

---

### 2.4 Ambiente de Emissão

1. Na aba **Ambiente**, selecione:
   - **Homologação** ou  
   - **Produção**  
2. Clique em **Vincular Dispositivo**.

---

## 3. Validação da Configuração

1. Após o vínculo, o Veraciti enviará automaticamente um comando de configuração de ambiente para o emissor instalado.  
2. Clique no endereço do dispositivo.  
3. Role a tela até a seção **Histórico de Comandos** e verifique se o comando foi enviado.
   - O emissor busca novos comandos a cada **5 minutos**.  
4. Para forçar a busca do comando:
   - Acesse o **PDV**  
   - Reinicie o serviço **SmartAgent**

---

## 4. Confirmação Final

1. No Veraciti, acompanhe o status do comando, que deverá passar por:
   - **Confirmado**  
   - **Executando**  
   - **Sucesso**  
2. Quando o status estiver como **Sucesso**:
   - Retorne ao **PDV**  
   - Reinicie novamente o serviço **SmartAgent**  
3. Para validar que o ambiente está ativo:
   - Abra o arquivo `logs.txt` no caminho:  
     ```
     C:\SmartNFCe
     ```
   - Procure pela linha **Licence Status**  
   - O status deve estar como:
     ```
     Operating Licence
     ```

---

✅ **Pronto!** O ambiente está corretamente configurado e liberado para emissão de documentos fiscais.

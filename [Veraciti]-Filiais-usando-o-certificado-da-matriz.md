Este documento explica como funciona o compartilhamento automático do certificado digital da matriz entre as filiais de um mesmo CNPJ raiz na plataforma. A seguir, são detalhadas as regras de identificação, o comportamento no envio, na renovação e no cadastro de novas empresas, além das opções de configuração por filial e para toda a conta.

---

## Como o sistema identifica a matriz

| Conceito | Regra |
|---|---|
| **Raiz do CNPJ** | 8 primeiros caracteres — define a família de empresas (é o que a SEFAZ compara no certificado) |
| **Matriz** | Empresa com **ordem 0001** (caracteres 9 a 12 do CNPJ) |
| **Filial** | Demais empresas da mesma raiz |

Como um certificado da matriz vale para toda a raiz, o envio precisa acontecer **uma única vez** — na matriz ou em qualquer filial.

---

## Situações

### 1. Envio do certificado da matriz

- Enviado em **qualquer empresa da raiz**, o certificado também é instalado:
  - na matriz, se cadastrada na mesma conta;
  - em cada filial da mesma conta com a opção **"Usar o certificado da matriz"** ligada (por padrão, vem ligada).
- A cópia é uma **instalação separada** em cada empresa; os dispositivos de cada empresa são reconfigurados automaticamente.
- **Não** é instalado em empresa que já tem o mesmo certificado, nem em empresa com certificado que vence **depois** do enviado.
- Após o envio, a janela mostra a lista **"O certificado também será usado por:"** (links para cada empresa). No cartão da matriz: **"Filiais que usam este certificado:"**.

**Na prática:**
- Cliente com matriz, filiais e um e-CNPJ só (emitido para a matriz) → usa o mesmo certificado em todas as empresas, enviado uma vez.
- Na renovação, o certificado novo da matriz substitui o das filiais que o usam — sem enviar em cada filial.

> **Onde:** Empresas › Lista › a empresa › Visão geral › cartão "Certificado Registrado" › menu ⋮ › Substituir (ou "Enviar Certificado" se não houver certificado).

### 2. Cadastro de uma filial

Uma filial cadastrada **sem certificado** recebe no cadastro uma cópia do certificado atual da matriz quando:

- a matriz está na **mesma conta**, com certificado dentro da validade;
- o **padrão da conta** para "Usar o certificado da matriz" não foi desligado.

Vale para cadastro por CNPJ, manual, API de parceiros e dialeto ACBrAPI. No caminho do certificado, a raiz do CNPJ fica fixa e a ordem/dígitos da filial são digitados depois.

**Na prática:**
- Filial nova de matriz já cadastrada com certificado **não precisa de envio** — o cartão mostra *"Certificado da matriz (nome). Renovado com o da matriz."*
- Se **não** recebeu a cópia, verificar:
  1. matriz não está na mesma conta;
  2. matriz sem certificado ou com certificado vencido;
  3. padrão da conta desligado.
- Nesses casos, enviar o certificado na filial após o cadastro, como em qualquer empresa.

> **Onde:** Empresas › Lista › Cadastrar empresa.

### 3. Filial com certificado próprio

- Enviar na filial um certificado emitido para o **CNPJ da filial** desliga a opção "Usar o certificado da matriz" → os próximos certificados da matriz **não substituem** o da filial.
- Na atualização de 17/12/2026: filiais que já tinham certificado próprio ficaram com a opção **desligada**; as que já usavam o da matriz ficaram **ligadas**.
- O cartão da filial diz: *"Certificado próprio. Não acompanha o da matriz."*
- Para voltar ao certificado da matriz: ligar a opção em Configurações (ou enviar o certificado da matriz na própria filial).

> **Onde:** Empresas › Lista › a filial › Visão geral › cartão "Certificado Registrado" › menu ⋮ › Substituir.

---

## Configuração

### 4. Opção "Usar o certificado da matriz" (por filial)

Fica em **Configurações › Emissão › Certificado digital** de cada filial. **A matriz não tem a opção.**

| Ação | Efeito |
|---|---|
| **Ligar** | Instala na hora o certificado atual da matriz (substituindo o da filial) e recebe todos os próximos; dispositivos são reconfigurados |
| **Desligar** | **Não remove** o certificado atual — a filial só deixa de receber os próximos da matriz |
| **Restaurar padrão (↺)** | Segue o padrão da conta |

- Pré-requisito da instalação: matriz na mesma conta, com certificado válido.
- Valor próprio da filial aparece como *"Definido nesta empresa"*.

**No cartão da filial:**
- *"Renovado com o da matriz."* → opção ligada.
- Só *"Certificado da matriz (nome)."* → opção desligada; **não** receberá o próximo certificado.

### 5. Padrão da conta

Em **Empresas › Padrões › Certificado digital** (apenas para administradores):

- O padrão vale para filiais **sem valor próprio**.
- **Ligar** o padrão **não** instala nada na hora — as filiais existentes recebem no **próximo envio** de certificado da matriz.
- **Desligar** o padrão: filiais sem valor próprio param de receber os próximos certificados; filial nova **não** recebe a cópia no cadastro.
- Filial com valor próprio **não muda** com o padrão.

---

## Por que a filial NÃO recebeu o certificado? (checklist rápido)

1. Opção "Usar o certificado da matriz" desligada na filial → *"Certificado próprio. Não acompanha o da matriz."*
2. A filial tem um certificado que vence **depois** do enviado.
3. A filial está cadastrada em **outra conta**.
4. O certificado enviado **não é o da matriz** (certificado de filial fica só na filial).
5. Matriz não está na mesma conta, sem certificado ou com certificado vencido.
6. Padrão da conta desligado (no cadastro de filial nova).

> Observação de permissão: usuário com acesso restrito vê na lista "O certificado também será usado por:" apenas as empresas que pode abrir — mas a cópia é instalada em **todas** as filiais da conta com a opção ligada.

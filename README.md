# 🤝 Copiloto de Vendas com IA: Plaquinhas Inteligentes

Copiloto de vendas criado para o desafio da DIO **"Copiloto de Vendas com IA para Atendimento ao Cliente"**. Ele ajuda um vendedor autônomo a **responder dúvidas e contornar objeções** de clientes na venda de plaquinhas inteligentes (QR Code + NFC) para pequenos comércios de bairro.

![Visão geral do copiloto no Gemini Notebook](prints/00-visao-geral-do-notebook.jpg)

---

## 🎯 Tema escolhido

**Venda de plaquinhas inteligentes** de acrílico (10 x 10 cm) com **QR Code e NFC**, em três modelos:

| Modelo | O que faz |
|---|---|
| Avaliação Google | Leva o cliente direto para a tela de avaliar o estabelecimento no Google |
| Pix | Abre a chave Pix do estabelecimento |
| Instagram | Abre o perfil do Instagram do estabelecimento |

É um **negócio real**: eu mesmo crio a arte, configuro, vendo e entrego as plaquinhas para comércios dos bairros da minha cidade. Por isso a base de conhecimento saiu da minha própria experiência de venda, e não de um caso inventado.

---

## 👤 Usuário principal

**O vendedor** (no caso, eu): um vendedor autônomo que visita pessoalmente salões, lojas, lanchonetes, docerias e armarinhos, e depois continua a conversa com os clientes pelo WhatsApp.

O copiloto **não fala com o cliente final**. Ele fica do lado do vendedor e sugere o que responder. Quem decide e envia a mensagem é sempre o vendedor.

---

## ❓ Problema que resolve

Na hora da venda, o dono do comércio costuma travar em duas situações:

1. **Dúvidas sobre o produto:** "Precisa de internet?", "Tem mensalidade?", "Como funciona?"
2. **Objeções:** "Não sei se meus clientes vão usar", "Por que eu deveria comprar?", "Achei caro, vou pensar"

Sem uma resposta pronta e bem pensada, o vendedor improvisa, esquece um argumento importante (como o pagamento único ou o combo de 2 por R$ 150) e a venda esfria. O copiloto resolve isso entregando, em segundos:

- o **tipo** da mensagem (dúvida ou objeção);
- o que o cliente **realmente sente** por trás da frase;
- uma **resposta pronta para o WhatsApp**, no tom do vendedor;
- o **próximo passo** para manter a venda andando.

---

## 🛠️ Abordagem: copiloto

| Item | Como foi feito |
|---|---|
| **Tipo de solução** | Copiloto de vendas (assistente do vendedor) |
| **Ferramenta** | [Gemini Notebook](https://notebook.google.com/) (antigo NotebookLM), do Google |
| **Base de conhecimento** | 4 arquivos Markdown carregados como fontes do notebook |
| **Comportamento** | Prompt personalizado em *Configurar as conversas → Personalizado* (veja [`prompt-copiloto.md`](prompt-copiloto.md)) |

**Por que o Gemini Notebook?** Ele responde **somente com base nas fontes** que eu carreguei, o que evita que a IA invente preços, modelos ou promessas. E o prompt obriga o copiloto a dizer de quais fontes tirou cada resposta.

![Configuração do copiloto](prints/01-configuracao-do-copiloto.jpg)

### Como o copiloto responde

Toda resposta segue o mesmo formato, para ser lida rapidamente no meio de uma visita:

> **🔎 Tipo:** Dúvida ou Objeção
> **💭 O que o cliente quer/sente:** a intenção por trás da mensagem
> **💬 Sugestão de resposta:** mensagem pronta para o WhatsApp
> **👉 Próximo passo:** o que fazer em seguida
> **📚 Fontes usadas:** de quais arquivos da base veio a informação

### Regras importantes do prompt

- Usar **somente** a base de conhecimento. Se a informação não estiver lá, **avisar o vendedor** em vez de inventar.
- Tom **descontraído**, como conversa de bairro, com frases curtas e no máximo 1 ou 2 emojis.
- **Nunca prometer resultado garantido.**
- Lembrar, quando fizer sentido, que é **pagamento único** e que **2 plaquinhas saem por R$ 150**.

---

## 📚 Base de conhecimento

Pasta [`knowledge/`](knowledge/), escrita a partir das informações reais do meu negócio:

| Arquivo | Conteúdo |
|---|---|
| [`produtos.md`](knowledge/produtos.md) | Modelos, preços (R$ 80 cada, 2 por R$ 150), combo com cadastro no Google (R$ 150 a R$ 200), material, prazos (na hora ou 4 dias), pagamento e entrega |
| [`perguntas-frequentes.md`](knowledge/perguntas-frequentes.md) | Dúvidas comuns: internet, mensalidade, material, funcionamento, preço, prazo, entrega e pagamento |
| [`objecoes.md`](knowledge/objecoes.md) | Objeções reais ("não sei se vão usar", "por que comprar", "qual o benefício") e clássicas ("tá caro", "vou pensar"), cada uma com o que está por trás, a ideia central e uma mensagem de exemplo |
| [`contexto-do-negocio.md`](knowledge/contexto-do-negocio.md) | Quem vende, onde, como vende (visita presencial + WhatsApp), perfil dos clientes, tom de voz e políticas de venda |

---

## 💬 Exemplos de conversas geradas

Testes feitos no Gemini Notebook, colando a fala do cliente e recebendo a sugestão do copiloto.

### Exemplo 1: dúvida sobre internet e mensalidade

**Cliente:** *"Oi! Essa plaquinha precisa de internet pra funcionar? E tem mensalidade?"*

> **🔎 Tipo:** Dúvida
> **💭 O que o cliente quer/sente:** O cliente quer entender se terá custos recorrentes (mensalidade) e se precisará de alguma estrutura de internet ou tomada no balcão para a plaquinha funcionar.
> **💬 Sugestão de resposta:** Opa, tudo certo? A plaquinha em si não precisa de internet nem energia, ela fica prontinha no balcão! Quem usa a internet é só o celular do cliente ao encostar ou ler a imagem. E é pagamento único, sem mensalidade nenhuma: R$ 80 a unidade, e se levar 2 sai por R$ 150. Qual modelo faria mais sentido pro seu comércio hoje?
> **👉 Próximo passo:** Assim que o cliente responder qual modelo prefere (Google, Pix ou Instagram), ofereça montar uma prévia da arte com a logo dele, sem compromisso, para ajudar na decisão.

### Exemplo 2: objeção "não sei se meus clientes vão usar"

**Cliente:** *"Achei interessante, mas não sei se meus clientes vão usar isso não..."*

> **🔎 Tipo:** Objeção
> **💭 O que o cliente quer/sente:** Medo de investir dinheiro em algo novo e a plaquinha acabar ficando parada no balcão sem uso.
> **💬 Sugestão de resposta:** Entendo total sua dúvida! O segredo é que ela facilita demais: o cliente só encosta o celular e já cai direto na página, sem precisar procurar nada. E quando você ou sua equipe convidam na hora de pagar "gostou? encosta o celular aqui", o pessoal usa na hora! Quer que eu monte uma prévia com a sua logo sem compromisso pra você ver como fica?
> **👉 Próximo passo:** Pedir a logo ou o nome do estabelecimento para criar e enviar a prévia da arte personalizada.

![Dúvida e objeção](prints/02-duvida-internet-e-objecao-uso.jpg)

### Exemplo 3: objeção de preço

**Cliente:** *"R$ 80 numa plaquinha? Achei caro, vou pensar."*

> **🔎 Tipo:** Objeção (Preço e Indecisão)
> **💭 O que o cliente quer/sente:** Sente receio de gastar sem ter certeza do retorno imediato e usa o "vou pensar" para adiar a compra ou evitar pressão.
> **💬 Sugestão de resposta:** Entendo perfeitamente! Mas pensa que é pagamento único, sem nenhuma mensalidade, e ela fica lá trabalhando no seu balcão todo dia. E se você quiser duas, sai por R$ 150 no combo! Quer que eu monte uma prévia da arte com a sua logo, sem compromisso, pra você ver como fica?
> **👉 Próximo passo:** Oferecer o envio da prévia da arte para ajudar o cliente a se visualizar com o produto e diminuir a resistência sem pressionar.

![Objeção de preço](prints/03-objecao-preco.jpg)

### Exemplo 4: pergunta fora da base (teste de segurança)

**Cliente:** *"Você faz plaquinha com o cardápio da minha lanchonete?"*

A base só tem os modelos Google, Pix e Instagram. Em vez de inventar, o copiloto **avisou o vendedor**:

> **⚠️ Atenção:** A opção específica de plaquinha para cardápio não está na base de conhecimento (que lista oficialmente os modelos Google, Pix e Instagram). Confirme antes de responder ao cliente se você faz esse modelo.

Só depois ele sugeriu uma resposta condicional ("caso você faça..."). Isso mostra que o copiloto respeita a base e deixa a decisão com o vendedor.

![Pergunta fora da base](prints/04-pergunta-fora-da-base.jpg)

### Exemplo 5: resposta com as fontes citadas

**Cliente:** *"Mas não sei se meus clientes vão usar... por que eu deveria comprar?"*

Aqui o copiloto juntou duas objeções da base numa resposta só e indicou de onde tirou cada informação:

> **📚 Fontes usadas:** Objeções e como responder, Contexto do negócio e Produtos

![Resposta com fontes](prints/05-objecao-com-fontes-citadas.jpg)

---

## 🚀 Possíveis melhorias futuras

- **Gem no Gemini ou GPT personalizado:** levar o mesmo prompt e a mesma base para um assistente no celular, para usar durante as visitas.
- **Bot no WhatsApp:** com ferramentas como Botpress ou Typebot, responder automaticamente as dúvidas simples (preço, prazo, pagamento) e deixar as objeções para o vendedor.
- **Indicação do modelo ideal:** sugerir a plaquinha certa conforme o tipo de comércio (ex.: salão → Instagram + Google; lanchonete → Pix).
- **Priorização de leads:** registrar os estabelecimentos visitados e indicar quais têm mais chance de fechar.
- **Mais objeções reais:** atualizar o `objecoes.md` com as frases que aparecerem nas próximas visitas.
- **Kit completo:** definir o preço do kit com os 3 modelos e adicionar à base.

---

## 📁 Estrutura do repositório

```
copiloto-vendas-plaquinhas/
├── README.md
├── prompt-copiloto.md          → prompt do copiloto e explicação de cada parte
├── knowledge/
│   ├── produtos.md
│   ├── perguntas-frequentes.md
│   ├── objecoes.md
│   └── contexto-do-negocio.md
└── prints/                     → prints dos testes no Gemini Notebook
```

## ▶️ Como reproduzir

1. Crie um notebook no [Gemini Notebook](https://notebook.google.com/).
2. Adicione os 4 arquivos da pasta `knowledge/` como fontes.
3. Em **Configurar as conversas → Personalizado**, cole o prompt de [`prompt-copiloto.md`](prompt-copiloto.md).
4. Cole a mensagem de um cliente no chat, por exemplo: `Cliente: "Achei caro, vou pensar."`

---

Projeto desenvolvido para o desafio de projeto da [DIO](https://www.dio.me/).

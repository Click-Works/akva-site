# Proposta — reserva direta simplificada no site do AKVA

Estudo pedido por Eduardo em 20/12/2026. **Nada foi alterado no site** — é proposta para decisão.
Base: formulário atual em `index.html` (modal “Reservar o AKVA Grøn”), regras em
`~/memory/topics/akva-site-guia.md` e `~/MEMORY.md`.

Regras que qualquer desenho precisa respeitar:

- Um único botão **Reservar**; foco em reserva direta; sem botão Airbnb/Instagram, sem link para o Guia.
- Direta **7% abaixo** do total exibido ao hóspede no Airbnb; **taxa de limpeza nunca citada**.
- Check-in a partir das **15h**, checkout até as **12h**; dias sempre com mês.
- Café da manhã **R$ 210/manhã por casal**, por manhãs; pet **1 ou 2, R$ 150/pet**;
  surpresa, piquenique, fogueira/lenha e massagem relaxante são opcionais à parte,
  ainda **sem preço com fonte** para o formulário.
- **Pix à vista** por ora; nome, WhatsApp e e-mail obrigatórios.
- Disponibilidade via `availability.json` (espelho do Airbnb a cada 10 min);
  reserva só confirma **após bloquear e verificar** as datas no Airbnb.
- Backend ainda não conectado: hoje o pedido fica local, sem cobrança nem confirmação.
- Nenhum nome pessoal nos textos do site.

---

## 1. Diagnóstico do formulário atual

O modal abre com **tudo de uma vez, numa página longa de rolagem**, nesta ordem:

1. Calendário mensal (check-in/checkout, noites ocupadas riscadas);
2. “Vocês vêm com pet?” (sim/não) + quantidade (1 ou 2);
3. Nome completo, WhatsApp, e-mail;
4. Experiências opcionais: 5 checkboxes (café abre seletor de manhãs; os outros 4
   dizem “valor confirmado no atendimento”);
5. Forma de pagamento: Pix à vista + cartão desabilitado “em breve”;
6. “Algo que devemos saber?” (textarea);
7. Resumo em texto corrido + botão “Enviar pedido de reserva”.

Contagem: **14 inputs + 1 select + 1 textarea, 2 fieldsets, 15 labels** — antes de
qualquer preço. Onde trava:

- **Preço não aparece.** Sem endpoint de cotação, o resumo só diz que “o atendimento
  confirma o total do Airbnb e aplica −7%”. A pessoa preenche tudo sem saber se cabe
  no bolso — é o maior atrito e o que Eduardo apontou.
- **Tudo pede decisão ao mesmo tempo.** Pet, 5 extras, pagamento e observações competem
  com o essencial (datas + contato). Extra sem preço vira pergunta, não escolha.
- **Pagamento aparece cedo demais e vazio:** radio Pix + cartão desabilitado ocupam
  espaço para uma decisão que só existe depois da confirmação. Vira ruído.
- **Resumo no fim, em parágrafo.** Quem está no meio do formulário não vê o que já
  escolheu nem o total parcial (café/pet). No celular, resumo e botão ficam longe.
- **Sem política.** Nada sobre sinal, cancelamento, confirmação após bloqueio ou
  aceite — a pessoa envia sem saber as regras, e a negociação recomeça no WhatsApp.
- **Fim sem saída clara:** sem backend, o “pedido registrado” fica no aparelho da
  pessoa. Mesmo com backend, falta o passo seguinte explícito (WhatsApp com resumo).

O que já está bom e deve ficar: calendário só com datas livres e checkout sem risco,
café por manhãs, pet 1 ou 2, resumo com horários, e a honestidade de “enviar ainda
não confirma a reserva”.

---

## 2. Padrões que funcionam em reserva direta boutique

Síntese do padrão de motores de reserva direta enxutos (hospedagem pequena/premium):

1. **Preço cedo e sempre visível** — total (ou estimativa honesta) já na escolha das
   datas, com resumo fixo acompanhando a rolagem. Preço escondido = abandono.
2. **Um passo por tela, poucos passos** — datas → extras (opcional, pulável) →
   dados + aceite → confirmação. Cada tela com uma decisão principal.
3. **Extras como acréscimo, não como formulário** — chips/cards com preço e um toque;
   detalhe (manhãs do café) só abre para quem escolheu.
4. **Dados mínimos por último** — nome + WhatsApp (+ e-mail) só depois que a pessoa
   já viu datas, preço e política; é o momento de maior comprometimento.
5. **Política curta, aceita com um toque** — 4–6 linhas visíveis + texto completo
   expansível; checkbox de aceite antes do botão final.
6. **Fechamento humano quando não há pagamento online** — botão final abre o WhatsApp
   com o pedido estruturado (datas, total, extras, aceite), em vez de fingir checkout.
   É o mesmo padrão que já funciona no Guia (Experiências → WhatsApp).

---

## 3. Três desenhos de fluxo

### Desenho A — Uma tela, preço primeiro (recomendado)

Modal/página única, mas reordenada e enxuta, com **barra de resumo fixa** no rodapé:

1. **Datas + preço na mesma vista.** Calendário compacto; ao fechar o período, a barra
   fixa mostra: “12 a 14 de março · 2 noites · **R$ X** (direta, −7% vs. Airbnb)”.
   Pet vira um chip ao lado das datas (“Com pet +R$ 150”), não uma seção.
2. **Extras recolhidos.** Uma linha: “Adicionar experiências (opcional) ›”. Abrindo,
   chips com preço onde houver fonte (café R$ 210/manhã, com manhãs ao selecionar);
   sem fonte, “a confirmar” — ou fora do formulário, só no atendimento (ver §4).
3. **Seus dados.** Nome, WhatsApp, e-mail — 3 campos, nada mais. Observações viram
   link discreto “Algum pedido especial? (opcional)”.
4. **Política + aceite.** Caixa curta (minuta no §5) com checkbox
   “Li e aceito a política de reserva direta” e “ver completa” expansível.
5. **Botão final na barra fixa:** “Solicitar reserva · R$ X” → WhatsApp estruturado
   (e/ou POST ao backend quando existir). Sem radio de pagamento: a política já diz
   que é Pix e como funciona o sinal.

Vantagem: menor mudança sobre o que existe (mesmo modal, mesmo calendário), preço e
resumo sempre visíveis, metade dos campos some da vista inicial.
Risco: continua sendo uma tela longa no celular — mitigado pela barra fixa e pelos
blocos recolhidos.

### Desenho B — Três passos guiados

Tela 1 **Datas e preço** (calendário + total + pet) → Tela 2 **Experiências**
(opcional, “Pular” visível) → Tela 3 **Dados, política e aceite** → confirmação.
Progresso discreto (1 de 3), resumo fixo em todas.

Vantagem: sensação de leveza, uma decisão por vez, padrão mais “produto”.
Risco: mais código e mais toques; quem já sabe o que quer sente fricção; voltar e
corrigir datas exige navegação entre passos bem feita.

### Desenho C — Pedido mínimo + conversa (WhatsApp-first)

Formulário reduzido ao osso: datas, pet, nome e WhatsApp (e-mail opcional), aceite da
política em uma linha, botão “Pedir pelo WhatsApp”. Preço estimado na tela; extras,
pagamento e detalhes fecham na conversa, onde o atendimento já sabe vender.

Vantagem: conversão máxima de pedidos, zero atrito, reaproveita o atendimento atual.
Risco: mais conversa manual por reserva, menos dados estruturados (CRM/origem),
e-mail deixa de ser garantido para nota/confirmação.

**Recomendação: Desenho A agora, com a barra de resumo e o aceite; B só se o volume
justificar; C como plano B se o backend demorar** — na prática, A já termina em
WhatsApp estruturado enquanto não há backend/pagamento, então A e C convergem no
fechamento, e A mantém os dados que o CRM precisa.

---

## 4. Como mostrar preço sem fonte de diária por data

Hoje não há fonte de preço por data no site: o código espera um endpoint de cotação
que devolva o total do Airbnb, e sem ele nenhum preço aparece. Opções:

| Opção | Como funciona | Trade-offs |
|---|---|---|
| **1. “A partir de”** | Diária-base única exibida (“a partir de R$ X/noite na direta”), total estimado = noites × base, com “valor final confirmado no atendimento”. | Simples, preço aparece já. Mas subestima fins de semana/feriados e pode gerar frustração na confirmação. |
| **2. Tabela sazonal própria** | Eduardo mantém uma tabela simples (ex.: dia de semana / fim de semana / feriado e alta temporada) num arquivo do site; o formulário calcula o total direto e mostra Airbnb riscado (+7%) × direta. | Preço real e fechável na tela, sem depender do Airbnb. Exige manter a tabela alinhada ao anúncio — se divergir, a promessa “−7%” quebra. |
| **3. Preço confirmado no retorno** | Formulário sem total, só “−7% vs. Airbnb, confirmado em minutos no WhatsApp”. | Zero risco de preço errado. Mantém o atrito atual: pessoa se cadastra sem saber o valor. |
| **4. Cotação automática (backend)** | Endpoint consulta o total do Airbnb das datas e devolve direta −7% (o código já está pronto para isso). | Preço exato e promessa cumprida. Depende do backend e de fonte confiável do total exibido ao hóspede. |

**Recomendação: 2 agora + 4 depois.** Tabela sazonal curta, mantida por Eduardo
(3–4 faixas), com o total direto calculado na tela e a frase de proteção
“valor final confirmado antes do pagamento” enquanto o backend não existe.
Quando a cotação automática entrar, ela substitui a tabela sem mudar a interface.
A opção 1 só se ele preferir não manter tabela — e aí o “a partir de” precisa ser
a menor diária real, para não virar isca.

Extras sem preço com fonte (surpresa, piquenique, fogueira/lenha, massagem):
ou entram com preço aprovado por Eduardo (os valores do Guia — piquenique R$ 449,
surpresa a partir de R$ 299, fogueira R$ 70, massagem R$ 200/pessoa — precisam de
confirmação dele para o site, já que a regra atual é “sem preço na seção pública”),
ou saem do formulário e são oferecidos no atendimento/Guia. Chip sem preço no meio
do pedido é o pior dos dois mundos.

---

## 5. Minuta curta da política de reserva direta (para aprovar/ajustar)

> **Política de reserva direta**
> - A reserva direta custa **7% menos** que o total exibido no Airbnb para as mesmas datas.
> - Enviar o pedido **não confirma** a reserva: confirmamos após bloquear as datas e
>   receber o pagamento combinado, e avisamos você pelo WhatsApp e e-mail.
> - Pagamento por **Pix**: sinal de **50%** para confirmar e o restante até
>   **7 dias antes** do check-in. Sem sinal, as datas não ficam reservadas.
> - Cancelamento: **reembolso integral até 30 dias** antes do check-in; **50% até
>   7 dias** antes; depois disso, sem reembolso do sinal. Se você desistir, liberamos
>   as datas para nova reserva.
> - Check-in a partir das **15h** e checkout até as **12h**. Early/late só se
>   combinarmos antes, conforme disponibilidade.
> - Pet: até **2 pets, R$ 150 por pet** na estadia. Café da manhã, surpresa,
>   piquenique, fogueira e massagem são **opcionais e cobrados à parte**.
> - ☐ Li e aceito a política de reserva direta.

⚠️ Sinal de 50%, restante em 7 dias e cancelamento 30/7 dias são as **condições
propostas e ainda não aprovadas** — estão na minuta para Eduardo decidir, não como
regra vigente. Se ele preferir Pix integral à vista (regra atual do formulário),
trocar o terceiro item por “pagamento integral por Pix na confirmação” e ajustar o
cancelamento ao que ele aprovar. O texto completo (expansível) pode detalhar:
remarcação, não comparecimento, criança até 2 anos na cama do casal sem taxa,
regras do chalé e uso dos dados (nome/WhatsApp/e-mail só para a reserva e a nota).

---

## 6. O que muda no backend e no WhatsApp

- **Fechamento imediato (sem backend):** botão final monta mensagem estruturada de
  WhatsApp (mesmo padrão do Guia, emojis em escape unicode) com datas com mês,
  noites, total estimado e base do cálculo, pet, extras/manhãs, nome/e-mail e
  “aceitei a política de reserva direta”. O atendimento confirma disponibilidade,
  bloqueia no Airbnb, passa o Pix do sinal e só então confirma — fluxo atual,
  só que o pedido já chega completo e com aceite.
- **Com backend:** o mesmo pedido vai por POST ao endpoint já previsto
  (`AKVA_BOOKING_ENDPOINT`), entra no CRM com origem/UTM, dispara aviso ao
  atendimento e a fila de bloqueio; a cotação automática (§4, opção 4) substitui a
  tabela sazonal. Nada na interface muda para o hóspede.
- **Registro do aceite:** guardar data/hora e versão da política junto do pedido
  (no WhatsApp, a frase de aceite; no backend, campo próprio) — é a prova de que a
  pessoa leu as regras antes de pagar.
- **Medição:** manter os eventos atuais (click_reservar, form_start, select_dates,
  generate_lead com UTM) e acrescentar “viu preço” e “aceitou política” para saber
  onde o funil vaza.

---

---

## 7. Desenho D — conversa guiada (grafo determinístico, sem LLM)

Proposta de Eduardo em 20/12/2026: em vez de formulário, uma **conversa guiada**
tipo chatbot/CLI — perguntas uma de cada vez, opções selecionáveis (chips/cards),
numeração visível (“pergunta 1 de 5”, “2 de 5”) para não parecer questionário sem
fim. Sem LLM: é um **grafo determinístico** — cada nó é uma pergunta com respostas
previstas, cada resposta é uma transição. O que a pessoa “digita” é quase só tocar;
texto livre só nos dados (nome/WhatsApp/e-mail).

**Regra de comunicação do desconto (Eduardo, 20/12/2026):** no site e no mockup,
**não anunciar percentual** (“7% abaixo do Airbnb” não aparece em nenhum texto
visível); falar só “reserva direta”. Na apresentação do preço (fala de preço e
resumo), mostrar o **preço do Airbnb riscado ao lado do preço da reserva direta**,
como incentivador, sem citar o percentual. O percentual é **parâmetro interno
variável** (padrão 7% no código, `DESCONTO.padrao`, com exceções por data em
`DESCONTO.porData`) — Eduardo pode dar desconto maior ou menor numa data
específica sem mudar nenhum texto. Vale para o mockup já ajustado e para a
implementação no site.

**Estadia mínima e paridade de disponibilidade (Eduardo, 20/12/2026):** mínimo
de **2 noites**, igual ao Airbnb, seguido estritamente também na reserva direta.
Única exceção: **janela órfã de 1 noite** (noite livre com noite ocupada dos dois
lados) pode ser vendida por 1 noite, rotulada como “1 noite”. Vale em todos os
caminhos do mockup/site: janelas sugeridas e do mês só oferecem trechos válidos;
no calendário, checkout mínimo = check-in + 2 noites (na noite órfã, dia
seguinte), nunca cruzando noite ocupada, com explicação curta quando a pessoa
tenta. A disponibilidade da direta fica **sempre em paridade com o Airbnb**:
`availability.json` espelhado a cada 10 min, lido **sempre fresco, sem cache
longo** (`cache: "no-store"`) na abertura e **revalidado no envio/confirmação**
para não vender data já ocupada. No mockup isso está estruturado
(`refreshAvailability`, `validStay`, `isOrphanNight`; URL null = retrato).

**Site único, bot sugere o chalé (Eduardo, 20/12/2026):** um só site do AKVA —
nada de site/fluxo separado para Grøn e Blu. O próprio bot apresenta os dois
chalés na abertura da conversa e a pessoa escolhe. Hoje o **AKVA Blu ainda não
existe para reserva**: sem datas, sem preço, sem informações de reserva;
abertura estimada fev/mar de 2027, **sem data certa e nunca prometer data**
(teaser “em breve”). Escolhendo o Blu, o bot explica que está em construção e
oferece seguir com o Grøn ou deixar contato para aviso de abertura (sem
prometer vantagem/desconto); escolhendo o Grøn, segue o fluxo de 5 perguntas.
Arquitetura: **modelo de dados por chalé** (`CHALETS` no mockup — cada um com
disponibilidade/preços/regras próprios), fluxo único sem duplicação; quando o
Blu abrir, preenchem-se os campos dele.

### 7.1 Avaliação honesta

**Vantagens**

- **Uma decisão por vez** — some a parede de 14 campos; no celular, que é onde a
  reserva nasce, conversa com chips é o formato mais leve que existe.
- **Combina com a marca:** reservar no AKVA já é conversa (DM, WhatsApp); a
  experiência guiada é a antessala desse atendimento, não um formulário de hotel.
- **Numeração = contrato de esforço.** “1 de 5” diz quanto falta; formulário longo
  não diz nada. É o antídoto direto ao “questionário sem fim”.
- **Preço entra como fala, não como tabela:** logo após as datas, a conversa
  apresenta o total direto (−7%) antes de pedir qualquer dado — preço cedo,
  como no Desenho A.
- **Dados estruturados sem fricção:** cada resposta já nasce tipada (datas, pet,
  extras, aceite) para WhatsApp/CRM, igual ao A.
- **Sem LLM, sem custo por conversa, sem surpresa:** comportamento 100% previsível,
  testável nó a nó, nenhuma resposta inventada, nenhum preço alucinado.

**Riscos e mitigações**

- **Calendário dentro de chat é o nó difícil.** Digitar datas em texto é péssimo;
  a mitigação é o **híbrido chat + cards ricos**: a pergunta vem em balão, mas a
  resposta é um card de calendário de verdade (mesmo componente atual, lendo o
  `availability.json`), embutido na conversa. Idem resumo/política: card, não
  balão de texto corrido.
- **Chat pode parecer mais lento** para quem já sabe o que quer e só quer o preço.
  Mitigação: preço na 2ª fala, sem animação de “digitando” fingida (no máximo
  transição curta), e chips de atalho (“próximo fim de semana livre”).
- **Voltar e editar:** em formulário é óbvio, em chat precisa ser desenhado —
  cada resposta da pessoa vira um balão tocável (“editar”), e há um “voltar”
  discreto. Editar datas recalcula preço e limpa escolhas dependentes (manhãs do
  café) avisando o que mudou.
- **Abandono no meio:** conversa longa assusta se travar; mitigação é a numeração,
  salvar o estado no aparelho (retomar de onde parou ao reabrir) e o botão
  permanente “falar com uma pessoa” que leva ao WhatsApp com o que já foi
  respondido — abandono vira conversa, não perda.
- **Sensação de chat falso:** se a copy for robótica (“Selecione uma opção:”),
  vira robô de banco e quebra a marca. Mitigação: copy humana e curta (§7.3),
  sem fingir que é uma pessoa digitando — é “reserva guiada”, assumida.
- **Acessibilidade:** chips são botões de verdade (foco, teclado, leitor de tela
  com `aria-live` anunciando a pergunta nova); nunca depender só de cor ou de
  gesto. Quem usa leitor de tela ouve “pergunta 2 de 5” — a numeração ajuda aqui
  também.

**Veredito:** não é ruim — é, dos quatro, o que melhor traduz “atendimento” em
interface, desde que seja **híbrido** (balões + cards de calendário/resumo) e com
preço cedo. O custo é mais código que o A e copy que precisa ser cuidada como
atendimento, não como formulário.

### 7.2 O grafo da jornada

Cinco perguntas numeradas (boas-vindas e envio não contam como pergunta):

```mermaid
flowchart TD
    BV[Boas-vindas] --> P1[P1 · Datas<br/>card de calendário]
    P1 -->|período livre| PRECO[Apresenta total direto −7%]
    P1 -->|data ocupada| IND[Oferece janelas livres próximas] --> P1
    PRECO --> P2[P2 · Pet<br/>chips: sem pet / 1 / 2]
    P2 --> P3[P3 · Experiências<br/>chips com preço + Pular]
    P3 --> P4[P4 · Dados mínimos<br/>nome · WhatsApp · e-mail]
    P4 --> P5[P5 · Resumo + política<br/>card + aceite]
    P5 -->|aceitou| ENVIO[Enviar pedido<br/>WhatsApp estruturado]
    P5 -->|quer ajustar| P1
    BV -.->|a qualquer momento| HUM[Falar com uma pessoa<br/>WhatsApp com o já respondido]
    P2 -.-> HUM
    P3 -.-> HUM
    P4 -.-> HUM
    P5 -.-> HUM
```

Nós e transições:

| Nó | Tipo | Respostas → transição |
|---|---|---|
| Boas-vindas | fala + chip “Começar” | → P1. Se há estado salvo: “Continuar de onde parei” / “Começar de novo”. |
| **P1 · Datas** | card de calendário (`availability.json`, checkout sem risco) + atalhos (“próximo fim de semana livre”) | período livre → apresenta preço → P2 · período com noite ocupada → nó “indisponível”: mostra as janelas livres mais próximas como chips → volta a P1 sem contar como pergunta nova. |
| Preço | fala com total direto, noites e “−7% vs. Airbnb” | não é pergunta; segue para P2. Se a fonte for tabela sazonal, vale a frase de proteção do §4. |
| **P2 · Pet** | chips: “Sem pet” / “1 pet · +R$ 150” / “2 pets · +R$ 300” | qualquer chip → P3, total atualizado na fala seguinte. |
| **P3 · Experiências** | chips múltiplos com preço onde houver fonte (café abre manhãs), chip “Agora não” | selecionar/pular → P4. Sem preço com fonte, o item não entra como chip (decisão 4). |
| **P4 · Dados** | 3 campos curtos dentro da conversa, validação leve (WhatsApp com DDD, e-mail com @) | válido → P5 · inválido → fala curta pedindo só o campo errado, sem reiniciar. |
| **P5 · Resumo + política** | card de resumo (datas com mês, noites, pet, extras, total) + política curta expansível + chip de aceite | aceitou → envio · “Ajustar algo” → volta ao nó escolhido. |
| Envio | botão final | WhatsApp estruturado com tudo + aceite (emojis em escape unicode, como no Guia); com backend, POST + mesmo resumo. Fala final honesta: pedido enviado ≠ reserva confirmada. |

Ramificações transversais (valem em todos os nós):

- **Voltar um passo:** link discreto “voltar” — retorna à pergunta anterior sem
  perder as outras respostas.
- **Editar resposta anterior:** tocar no balão da própria resposta reabre aquele
  nó; ao confirmar, a conversa segue do ponto editado recalculando preço/total.
- **Sair e retomar:** estado salvo no aparelho (`localStorage`); ao reabrir o
  Reservar, oferece continuar. Sem dado sensível além do que a pessoa digitou.
- **Falar com humano:** botão permanente; abre WhatsApp já com datas/total/escolhas
  feitas até ali. É a válvula que impede o grafo de virar beco.

**Numeração dinâmica:** o total de perguntas é calculado pelo caminho, não fixo
no texto. No caminho padrão são 5 (datas, pet, experiências, dados, aceite).
Ramificações de recuperação (data indisponível, campo inválido, editar) **não**
incrementam o contador nem aumentam o total — a pessoa nunca vê “pergunta 3 de 7”
crescer. Se um dia um nó opcional sair do grafo (ex.: extras fora do pedido),
o total cai para 4 automaticamente.

### 7.3 Roteiro (copy de cada pergunta)

Tom AKVA: humano, CNV, curto, sem parecer robô; dias sempre com mês; limpeza
nunca citada; nenhum nome pessoal. Exemplo no caminho padrão:

> **Boas-vindas** — “Oi! Que bom que vocês estão pensando no AKVA. 🤍 São 5
> perguntinhas rápidas e eu já te passo o valor da reserva direta, 7% abaixo do
> Airbnb. Começamos?” [Começar]
>
> **Pergunta 1 de 5** — “Quais dias vocês imaginam? Toque no dia de chegada e no
> de saída — check-in a partir das 15h, checkout até as 12h.” [card de
> calendário] [atalho: próximo fim de semana livre]
> *(se ocupado)* “Essas datas já estão reservadas. As janelas livres mais
> próximas são estas — alguma funciona?” [chips com dias e mês]
>
> **Preço** — “De 12 a 14 de março, 2 noites: **R$ X** na reserva direta. No
> Airbnb, as mesmas datas sairiam por R$ Y.”
>
> **Pergunta 2 de 5** — “Vocês vêm com pet? Eles são bem-vindos por aqui.”
> [Sem pet] [1 pet · +R$ 150] [2 pets · +R$ 300]
>
> **Pergunta 3 de 5** — “Querem deixar alguma experiência pronta? Dá para
> decidir depois também, sem pressa.” [Café da manhã · R$ 210/manhã] [demais
> chips com preço] [Agora não]
>
> **Pergunta 4 de 5** — “Quase lá. Para confirmarmos a reserva e a nota, me
> passa seu nome, WhatsApp e e-mail?” [3 campos]
>
> **Pergunta 5 de 5** — “Confere se está tudo certo?” [card de resumo] “E a
> política de reserva direta, resumida: [4–6 linhas do §5] [ver completa]”
> [Li e aceito] [Quero ajustar algo]
>
> **Envio** — “Pronto! Toque abaixo para enviar o pedido pelo WhatsApp. Enviar
> ainda não confirma a reserva: a gente bloqueia as datas, combina o Pix e te
> confirma por lá, combinado?” [Enviar pedido · R$ X]

### 7.4 Implementação

- **Máquina de estados em JS puro** no site estático atual: o grafo é um objeto
  de configuração (nós, falas, chips, transições, validações); um renderizador
  desenha balões e cards. Sem LLM, sem biblioteca nova, sem backend novo —
  reaproveita calendário, `availability.json`, cálculo de preço (§4) e a
  montagem de WhatsApp do Guia.
- **Estado** num objeto único (datas, pet, extras, dados, aceite, passo atual),
  salvo no aparelho para retomar; editar um nó recalcula dependentes.
- **Esforço:** maior que o Desenho A (que reordena o modal existente) — estimativa
  de 2–3× o A, concentrado no renderizador da conversa e nos cards embutidos;
  calendário, preço e envio são reaproveitados dos dois. Manutenção depois é
  editar falas/nós na configuração, sem tocar no motor.
- **Medição por passo (GA4 já instalado):** eventos `reserva_passo` (nó +
  número), `reserva_preco_visto`, `reserva_editar`, `reserva_humano`,
  `generate_lead` no envio, todos com UTM de chegada. Isso mostra em qual
  pergunta o funil vaza — coisa que o formulário atual não mede — e permite
  comparar conversão D × A se um dia os dois coexistirem em teste.

### 7.5 Comparação e recomendação atualizada

| | A · uma tela | B · 3 passos | C · WhatsApp-first | **D · conversa guiada** |
|---|---|---|---|---|
| Sensação | formulário enxuto | produto guiado | pedido mínimo | **atendimento** |
| Preço cedo | sim, barra fixa | sim, tela 1 | estimado | **sim, 2ª fala** |
| Esforço de build | menor | médio | menor | maior (2–3× A) |
| Dados estruturados | sim | sim | parcial | sim |
| Risco principal | tela longa no celular | fricção de passos | conversa manual | copy robótica / chat lento |
| Medição por etapa | parcial | por tela | nenhuma | **por pergunta** |

**Recomendação atualizada:** se a prioridade é **corrigir rápido** (preço visível
+ política com aceite), o A continua sendo o caminho curto — e tudo que ele
constrói (preço, resumo, aceite, WhatsApp estruturado) é reaproveitado pelo D.
Se a prioridade é a **experiência que combina com a marca**, o D híbrido é o
desenho-alvo: é o único que transforma o formulário em atendimento sem custo de
LLM nem perda de dados. B fica dominado pelo D (mesma ideia de guiar, sem a
conversa); C segue como plano B se o backend demorar — e mesmo o D termina em
WhatsApp enquanto não há backend, então o fechamento não muda.

## 8. Decisões para Eduardo

1. **Desenho:** A (uma tela, preço primeiro — correção rápida), **D (conversa
   guiada — desenho-alvo)**, ou A agora e D em seguida reaproveitando as peças?
   (B e C ficam como alternativas registradas.)
2. **Preço na tela:** tabela sazonal mantida por ele (recomendado), “a partir de”,
   ou seguir sem total até o backend? Se tabela: quais faixas/valores?
3. **Política:** aprovar/ajustar sinal de 50% + restante em 7 dias e cancelamento
   integral até 30 dias / 50% até 7 dias — ou Pix integral à vista?
4. **Extras no formulário:** publicar os preços do Guia também no pedido
   (piquenique, surpresa, fogueira, massagem) ou tirar os chips sem preço e
   oferecer só no atendimento?

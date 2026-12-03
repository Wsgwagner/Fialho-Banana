# Fialho Banana: o passo a passo do projeto

Diário do que fizemos, explicado de um jeito simples.
A cada etapa nova, este arquivo ganha mais um pedaço.

---

## O ponto de partida

- **O objetivo:** deixar a página igual (ou bem parecida) ao protótipo de uma landing page de energético sabor banana caturra.
- **O que já existia:**
  - o `index.html` com **todo o conteúdo** escrito: menu, Novo Sabor, Benefícios, Sabor, Depoimentos, "Comprar agora" e rodapé;
  - o `styles/index.css` com estilo **só no menu**.
- **Imagens:** a pasta `assets/` tinha a lata, a banana e três ícones.

> **Ideia principal:** o **HTML** é o *conteúdo* (o que aparece). O **CSS** é a *aparência* (como aparece). Mais tarde entrou o **JavaScript**, que é o *comportamento* (o que muda sozinho).

---

## Parte 1: Menu, seção "Novo Sabor" e faixa amarela

**O que fizemos**
- Criamos **variáveis de cor** no `:root` (`--amarelo`, `--fundo`...). Trocando uma cor ali, ela muda no site inteiro.
- Deixamos o "Novo Sabor" em **duas colunas**: texto à esquerda, lata à direita.
- Juntamos os dois `<h1>` num título só e pintamos só "BANANA CATURRA" de amarelo com um `<span>`.
- Acrescentamos a etiqueta "NOVO SABOR", os dois botões e a **faixa amarela**.

**Como funciona (simples)**
- `display: flex` coloca as coisas **lado a lado**.
- O círculo amarelo é uma `div` com `border-radius: 50%`: um quadrado com cantos tão arredondados que vira **círculo**.

---

## Parte 2: Começando a animação

### Etapa 1: o palco
- Colocamos a banana do lado da lata, as duas dentro da coluna da direita (o "palco").
- A lata ficou **cinza** com `filter: grayscale(100%)`: "lata sem sabor = sem cor".

### Etapa 2: a lata pulando
- Criamos a primeira animação com `@keyframes pular`.
- **Keyframes** são os "quadros-chave": você diz como o elemento está no `0%`, no `50%` e no `100%`, e o navegador **preenche o meio**.
- `translateY(-25px)` sobe a lata e `rotate(...)` inclina.

### Etapa 3: a banana perseguindo
- `translateX` move na **horizontal**.
- `opacity` de 0 para 1 faz a banana **aparecer** aos poucos.

### Etapa 4: braços e pernas
- Uma `<img>` não pode ter nada dentro. Por isso cada personagem virou uma **caixa** (`div`) com a imagem e 4 tracinhos (`span`) dentro.
- `transform-origin: top center` faz o tracinho girar **pela ponta de cima**, como um ombro ou um quadril.
- `alternate` faz ir e voltar. O `animation-delay` negativo faz um lado balançar **ao contrário** do outro, como quando a gente anda.

---

## Parte 3: Testando ideias antes de decidir

Antes de mexer no código de verdade, montamos **demonstrações** para comparar:
- **Onde correr:** na pista embaixo, por trás do texto ou só na coluna da direita.
- **"Vindo do fundo":** os personagens começam **pequenos e mais para cima** (longe) e vão **crescendo e descendo** (chegando perto da tela).
- **Mais vida:** **olhos**, a lata **olhando para trás**, um **susto** e a perseguição usando a seção inteira.

> **Lição:** testar numa cópia antes evita estragar o que já funciona.

---

## Parte 4: Imagens com cara de verdade

A lata antiga parecia um **celular**. Desenhamos imagens novas em **SVG**:
- **SVG** é uma imagem feita de **código**, parecida com HTML. Ela não fica borrada quando cresce, o que é perfeito para personagens que vão de pequenos a grandes.
- **Lata:** tampa oval de metal, brilho de cilindro, rótulo enrolado, gotinhas de água (gelada!) e uma **bananeira** no rótulo.
- **Banana:** gordinha como a caturra, com cabinho esverdeado, quinas e pintinhas.

| Arquivo | Para que serve |
|---|---|
| `lata-sem.svg` | a lata **que corre** (sem bananeira) |
| `lata.svg` | a lata **final** (com bananeira) |
| `banana-em-pe.svg` | a banana **personagem** |
| `banana.svg` | a banana deitada (para a seção Sabor) |

---

## Parte 5: As duas histórias da animação

### Etapa 5: preparar o palco
- **Duas latas:** a cinza corre. A colorida (`lata-final`) fica escondida e aparece no final. Parece que **uma vira a outra**.
- **Centralizar:** `left: 50%` + `margin-left` negativo, com metade da largura.
- **`transform-origin: bottom center`:** o personagem cresce **a partir dos pés**.
- **`z-index`:** funciona como **camadas**. O texto (2) fica na frente dos personagens (1). Só funciona em elemento que tem `position`.

### Etapa 6: os olhos
- O olho é um `span` branco com outro `span` preto dentro, a pupila. Mudar o `left` da pupila faz o personagem **olhar para os lados**.
- As **sobrancelhas bravas** da banana são feitas com `::before`, um "elemento fantasma" que o CSS cria sem mexer no HTML.
- Tudo em **%** para crescer junto com o personagem.

### Etapa 7: História 1, a perseguição (10 segundos)
- A lata vem do fundo, para, **olha para trás**, grita **"Socorro!!"** e foge em zigue-zague. A banana alcança e "entra" na lata. Nasce a lata colorida.
- **Várias animações ao mesmo tempo:** separadas por vírgula. Elas não brigam porque mexem em propriedades **diferentes**: `transform` no pulinho, e `translate`/`scale`/`rotate` no andar e crescer.
- **Centralizar um texto de tamanho desconhecido:** uma caixa 3 vezes mais larga, com o texto no meio.

### Etapa 8: as histórias viram classes + o primeiro JavaScript
- Cada história é uma **classe** no palco (`historia-corrida`, `historia-fusao`). Trocar a classe troca a história.
- `forwards` faz a animação rodar **uma vez** e parar no último quadro.
- **O JavaScript, em uma frase:** *"quando a lata final terminar de aparecer, tire a classe da história atual e coloque a da próxima"*.
  - `addEventListener('animationend', ...)` = "quando a animação terminar, faça isto".
  - `%` (resto da divisão) faz a lista dar a volta: 0 → 1 → 0 → 1...
  - `void palco.offsetWidth` é um truque para o navegador **recomeçar** as animações.

### Etapa 9: História 2, a conversa
- As duas entram andando, uma de cada lado, e **conversam em balões**.
- O **rabinho do balão** é uma caixa sem tamanho com bordas grossas: só a borda de cima tem cor, e isso desenha um **triângulo**.

### Etapa 10: a dança da fusão
- **Poses:** cada braço e cada perna tem sua própria animação de `rotate`.
- **Parar o balanço na conversa:** o tamanho do balanço virou uma **variável animável** (`@property --balanco`), que vai de 30° a 0°.
- **Braço por cima da cabeça:** ir de `-120deg` até `-240deg` passa por `-180deg`, que é **para cima**.

### Etapa 11: o clarão
- Um círculo com degradê (branco → amarelo → transparente) que **cresce e some**.
- `overflow-x: clip` corta o que sai pelos lados, **sem criar barra de rolagem**.

### Fusão com emoção (História 2 passou para 20 segundos)
- **Aura:** `filter: drop-shadow(...)`, uma sombra colorida e borrada em volta do personagem.
- **Olhar determinado:** o olho "aperta" com `scale: 1 0.55`.
- **Raios girando:** `repeating-conic-gradient`, fatias como numa pizza.
- **Faíscas:** uma bolinha só, com várias cópias feitas de `box-shadow`.
- **A seção treme:** `.novosabor:has(.historia-fusao)` quer dizer "a seção que **tem dentro** a fusão". O pai reage ao filho.
- **Tela branca** cobrindo tudo na explosão.

---

## Erros que aconteceram (e o que aprendemos com eles)

| Erro | Por que deu problema | Lição |
|---|---|---|
| `class="Lata"` com L maiúsculo | o CSS procurava `.lata` | **classes diferenciam maiúscula de minúscula** |
| `height: 440%` em vez de `440px` | `%` é relativo à caixa de fora: a lata ficou com 1936px | conferir a **unidade** |
| `filter` colocado no `.circulo` | o círculo ficou cinza, não a lata | conferir **em qual bloco** a linha entra |
| bloco `.perna, .braco` cortado no meio | faltou a `}` e o navegador ignorou o resto | ao trocar um bloco, **selecionar o antigo inteiro** antes de colar |
| posições antigas não apagadas | no CSS, **a regra de baixo ganha** | apagar o antigo quando colar o novo |
| `z-index` sem `position` | o `z-index` não funciona sozinho | sempre junto de `position` |
| `rotate(0deg)` no fim do `pular` | dava um "tranco" a cada pulo | o **fim** da animação deve ser igual ao **começo** |

---

## O que falta fazer

- [ ] Estilizar **Benefícios** (os 3 cards com ícones)
- [ ] Estilizar **Sabor** (com a `banana.svg`)
- [ ] Estilizar **Depoimentos**
- [ ] Estilizar **"Bora abrir um Fialho?"** (bloco amarelo com o e-mail)
- [ ] Estilizar o **rodapé**
- [ ] Deixar a página **responsiva** (funcionar bem no celular)

---

## Mini-dicionário

| Palavra | O que é |
|---|---|
| **HTML** | o conteúdo da página |
| **CSS** | a aparência da página |
| **JavaScript** | o comportamento: faz coisas acontecerem sozinhas |
| **classe** | um "nome" que a gente dá a um elemento para estilizar ou encontrar |
| **`@keyframes`** | a receita de uma animação, quadro a quadro |
| **`position: absolute`** | o elemento fica "solto" e se posiciona pelo pai que tem `position` |
| **`z-index`** | a ordem das camadas: quem fica na frente |
| **SVG** | imagem feita de código, que não borra quando cresce |
| **`%` no CSS** | proporção em relação à caixa de fora |
| **`::before` / `::after`** | "elementos fantasmas" criados pelo CSS |

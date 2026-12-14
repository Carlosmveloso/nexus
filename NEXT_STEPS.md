# Nexus — Próximos passos (até o fim da Fase 1)

> O caminho até o fim da Fase 1, dividido em 4 etapas.
> Cada etapa tem um **objetivo** (aonde você quer chegar), as **entregas** (o que precisa existir no final) e os **meios** (o que estudar e fazer para chegar lá).
>
> Criado em 6 de dezembro de 2026. Marque cada caixa quando terminar.

---

## Visão geral

| Etapa | Tempo estimado | Objetivo | Entrega principal |
| --- | --- | --- | --- |
| 0. Organização | 1 dia | Projeto organizado e rotina definida | Arquivos no GitHub e horário no calendário |
| 1. Primeiros passos | 1 semana | Entender variáveis, decisões e repetição | O Orus conversa no terminal até você digitar "exit" |
| 2. Tarefas e áreas | 1 semana | Entender listas, dicionários e funções | Comandos "add", "list" e "done" funcionando |
| 3. Memória e datas | 1 semana | Entender arquivos, datas, erros e módulos | Tarefas salvas, comando "today" e Fase 1 concluída |

**Objetivo da Fase 1:** no terminal, você adiciona tarefas por área, vê a lista, marca tarefas como feitas e vê o que vence hoje. E as tarefas continuam lá depois que você fecha o programa.

**Regras para todas as etapas:**
- Você escreve todo o código. O Claude explica, dá dicas e revisa.
- Faça um commit sempre que algo novo funcionar.
- Ao terminar cada entrega, mostre o código ao Claude para revisão.

---

## Etapa 0 — Organização

**Objetivo:** deixar o projeto organizado e a rotina definida, para começar a Fase 1 sem nada pendente.

**Entregas:**
- [x] `README.md`, `CLAUDE.md`, `REQUIREMENTS.md` e `NEXT_STEPS.md` na pasta principal do `nexus`
- [x] A parte "Why I am building Nexus" do README escrita (3 a 5 frases)
- [ ] Blocos de estudo no Calendário do Mac e do iPhone (6 a 8 horas por semana)
- [ ] Extensão Ruff instalada no VS Code, com "Format On Save" ligado
- [ ] Arquivo `LEARNING.md` criado, com o título "Week 1"
- [ ] Commit `docs: add plan, requirements and tutor rules` no GitHub

**Meios:**
1. **Arquivos:** baixe os arquivos que o Claude mandou e coloque na pasta principal, no lugar dos antigos.
2. **Porquê:** escreva em português primeiro. Depois peça ajuda para passar para o inglês.
3. **Horário:** escolha dias e horas fixos. Exemplo: segunda, quarta e sexta das 19h às 21h, mais sábado das 9h às 11h. Crie eventos que se repetem toda semana.
4. **Formatador:** no VS Code, abra Extensões, procure "Ruff" e instale. Depois, em Configurações, procure "Format On Save" e ligue.
5. **Commit:** no terminal, dentro da pasta `nexus`: `git add .`, depois `git commit -m "docs: add plan, requirements and tutor rules"`, depois `git push`.

**Pronto quando:** tudo está no GitHub, e os blocos de estudo aparecem no seu calendário.

---

## Etapa 1 — Primeiros passos

**Objetivo:** entender variáveis, textos, decisões (`if/else`) e repetição (`while`), e usar isso para o Orus conversar com você no terminal.

**Entregas:**
- [ ] **Desafio 1:** o Orus pergunta o seu nome e responde "Olá, \<seu nome\>! Eu sou o Orus. Vamos organizar o seu dia?"
- [ ] **Desafio 2:** o loop principal. O Orus pergunta "What do you want to do?" e repete a pergunta até você digitar "exit"
- [ ] **Desafio 3:** o comando "help" mostra os comandos que existem, e um comando desconhecido recebe a resposta "I don't know this command. Type 'help'."
- [ ] Pelo menos 3 commits na semana
- [ ] 3 linhas no `LEARNING.md` no domingo
- [ ] As caixas das tarefas feitas marcadas no README

**Meios:**
- **Estudo (cerca de 40% do tempo):**
  - Tutorial oficial do Python em português (docs.python.org/pt-br): a introdução informal (números, textos, variáveis) e a parte de controle de fluxo (`if`, `while`).
  - Opcional, em vídeo: o curso de Python do Curso em Vídeo (Gustavo Guanabara), no YouTube. Faça só as aulas desses temas.
- **Prática (cerca de 60% do tempo):**
  - Teste cada exemplo do tutorial digitando `python3` no terminal (modo interativo).
  - Faça os desafios na ordem. Cada um usa o anterior.
- **Dicas:**
  - Desafio 1: você precisa de uma função que lê o que você digita, outra que mostra texto, e um jeito de **guardar** o que foi digitado.
  - Desafio 2: pense em "enquanto a resposta não for 'exit', continue perguntando".
  - Desafio 3: compare o que foi digitado com cada comando que você conhece.

**Pronto quando:** você roda `python main.py`, conversa com o Orus, digita "help" e vê a lista, e só sai quando digita "exit".

---

## Etapa 2 — Tarefas e áreas

**Objetivo:** entender listas, dicionários e funções, e usar isso para guardar tarefas por área enquanto o programa está aberto.

**Entregas:**
- [ ] A lista das 7 áreas: work, college, personal projects, job search, social media, lifestyle, investments
- [ ] Cada tarefa é um dicionário com título, área e se está feita
- [ ] Comando **"add"**: pede o título e a área, e adiciona a tarefa
- [ ] Comando **"list"**: mostra as tarefas agrupadas por área, com um número para cada uma
- [ ] Comando **"done"**: pede o número da tarefa e marca como feita
- [ ] Cada comando é uma função separada
- [ ] Pelo menos 3 commits, o `LEARNING.md` atualizado e as caixas do README marcadas

**Meios:**
- **Estudo:**
  - Tutorial oficial: a parte de estruturas de dados (listas e dicionários) e a parte de funções.
  - Curso em Vídeo (opcional): as aulas de listas, dicionários e funções.
- **Prática:**
  - Antes de programar, escreva no papel como uma tarefa vai ser: quais campos ela tem?
  - Faça um comando por vez, nesta ordem: "add", depois "list", depois "done".
  - Depois que tudo funcionar, mova cada comando para a sua própria função.
- **Regras do REQUIREMENTS.md que valem aqui:**
  - **RN01:** toda tarefa tem título e pertence a exatamente uma área. O que o Orus faz se a área digitada não existir?
  - **RN03:** se a prioridade não for escolhida, ela é média. (Opcional nesta etapa.)

**Pronto quando:** você adiciona 5 tarefas em áreas diferentes, vê a lista agrupada por área e marca 2 como feitas, sem o programa quebrar.

---

## Etapa 3 — Memória e datas

**Objetivo:** entender arquivos, JSON, datas, erros e módulos, e usar isso para o Nexus guardar as tarefas para sempre e mostrar o que vence hoje.

**Entregas:**
- [ ] As tarefas são salvas num arquivo JSON e carregadas quando o Nexus abre
- [ ] Cada tarefa pode ter um prazo (uma data)
- [ ] Comando **"today"**: mostra as tarefas que vencem hoje
- [ ] O Nexus não quebra com uma entrada errada (letra no lugar de número, data inválida, número de tarefa que não existe)
- [ ] Os comandos ficam na pasta `cli/`, e o `main.py` só inicia o programa
- [ ] **Entrega final da Fase 1:** um vídeo de 1 minuto mostrando o Nexus funcionando (opcional: postar no LinkedIn)
- [ ] O README atualizado: a Fase 1 marcada como feita e o "Current phase" mudado para Phase 2

**Meios:**
- **Estudo:**
  - Tutorial oficial: as partes de entrada e saída (arquivos), erros e exceções (`try/except`) e módulos (`import`).
  - A documentação dos módulos `json` e `datetime` do Python.
- **Prática:**
  - Primeiro, salve e carregue a lista no JSON. Teste: feche o programa, abra de novo e veja se as tarefas continuam lá.
  - Depois, adicione o prazo e o comando "today".
  - Depois, tente quebrar o seu próprio programa de propósito, digitando coisas erradas. Cada vez que ele quebrar, trate o erro.
  - Por último, organize o código em módulos dentro de `cli/`.
- **Dica:** guarde as datas no formato `AAAA-MM-DD` (por exemplo, `2026-12-21`). Esse é o padrão ISO, e ele facilita comparar datas.

**Pronto quando:** você passa no teste "Done when" da Fase 1 no README: adiciona, lista e conclui tarefas por área, o "today" mostra as tarefas de hoje, e tudo continua lá depois de fechar e abrir o Nexus.

---

## Depois da Fase 1

Na Fase 2, o arquivo JSON dá lugar ao PostgreSQL. Antes de começar, peça ao Claude um novo `NEXT_STEPS.md` para a Fase 2.
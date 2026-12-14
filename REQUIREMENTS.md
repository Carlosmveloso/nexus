# Nexus — Requisitos e regras de negócio

> Contexto do projeto Nexus. Define o que o Nexus faz, como ele deve ser e as regras que ele sempre segue. Vale para todas as fases do plano (veja `README.md`).
>
> Última atualização: 14 de dezembro de 2026.

---

## Visão geral

O Nexus é um organizador da vida do dev. O Orus, o assistente dele, mostra o que fazer hoje, sugere o melhor horário para cada tarefa e manda lembretes no Mac e no iPhone. Ele é feito para o criador primeiro e fica pronto para outros devs depois.

| Conceito | O que é | Exemplo |
| --- | --- | --- |
| Área | Uma parte da vida | Faculdade |
| Projeto | Um objetivo dentro de uma área, com várias tarefas | Farol Pitimbu |
| Tarefa | Algo para fazer, com área, prazo e prioridade | Estudar SQL, 1h, até sexta |
| Subtarefa | Um passo dentro de uma tarefa | Ler o capítulo 3 |
| Tag | Uma etiqueta para agrupar tarefas | #leitura |
| Evento fixo | Um compromisso com hora marcada | Aula das 19h às 22h |
| Rotina | Os horários e limites do usuário | Dormir às 23h, no máximo 8h de tarefas por dia |
| Lembrete | Um aviso no Mac ou no iPhone | "Prazo amanhã: trabalho de banco de dados" |
| Sugestão | Um plano do Orus que o usuário aceita ou muda | "Faça o relatório das 14h às 15h" |

---

## Requisitos funcionais (RF)

O que o Nexus faz. A coluna "Fase" diz em que fase do plano o requisito é construído.

### Tarefas

| Código | Requisito | Fase |
| --- | --- | --- |
| RF01 | Criar uma tarefa com título e área | 1 |
| RF02 | Dar à tarefa um prazo, uma prioridade (alta, média ou baixa) e um tempo estimado | 1 e 2 |
| RF03 | Marcar uma tarefa como feita | 1 |
| RF04 | Ver as tarefas e os eventos de hoje (tela Hoje) | 1 e 4 |
| RF05 | Ligar uma tarefa a um projeto e a tags | 2 |
| RF06 | Criar subtarefas (checklist) dentro de uma tarefa e marcá-las como feitas | 2 |
| RF07 | Criar tarefas que se repetem: todo dia, toda semana, todo mês ou em dias escolhidos | 2 |
| RF08 | Editar uma tarefa e apagá-la (ela vai para a lixeira) | 2 |
| RF09 | Recuperar uma tarefa ou um projeto da lixeira | 2 |
| RF10 | Iniciar e parar o cronômetro de uma tarefa | 2 |
| RF11 | Adicionar uma tarefa em segundos, com uma caixa de texto só (captura rápida) | 4 |

### Áreas e projetos

| Código | Requisito | Fase |
| --- | --- | --- |
| RF12 | O Nexus começa com 7 áreas: trabalho, faculdade, projetos pessoais, busca de emprego, redes sociais, lifestyle e investimentos | 1 |
| RF13 | Criar, renomear e esconder áreas | 2 |
| RF14 | Criar projetos dentro de uma área, com status (ativo, pausado ou concluído), meta, prazo final e cor ou ícone | 2 |
| RF15 | Ver o progresso de um projeto (porcentagem de tarefas feitas) | 2 |

### Agenda e planejador

| Código | Requisito | Fase |
| --- | --- | --- |
| RF16 | Cadastrar eventos fixos, como aulas e reuniões, com início e fim | 2 |
| RF17 | Cadastrar a rotina: horário de dormir e acordar, máximo de horas de tarefas por dia, pausas entre blocos e dia de descanso | 5 |
| RF18 | "Planejar meu dia": o Orus sugere uma agenda, e o usuário aceita, muda ou recusa | 5 |
| RF19 | Sugerir o melhor dia da semana para uma tarefa nova | 5 |
| RF20 | Guardar se o usuário aceitou, mudou ou recusou cada sugestão | 5 |

### Lembretes

| Código | Requisito | Fase |
| --- | --- | --- |
| RF21 | Resumo da manhã: o que o usuário tem para hoje | 4 |
| RF22 | Aviso antes de começar um bloco | 4 |
| RF23 | Aviso de prazo chegando | 4 |
| RF24 | Revisão da noite: o que foi feito e o que fica para amanhã | 4 |
| RF25 | Ligar e desligar cada tipo de lembrete, e escolher a frequência | 4 |
| RF26 | Modo não perturbe, que o usuário liga e desliga na mão | 4 |
| RF27 | Quando uma tarefa atrasa, o Orus pergunta o que fazer: fazer hoje, escolher nova data ou cancelar | 4 |

### Revisão, conta e dados

| Código | Requisito | Fase |
| --- | --- | --- |
| RF28 | Login com e-mail e senha | 4 |
| RF29 | Exportar todos os dados em CSV ou JSON | 4 |
| RF30 | Apagar a conta e todos os dados | 4 |
| RF31 | Revisão semanal: tempo por área, tarefas feitas e estimativa vs tempo real | 6 |

---

## Regras de negócio (RN)

As regras que o Nexus sempre segue, em qualquer tela. No código, cada regra vira uma verificação e um teste.

| Código | Regra |
| --- | --- |
| RN01 | Toda tarefa tem um título e pertence a exatamente uma área. |
| RN02 | Uma tarefa pertence a no máximo um projeto, e esse projeto precisa ser da mesma área da tarefa. |
| RN03 | A prioridade é alta, média ou baixa. Se o usuário não escolher, ela é média. |
| RN04 | Uma tarefa atrasada é aquela cujo prazo passou e que não está feita. Ela nunca muda de data sozinha: o Orus pergunta o que fazer. |
| RN05 | Quando uma tarefa que se repete é marcada como feita, o Nexus cria a próxima automaticamente. |
| RN06 | Tudo o que é apagado vai para a lixeira e fica lá por 30 dias. Depois disso, é apagado de vez. |
| RN07 | O planejador só sugere. Nada muda na agenda sem a aprovação do usuário. |
| RN08 | O planejador nunca coloca tarefas em cima de eventos fixos, depois do horário de dormir, antes de acordar ou no dia de descanso. |
| RN09 | O planejador não passa do máximo de horas de tarefas por dia e sempre deixa as pausas entre blocos. |
| RN10 | No planejador v1, tarefas com prazo mais perto e prioridade mais alta vêm primeiro. |
| RN11 | Com o modo não perturbe ligado, o Nexus não envia notificações. |
| RN12 | O usuário pode renomear ou esconder qualquer área. Uma área com tarefas não pode ser apagada, só escondida. |
| RN13 | O progresso de um projeto é: tarefas feitas ÷ total de tarefas do projeto (sem contar as da lixeira e as canceladas). |
| RN14 | O tempo real de uma tarefa é a soma de todos os períodos do cronômetro. |
| RN15 | Todo dado tem um dono (`user_id`). Um usuário nunca vê os dados de outro. |
| RN16 | Quando uma tarefa é marcada como feita, todas as subtarefas abertas dela também ficam feitas. |
| RN17 | Quando um projeto é concluído e ainda tem tarefas abertas, o Orus pergunta o que fazer com cada uma: tirar do projeto (ela fica na área), marcar como feita ou cancelar. |
| RN18 | Uma tarefa cancelada não é apagada. Ela fica com o status "cancelada", sai das listas e continua no histórico. Vale para a RN17 e para a RF27. |
| RN19 | Os lembretes do período de não perturbe não se perdem. Quando o modo desliga, chega um resumo só, sem os lembretes que perderam o sentido (por exemplo, o aviso de um bloco que já começou). |
| RN20 | Valores padrão da rotina: no máximo 6h de tarefas por dia, pausas de 15 min entre blocos, dormir às 23:00, acordar às 07:00 e descansar no domingo. O usuário pode mudar todos. |

---

## Requisitos não funcionais (RNF)

Como o Nexus deve ser: seguro, rápido e fácil de usar.

| Código | Tipo | Requisito |
| --- | --- | --- |
| RNF01 | Segurança | As senhas são guardadas com hash, nunca como texto puro. |
| RNF02 | Segurança | Tudo o que passa pela internet usa HTTPS. |
| RNF03 | Segurança | Segredos (senha do banco, chaves) ficam só no `.env`, nunca no GitHub. |
| RNF04 | Privacidade | Os dados de cada usuário são separados pelo `user_id`. |
| RNF05 | Backup | Uma cópia do banco por dia, guardada por pelo menos 7 dias. |
| RNF06 | Disponibilidade | A partir da Fase 4, a API fica ligada 24 horas, para os lembretes funcionarem. |
| RNF07 | Desempenho | A tela Hoje abre em menos de 1 segundo. |
| RNF08 | Usabilidade | Adicionar uma tarefa leva menos de 10 segundos. |
| RNF09 | Plataformas | O Nexus funciona no terminal do Mac e como app instalado no Mac e no iPhone. |
| RNF10 | Datas | Todas as datas são salvas com fuso horário, para os lembretes chegarem na hora certa. |
| RNF11 | Qualidade | As regras de negócio têm testes automáticos com `pytest`. |
| RNF12 | Código | Código, comentários e commits em inglês. |
| RNF13 | IA | Os modelos do Orus são próprios. Nenhuma LLM ou API de IA antes da Fase 10. |

---

## O que muda no plano

- **Fase 2:** o banco ganha tags, subtarefas, tarefas que se repetem, lixeira e projetos com status, meta e cor.
- **Fase 4:** entram login, backup diário, exportar dados, apagar conta, os 4 tipos de lembrete e o modo não perturbe. O login sai da Fase 10 e vem para a Fase 4, porque a API vai para a internet nessa fase.
- **Fase 5:** a rotina ganha pausas entre blocos e dia de descanso.

## Ainda falta decidir

- [x] Ao marcar uma tarefa como feita, as subtarefas também ficam feitas? → RN16
- [x] Quando um projeto é concluído, o que acontece com as tarefas abertas dele? → RN17 e RN18
- [x] Os lembretes que chegam durante o modo não perturbe somem ou aparecem depois? → RN19
- [x] Valores padrão da rotina: quantas horas por dia, pausas de quantos minutos, horário de dormir e dia de descanso → RN20
- [ ] O que cada área tem de especial (trabalho, faculdade, busca de emprego...)
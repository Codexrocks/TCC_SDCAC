# Cronograma

**Entrega do TCC: 10/12/2026.** Onze semanas a partir de 24/09.

Cada semana tem um entregável, um responsável e um **critério de aceite** — a
condição que permite dizer "pronto" sem discussão. Sem critério escrito não há
como recusar uma entrega, e a recusa vira atrito.

## Prazos do professor

<!-- QUADRO:inicio prazos-do-professor -->
<!-- Bloco gerado por scripts/quadro.py a partir de quadro.toml. Editar aqui nao adianta: a proxima execucao reescreve. -->

| Data | Entrega | Estado |
|---|---|---|
| **05/09/26** | Tema do trabalho e composição do grupo — *Tarefa 01* | ✅ **Entregue em 03/09/2026** — [registro](entregas/tarefa-01.md) |
| **24/09/26** | Introdução do artigo no template **COBEM 2026** — *Tarefa 02* | ✅ **Entregue parcial em 24/09/2026** — [registro](entregas/tarefa-02.md) |
| Quinzenal | Reunião de acompanhamento com o orientador | 🔁 Recorrente |
| **19/11/26** | **Seção de Resultados reenviada**, com legenda e fonte em toda tabela | ✅ **Entregue em 19/11/2026** |
| **10/12/26** | **Entrega do TCC** | ⏳ Vence em 7 dias |
| Dezembro | Apresentação e defesa | 🗓️ Sem prazo |
<!-- QUADRO:fim prazos-do-professor -->

## Onde estamos

Honestidade sobre o ponto de partida, porque é o que torna o resto realizável ou
não. A coluna **Situação** é calculada contra o dia em que a página foi gerada —
não há data escrita à mão aqui, porque data escrita à mão envelhece:

<!-- QUADRO:inicio capitulos -->
<!-- Bloco gerado por scripts/quadro.py a partir de quadro.toml. Editar aqui nao adianta: a proxima execucao reescreve. -->

| Capítulo | Estado | Quem | Semana prevista | Situação |
|---|---|---|---|---|
| 1. Introdução | Entregue parcial em 24/09. Os seis blocos de complementação foram preenchidos fora do repositório e sincronizados em 13/10; falta conferir a extensão no template, cujo teto é de 2 páginas | Yasmin, Filipe | S5 | ✅ Escrito |
| 2. Referencial teórico | Escrito pela Yasmin em 28/09 e reorganizado em 13/10 para a estrutura da 3ª reunião — 3 seções, 8 elementos do problema. As 13 fontes foram conferidas e entraram na lista em ABNT (#64) | Yasmin | S5 | ✅ Escrito |
| 3. Metodologia | Escrita e versionada em 28/09 — 9 subseções. **As quatro lacunas da M2 fecharam**, a última em 12/11. As 7 fontes entraram em `referencias.md` (#121) e foram confirmadas pelo Davi em 17/11 | Davi (caneta) | S5 | ✅ Escrito |
| 4. Resultados | Escrita sobre dez sementes. Seis subseções, 4 tabelas e 1 figura, todas com legenda e fonte. A 4.4 reporta a avaliação heurística — 20 achados, nenhum grau 4 — e a 4.6 declara que ela teve um avaliador | Filipe (caneta) | S13 | ✅ Escrito |
| 5. Conclusão | Escrita. Cinco subseções, com resposta própria para cada grandeza da pergunta e os oito objetivos avaliados | Davi (caneta) | S14 · ▶️ em curso | ✅ Escrito |
<!-- QUADRO:fim capitulos -->

**O código existe, e ainda não está na `main`.** O motor de análise — schema
dos três bancos, as quatro dimensões e a composição da nota — está na fila de
Pull Requests #65 a #70, aberta em 13/10. Na `main` o que existe é a
especificação do gerador, que entrou pelo Pull Request #43, em 24/09. **O
gerador de eventos, que é a S6, não começou** — enquanto ele não existir, o
motor roda contra fixture e nenhum número do artigo sai dali.

A S5 carrega, além da Metodologia, o que ficou de S2 a S4. É a única semana com
acúmulo declarado — depois dela o cronograma volta a ter uma entrega por semana.

## As onze semanas

| # | Período | Entregável | Critério de aceite | Quem |
|---|---|---|---|---|
| **S5** | 25/09–01/10 | `artigo/03-metodologia.md` + arquitetura v2 · **o atrasado de S2 a S4** · ajustar a Introdução à **D-25**, que amplia a dimensão 3 | Teste de coerência pergunta ↔ objetivos ↔ métricas aprovado · **D-12 a D-19 fechadas** · cenários definidos | Davi (caneta) · Yasmin (cenários) · Filipe (métricas) |
| **S6** | 02–08/10 | Schema, migrações, **gerador de eventos** e ingestão | Uma semente completa gerada · as **sete checagens** do catálogo passando · carga por `COPY` | **Filipe** (gerador) · Davi (schema e ingestão) |
| **S7** | 09–15/10 | C0 (regras fixas) e motor D1 | Cenários pontuais produzem o score esperado · C0 e C1 selecionáveis por flag · **C0 sem nenhum histórico do funcionário** | Davi + Yasmin |
| **S8** | 16–22/10 | D2 (desvio do padrão) e D3 (exposição + higiene) | C2 e C3 executam ponta a ponta · cenário longitudinal gera exposição crescente **sem** alerta pontual · D3 reporta as duas parcelas separadas | Davi + Yasmin |
| **S9** | 23–29/10 | Dashboard Streamlit | Leitor externo identifica em **menos de 1 min** por que um usuário está em risco alto · risco decomponível por dimensão | Filipe |
| **S10** | 30/10–05/11 | Isolation Forest — **opcional** | Documentado como benchmark · o TCC não depende dele | Filipe |
| **S11** | 06–12/11 | Execução de todos os cenários nas quatro configurações | Reprodutível por script único · o número de sementes definido pela **D-13**, as mesmas nas quatro configurações | Todos (Yasmin) |
| **S12** | 13–19/11 | Tabela de ablação, sensibilidade dos pesos, gráficos | Cada número sai de notebook versionado · Wilcoxon pareado sobre as diferenças | Filipe + Davi |
| **S13** | 20–26/11 | `artigo/04-resultados.md` | Cada limitação nomeada tem proposta de trabalho futuro · LGPD e ISO 27001 entram aqui | Filipe (caneta) |
| **S14** | 27/11–03/12 | `artigo/05-conclusao.md` | A pergunta é respondida com **sim, não ou parcialmente — e um número** | Davi (caneta) |
| **S15** | 04–10/12 | Versão final diagramada · **ENTREGA 10/12** | 8 a 12 páginas no template do professor · zero referência não conferida · responsabilidade autoral | Todos |
| **S16** | 11/12 em diante | Slides, ensaio cronometrado, defesa | Cada integrante apresenta qualquer seção sob sorteio | Todos |

## Como o trabalho chega ao repositório

A equipe e os papéis continuam os mesmos. **O que mudou é só o caminho:** desde
21/11/2026 a **Yasmin** abre os próprios Pull Requests, com autorização do Davi;
o **Filipe** produz fora do GitHub — documento, planilha, rascunho — e o Davi
versiona. O merge é sempre do Davi.

> **Os dois arquivos já foram corrigidos.** O [`AGENTS.md`](../AGENTS.md) e a
> [política de uso de IA](uso-de-ia.md) afirmavam que, desde 23/09, o Davi
> conduzia o trabalho sozinho. A frase descrevia mal o que houve: quem ficou
> com uma pessoa foi a **aprovação de Pull Request**, não o trabalho. São
> arquivos protegidos, entraram em Pull Request próprio e hoje dizem o mesmo
> que esta página.

| | |
|---|---|
| **Quem produz** | Yasmin e Filipe, na ferramenta que preferirem |
| **Quem versiona** | Davi, por Pull Request |
| **Quem responde pelo conteúdo** | Quem produziu — a autoria não muda por causa do caminho |

Três consequências que valem saber:

- **A declaração de IA continua obrigatória**, e não vira frase genérica. Quem
  produz diz se usou assistente e no quê; o Davi transcreve. Os quatro campos do
  Pull Request passam a ser respondidos assim:

  | Campo | O que responder |
  |---|---|
  | Qual IA | A que **quem produziu** usou — não a que o Davi usou para versionar |
  | No que ajudou | O que ela fez no material recebido. Se quem produziu não informou, **escreva isso**: "não declarado por quem produziu" |
  | O que é seu | Nomear a pessoa e o que ela decidiu. "Versionado por Davi" não responde |
  | Conferiu tudo? | Responde quem versiona, sobre o que leu. Se não leu inteiro, diz que não leu |
- **A aprovação de PR ficou com uma pessoa só.** Foi por isso que as duas
  aprovações viraram 24 h de espera e justificativa, em 23/09
- **O que não está no repositório não existe para a banca.** Rascunho em pasta
  local não entra no histórico, e o histórico é a prova do processo

## O que cada um faz

### Davi — líder, backend e redação constitutiva

| Semana | Entregável |
|---|---|
| S5 | Metodologia (caneta) — ✅ **escrita em 28/09**; 2 das 4 lacunas fecharam em 14/10 · arquitetura v2 ✅ · D-12, D-13, D-14, D-17 e D-18 fechadas no #74; **D-15, D-16 e D-19 seguem abertas** |
| S6 | Schema, migrações, carga e ingestão |
| S7 | C0 (regras fixas, sem parâmetro aprendido) e motor D1 |
| S8 | D2, D3 e a integração |
| S11 | Execução dos cenários |
| S12 | Tabela de ablação, junto do Filipe |
| S14 | Conclusão (caneta) |
| Contínuo | Versionar o trabalho dos outros dois · prazos · orientador |

### Yasmin — cybersecurity

| Semana | Entregável |
|---|---|
| S5 | **Cenários**: pontuais, de contexto, longitudinais e de escalada legítima (D-06 e D-16) · desenho **sem ver as fórmulas** |
| S5 | Referencial teórico — ✅ **entregue em 28/09**. Falta confirmar as 13 fontes na fonte e decidir se a usabilidade aplicada à segurança entra na seção |
| S7 | Regras e pesos preliminares da C0 e da D1 |
| S8 | Validação do comportamento da D2 e da D3 contra os cenários |
| S11 | Execução dos cenários — é a dona do desenho |
| S13 | Interpretação dos resultados · LGPD e ISO 27001 nas limitações |

### Filipe — dados e dashboard

| Semana | Entregável |
|---|---|
| S6 | **Gerador de eventos** — personas, calendário, rotina, ruído legítimo. É a peça de maior superfície da especificação |
| S9 | Dashboard Streamlit, com risco decomponível por dimensão |
| S10 | Isolation Forest — opcional, e é a folga do cronograma |
| S12 | Métricas, tabelas e gráficos · Wilcoxon pareado |
| S13 | Resultados e discussão (caneta) |

## Marcos e caminho crítico

<!-- QUADRO:inicio marcos -->
<!-- Bloco gerado por scripts/quadro.py a partir de quadro.toml. Editar aqui nao adianta: a proxima execucao reescreve. -->

| Marco | Data | O que fecha | Por que é marco | Situação |
|---|---|---|---|---|
| **M1** Introdução | **24/09** | Problema, pergunta, objetivos, delimitação | Era a Tarefa 02 do professor. Os seis blocos de complementação foram preenchidos fora do repositório e sincronizados em 13/10; falta conferir a extensão contra o teto de 2 páginas | ✅ Fechado em parte |
| **M2** Metodologia congelada | **01/10** | Cenários, métricas, quatro configurações, atributos | Congela o que será medido antes de existir código a defender. **Fechou com atraso, em 12/11/2026**, quando a última das quatro lacunas caiu — e o atraso é o fato: a metodologia congelou depois de o código existir, não antes | ✅ Fechado |
| **M3** Modelo executável | **22/10** | C0 a C3 rodando sobre o mesmo gerador | Última data em que uma dimensão pode ser cortada sem comprometer a comparação. **Fechou em 12/11/2026**, com as quatro configurações sobre dez sementes do mesmo gerador — vinte dias depois da data | ✅ Fechado |
| **M4** Tabela de ablação | **19/11** | Números finais das quatro configurações | A partir daqui o trabalho é escrita. Nenhuma alteração de código é aceita. **Fechou em 12/11/2026**, antes da data: as quatro configurações sobre dez sementes, com Wilcoxon pareado, nas tabelas da seção 4 | ✅ Fechado |
| **M5** Entrega | **10/12** | Artigo diagramado e submetido | — | ⏳ Vence em 7 dias |
<!-- QUADRO:fim marcos -->

**Caminho crítico:** M2 → S6 (gerador com histórico de um ano) → S8 (D3) → S11 (execução) → S12 (tabela) → M4.

Um atraso em qualquer desses pontos atrasa a resposta à pergunta de pesquisa.
Dashboard, Isolation Forest e referencial teórico correm em paralelo e têm folga.

## O que está em risco, e o que fazer

| Risco | Onde aperta | Mitigação |
|---|---|---|
| **A M2 não fechou no prazo de 01/10**, e segue aberta | Das 12 decisões então abertas restam **6 abertas e 3 a confirmar**. As que travam são a D-15, a D-16 e a D-19 | Cinco fecharam no #74 contra o código que as impõe. O que falta não é decisão de código: é o número a priori da D-15 e os cenários nomeados |
| **Gerador sem parâmetros** | 25 definições abertas na especificação do gerador — personas, matriz cargo × sistema, faixas de rede | As **25 perguntas abertas** da [especificação](banco-simulado.md), que entrou pelo PR #43, precisam de resposta antes da S6 |
| **O código não está na `main`** | Os quatro motores estão prontos na fila dos PRs #65 a #70, e o gerador da S6 não começou: sem ele o motor roda contra fixture | A S10 é o único corte disponível: o Isolation Forest é opcional por definição |
| **Referencial fora do repositório** | ✅ **Resolvido em 28/09** — o texto entrou pelo insumo da Yasmin | Resta o levantamento v1, de 17 fontes, que continua fora |

> **A S10 é a folga do cronograma.** Se a S6, a S7 ou a S8 estourarem, o
> Isolation Forest sai e a semana é reaproveitada. Foi declarado opcional desde o
> começo, na decisão **D-10**, justamente para isso.

## Estrutura do artigo

Cinco seções, conforme o escopo definido pelo professor:

1. Introdução
2. Referencial Teórico
3. Metodologia
4. Resultados e Discussões
5. Conclusão

O [formato do artigo](formato-do-artigo.md) — o template do professor, com as
referências em ABNT — define o resto: de 8 a 12 páginas e títulos de seção
alinhados à esquerda, em negrito e numerados em algarismos arábicos.

> **Duas coisas que esta frase dizia e deixaram de valer.** Os títulos **não**
> vão em maiúsculas: o template pede *"left-aligned and bolded in Times New
> Roman, size 10"*, e a caixa alta saiu do montador em 12/11/2026. E o **bloco
> em inglês depois das referências** foi dispensado pelo orientador em 12/11,
> confirmado pelo Davi em 17/11.

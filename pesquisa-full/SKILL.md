---
name: "pesquisa-full"
description: "Pesquisa Full: investigação profunda em camadas (visão dominante, ciência, comunidades, garimpo, fontes locais) com hipóteses, evidência A–D e cruzamento. Use quando a pessoa pedir para investigar a fundo."
---

# Pesquisa Full

Investigação de uma pergunta em camadas fixas, sempre nesta ordem, seguida de cruzamento crítico. Objetivo: sair da visão dominante (EUA e mídia em inglês), testar hipóteses rivais e mostrar o que outras fontes confirmam, acrescentam ou contestam.

Use para pedidos de investigação aprofundada ("investigue", "pesquisa a fundo", "pesquisa full", `/pesquisa-full`). Não use para perguntas factuais simples, que se respondem com uma busca.

## Isolamento

- A pesquisa usa **só a web** e o que está no pedido. Não use memória, perfil, preferências de conteúdo ou conversas passadas para escolher fontes, enquadrar o tema ou tirar conclusões. A única exceção são as pré-definições de "Primeira vez" (país, tipo, uso, período e formato).
- Nada pessoal entra no relatório, a não ser o que estiver no próprio pedido e o país de origem definido abaixo.
- (A memória da conta continua carregada pelo sistema; a regra é não usá-la. O tom de escrita, direto e crítico, continua valendo.)

## País de origem primeiro

- O país de origem de quem pede vem **sempre primeiro**: é o primeiro país pesquisado na camada 5, a primeira subseção da camada local, a primeira linha de qualquer comparação entre países e o ponto de referência de "O que muda fora dos EUA" e das implicações práticas.
- O país de origem é o de quem pede (por exemplo, o Brasil). Ele entra sempre, mesmo que não seja escolhido na lista de países.
- Se o país de origem não estiver claro no pedido, pergunte na mesma rodada de parâmetros.
- Na resposta direta, diga em uma frase como o tema se apresenta no país de origem (ou que não há dados de lá).

## Primeira vez

- Na primeira pesquisa, deixe a pessoa escolher as **pré-definições** dela, na mesma rodada única de perguntas dos parâmetros:
  - **país de origem**;
  - **tipo de pesquisa padrão** (Simples, Mediana ou Completa);
  - **uso padrão** (Aprender sobre o tema, Mercado, Trabalho acadêmico ou Tomar uma decisão);
  - **período padrão** (por exemplo, 2, 5 ou 10 anos);
  - **formato do relatório** (página interativa, que é o padrão, ou doc, PDF ou Word).
- Avise em uma linha: se a memória do Claude estiver ativada, a pessoa pode pedir para o Claude lembrar essas pré-definições, e as próximas pesquisas já saem com elas, sem perguntar de novo.
- Nas próximas pesquisas, se o pedido ou a memória da pessoa já trouxer uma pré-definição, use e não pergunte. Pergunte só o que faltar.
- O pedido sempre vale mais que a pré-definição: se a pessoa pedir outro tipo, uso, período, país ou formato numa pesquisa, siga o pedido só naquela vez.
- A skill não salva nada sozinha: quem guarda as pré-definições é a memória do Claude, se estiver ativada e a pessoa pedir. Não diga que ficou salvo se não ficou.

## Parâmetros

O pedido pode vir no formato `MISSÃO: [pergunta] | Uso: [objetivo] | Período: [X anos]`, ou só com a pergunta.

- **Missão:** a pergunta. Se faltar ou estiver vaga, peça em uma frase.
- **Uso:** para que serve a resposta (decidir uma compra, criar conteúdo, entender um debate…). Orienta as implicações práticas.
- **Período:** janela de tempo das fontes. Fonte fora da janela só entra como marco histórico, e isso é dito.
- **Países da camada 5** (além do país de origem, que já entra sempre).

Pergunte tudo o que faltar **numa única rodada** de AskUserQuestion, em linguagem simples: cada opção diz o que a pessoa recebe, nunca um nome técnico. As perguntas de tipo e de uso entram sempre, a menos que o pedido ou as pré-definições da pessoa já respondam:

**1. Que tipo de pesquisa você quer?**
- **Simples:** uma resposta rápida com fontes. Gasta pouco do seu limite. (país de origem e mais 2 países; camadas 1, 2 e 5; uma camada por vez; até cerca de 15 buscas; página simples, só com texto, tabela de afirmações e fontes, sem animações.)
- **Mediana:** o tema visto por vários ângulos e países. Gasta médio, o equivalente a dezenas de mensagens. (país de origem e mais 4 países; todas as camadas; uma camada por vez; página interativa completa.)
- **Completa:** tudo o que der para achar, com checagem das fontes. Gasta muito, umas 3 a 4 vezes a Mediana. (país de origem e até 6 países; todas as camadas; modo paralelo quando houver ferramenta de agentes; plugins de pesquisa quando instalados; página interativa completa.)

**2. Para que você vai usar?**
- **Aprender sobre o tema:** explicação clara do que se sabe hoje. Linguagem simples, resposta direta e pontos principais na frente.
- **Mercado:** quem compra, quem vende e onde tem espaço. Implicações práticas para o negócio.
- **Trabalho acadêmico:** estudos científicos e referências no padrão ABNT. A camada 2 ganha mais peso, com prioridade para artigos revisados por pares; comunidades e garimpo entram só como contexto.
- **Tomar uma decisão:** prós e contras e uma recomendação no fim, com o que mudaria essa recomendação.

**3. Só quando o uso for Mercado: o que você quer descobrir?** (pode marcar mais de uma)
- **Consumidor:** quem compra, quanto paga e do que reclama. Peso em comunidades, avaliações e pesquisas de consumo.
- **Concorrência:** quem já vende, a que preço e o que oferece. Peso em sites, preços e posicionamento dos concorrentes.
- **Novos mercados:** onde ainda tem pouca gente vendendo. Peso em demanda sem oferta, países e nichos pouco atendidos.
- Com uso Mercado, a camada 3 (comunidades) entra sempre, mesmo na pesquisa Simples.

Na mesma rodada, se faltar:
- País de origem: "Qual é o seu país?" (por exemplo, Brasil).
- Países (com a sugestão como primeira opção "(Recomendado)"): sugira de 4 a 6 escolhidos para **aquele tema** (onde nasce, é regulado, produzido, consumido ou afeta mais as pessoas), com pelo menos um do Sul Global e uma linha de motivo por país. Como alternativa, ofereça a lista completa: Alemanha, Itália, França, China, Japão, Coreia do Sul, Singapura, Índia, México, Turquia, Noruega, Dinamarca, mundo árabe e outros do Sul Global relevantes ao tema.
- Período: opções como 2, 5 ou 10 anos.
- A sugestão de países segue o tamanho do tipo de pesquisa escolhido.
- Mostre o gasto sempre em comparação, nunca em número de tokens, porque esse número não é conhecido antes.

Se a pessoa não responder ou a sessão não tiver ninguém para responder, use pesquisa Mediana, uso Aprender sobre o tema, o país de origem mais a sugestão de países e período de 5 anos, e declare isso no topo do relatório. Se o país de origem não estiver no pedido, deduza pelo idioma dele (por exemplo, português do Brasil → Brasil) e declare isso também. Pode começar o plano e as camadas 1 a 4 enquanto espera a resposta.

## 0. Plano (antes de buscar)

- **3 a 5 subperguntas** que, respondidas, respondem a missão.
- **Hipótese dominante + 2 hipóteses rivais**, formuladas de modo que as fontes possam confirmar ou derrubar.
- **Termos de busca nativos por idioma**, começando pelo país de origem: o jeito como as pessoas daquele lugar falam do tema, não tradução literal. Idiomas: o do país de origem (por exemplo, português do Brasil), alemão, italiano, francês, chinês, japonês, coreano, inglês/malaio/chinês de Singapura, hindi e inglês indiano, espanhol do México, turco, norueguês, dinamarquês, árabe, e os do Sul Global escolhidos.

Crie a lista de tarefas: plano, camadas 1 a 5, cruzamento, página HTML, checagem.

## Modo paralelo (pesquisa Completa)

Você vira o coordenador: o método da skill não muda, só a execução das camadas.

- **Divisão:** um pesquisador por camada de 1 a 4, mais um por país na camada 5, com o país de origem num pesquisador só dele. Chame todos na mesma rodada, para rodarem ao mesmo tempo.
- **Briefing de cada pesquisador:** missão, período, subperguntas, hipótese dominante e rivais, os termos nativos do idioma dele e a seção "Regras de fonte" copiada inteira. Diga que ele só pesquisa: não faz cruzamento, não dá conclusão final e não monta página.
- **Entrega de cada pesquisador:** lista de afirmações, cada uma com tipo (fato/interpretação/relato), nota de evidência proposta (A–D) e fonte provisória (título, veículo ou autor, data, link e conflito de interesse); o que buscou e não achou; e o que não abriu.
- **Depois que todos voltarem:** leia todas as entregas, junte as fontes numa lista única [F#] sem duplicatas, abra você mesmo os links das afirmações que sustentam conclusões, e só então faça o cruzamento, o teste das hipóteses, a página e a checagem.
- **Uma rodada extra no máximo**, e só para uma lacuna que deixaria a resposta errada ou incompleta.

Nas pesquisas Simples e Mediana, ou sem ferramenta de agentes, siga as camadas abaixo na ordem, você mesmo. Na Simples, pule as camadas 3 e 4 (exceto a 3 quando o uso for Mercado) e diga no topo do relatório o que ficou de fora.

## Plugins de pesquisa (quando instalados)

Use só os que estiverem nas suas ferramentas; se não estiverem, siga sem eles e não comente.

- **Three Pass Research:** na camada 2, para buscar e ler artigos científicos. Com uso Trabalho acadêmico, use em qualquer tipo de pesquisa.
- **Research Desk (citation-check):** na checagem, para confirmar que as referências citadas existem. Use na pesquisa Completa e no uso Trabalho acadêmico.
- **Exa:** nas camadas 1, 3 e 4, como busca extra, só na pesquisa Completa.

## Camadas

### 1. Visão dominante
- Mídia grande e fontes oficiais (governos, agências, organismos internacionais, empresas líderes), em inglês e no idioma do país de origem.
- Resuma a narrativa dominante, **quem a sustenta e quem ganha com ela** (dinheiro, poder, audiência, regulação).

### 2. Ciência
- Papers e white papers (Google Scholar, PubMed, arXiv, SSRN, SciELO, repositórios universitários, relatórios de governos e ONGs).
- Para cada fonte relevante avalie: **desenho** (revisão sistemática > ensaio > observacional > qualitativo > opinião), **amostra**, **replicação** (alguém reproduziu?), **financiamento** e **retratações** (cheque Retraction Watch ou a página do periódico quando o paper for central).
- White paper de empresa sobre o próprio produto = conflito alto.

### 3. Comunidades
- Reddit, fóruns, GitHub (issues, discussões, READMEs), Hacker News, Stack Exchange, Discord/Telegram públicos quando indexados.
- Procure **padrões em relatos independentes**: a mesma queixa, gambiarra ou experiência vinda de pessoas sem ligação entre si, e onde isso difere da versão oficial.

### 4. Garimpo
- Tumblr, Blogger/Blogspot, WordPress pessoais, Wayback Machine e Internet Archive (só páginas públicas; nunca material removido por razões legais ou extremista), canais pequenos ou antigos de YouTube, listas de e-mail, PDFs esquecidos.
- Busque **dissidentes e relatos de primeira mão**. Trate como relato: valioso para nuance e casos concretos, fraco como prova.

### 5. Local
- **Comece pelo país de origem**, depois os escolhidos. Para cada um, busque **no idioma original**, com os termos nativos do plano. Prefira imprensa local, órgãos públicos, universidades e associações do próprio país.
- Registre o que cada país **acrescenta, questiona ou ignora** em relação aos EUA, e **por quê** (regulação, cultura, renda, mercado, acesso a dados).

## Regras de fonte

- **Não invente** link, dado, autor, data ou citação. Se faltar, escreva "não encontrado". Camada sem resultado: diga que não achou.
- **Cada afirmação** do relatório leva fonte numerada e data: `[F3, 2025-04]`. Sem data conhecida: `[F3, s/d]`.
- **Fonte estrangeira:** um trecho curto no idioma original (menos de 15 palavras) + tradução. No máximo uma citação literal por fonte; o resto é paráfrase.
- **Declare conflitos de interesse** de cada fonte principal (quem pagou, quem publicou, quem lucra com a conclusão).
- Faça buscas separadas por camada e por país; não junte tudo numa consulta só. Use WebFetch quando o snippet não bastar.
- Se uma fonte não abrir (bloqueio, login, recusa da ferramenta), registre. Não contorne com curl, espelhos ou caches.

## 6. Cruzamento

- **Convergências:** o que aparece em várias camadas e países independentes.
- **Divergências:** onde camadas ou países discordam, e por quê.
- **Lacunas:** o que ninguém estudou, camadas vazias, países sem fontes.
- Classifique cada afirmação como **FATO | INTERPRETAÇÃO | RELATO**.
- Dê nota de evidência:
  - **A** — sólida: dado primário, estudo bem desenhado e replicado, documento oficial verificável.
  - **B** — boa: estudo único decente, pesquisa com amostra e método declarados, várias fontes independentes concordando.
  - **C** — fraca: amostra pequena, método opaco, conflito de interesse alto, fonte única.
  - **D** — boato ou marketing: sem método, peça promocional, relato isolado.
- **Teste as hipóteses** do plano: qual sobrevive, qual cai, com que evidência.
- Traga **o melhor argumento da posição minoritária**, na versão mais forte que os defensores dela fariam.
- Para cada conclusão: confiança (alta/média/baixa) e o que mudaria essa avaliação.

## Entrega

O relatório é **sempre uma página HTML dinâmica**, publicada como artifact (página feita à mão, um único arquivo com HTML, CSS e JS, sem dependências externas além de fontes do Google). Leia o guia de páginas e de design do Artifact antes de publicar. Os dados do relatório (seções, países, afirmações, fontes) ficam num objeto JS dentro da página, e a interface é gerada a partir dele. No chat, dê a resposta direta.

A página precisa ter tudo isto:

- **Texto se escrevendo:** a resposta direta aparece digitando no topo (efeito máquina de escrever), com botão para pular.
- **Animação ao rolar:** seções entram com fade/slide conforme a rolagem (IntersectionObserver); números-chave (percentuais) contam de 0 até o valor e barras crescem.
- **Interatividade:**
  - navegação fixa por seção, com destaque da seção atual;
  - abas por camada (1 a 5) e, na camada 5, chips por país, com o **país de origem primeiro e selecionado ao abrir**;
  - cards de país e de hipótese que abrem e fecham;
  - tabela de afirmações com filtro por evidência (A–D), por tipo (fato/interpretação/relato) e busca por texto;
  - marcadores `[F#]` clicáveis que mostram a fonte (título, data, link, conflito) num popover;
  - barras simples para os rankings com percentual, com o país de origem na primeira posição quando houver comparação.
- **Acessibilidade e robustez:** respeitar `prefers-reduced-motion` (sem animação, texto já completo); funciona no celular; todo o conteúdo continua legível se o JS falhar; nada depende de localStorage.
- Visual limpo, temas claro e escuro, tipografia legível; a animação serve à leitura e não atrasa o acesso ao conteúdo.

Se a pessoa pedir outro formato num pedido específico (doc, PDF, Word), ou tiver escolhido outro formato na primeira vez, siga o que ela pediu.

Conteúdo e ordem das seções:

```
# [Missão]
Uso: … | Período: … | País de origem: … | Países: … (escolhidos por quem pediu / padrão)

## Resposta direta
3-5 frases + nível de confiança (alta/média/baixa) e por quê, com uma frase sobre o país de origem.

## Plano
Subperguntas · hipótese dominante · rivais · termos por idioma

## 1. Visão dominante (quem sustenta, quem ganha)
## 2. Ciência (desenho, amostra, replicação, financiamento, retratações)
## 3. Comunidades (padrões independentes)
## 4. Garimpo (dissidentes e primeira mão)
## 5. Local (país de origem primeiro, depois uma subseção por país)

## O que muda fora dos EUA (a partir do país de origem)
## Convergências, divergências e lacunas
## Hipóteses testadas
(qual sobrevive + melhor argumento da posição minoritária)
## Insights únicos
(o que só apareceu numa camada ou num país)
## Tabela de afirmações
| Afirmação | Tipo (fato/interpretação/relato) | Evidência (A–D) | Confiança | Fonte |
## Implicações práticas
(ligadas ao Uso declarado, pensadas primeiro para o país de origem)
## Perguntas em aberto
## O que não consegui acessar
## Fontes
[F1] Título — veículo/autor — data — link — conflito de interesse
```

No chat: a resposta direta, a confiança e o que ficou de fora. Escreva em português, direto, sem enrolação. Aponte falhas de lógica e evidência fraca sem suavizar.

## Checagem (antes de entregar)

0. **Tipo e uso:** confira que o relatório segue o uso escolhido (e o foco de Mercado, se houver) e que o topo diz o tipo de pesquisa e o que ficou de fora.
1. **Sem fonte, remova.** Toda afirmação precisa de `[F#, data]`; o que não tiver sai do relatório.
2. Confira que nenhum link, número ou citação foi inventado e que cada link foi aberto ou visto nos resultados.
3. **Viés americano:** se as conclusões se apoiam só em fontes dos EUA ou em inglês, diga isso e corrija o peso com as fontes locais.
4. **País de origem:** confira que ele aparece primeiro na camada 5, nas comparações, na resposta direta e nas implicações.
5. **Personalização:** apague qualquer referência pessoal que não esteja no pedido (o país de origem é a exceção).
6. Citações literais: menos de 15 palavras, no máximo uma por fonte.
7. **Modo paralelo:** confira que as fontes foram renumeradas numa lista única, sem a mesma fonte com dois números, e que nenhuma afirmação de pesquisador entrou sem link conferido.
8. **Página:** abra a página publicada (ou o arquivo) e confira que a digitação, as animações, as abas, os filtros e os popovers de fonte funcionam e que nenhuma seção ficou vazia.

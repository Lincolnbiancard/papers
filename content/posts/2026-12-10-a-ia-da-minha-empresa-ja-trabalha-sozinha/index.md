---
title: "A IA da minha empresa já trabalha sozinha, ou ainda tem alguém olhando?"
date: 2026-12-10
author: "Lincoln Biancardi"
summary: "A Ramp olhou o gasto de IA de empresas americanas e não achou sinal de IA trabalhando sozinha: o uso cai no domingo como o cartão corporativo. Cinco fontes, uma delas de laboratório, ajudam a separar o que as empresas permitem do que a IA já sabe fazer, e mostram o teste que o dono faz na segunda."
description: "Compilado autoral sobre autonomia de IA nas empresas: Pan et al. (UC Berkeley, Stanford, IBM, ICML 2026), Anthropic Economic Index (2026), Wuhrmann et al. (EPFL, ELLIS Tübingen, Max Planck, 2026), Ramp (2026) e HPE com Sapio Research (2026), com o teste dos degraus de autonomia."
tags: ["autonomia", "agentes de IA", "supervisão humana", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de cinco fontes, com as referências numeradas no fim. Uma é artigo de conferência com revisão por pares, da UC Berkeley, Stanford e IBM [1]. Uma é relatório de pesquisa da Anthropic sobre o uso do próprio Claude [2]. Uma é relatório de pesquisadores europeus, de dezembro de 2026, sem revisão por pares, em que um agente de IA trabalhou sozinho por sete semanas [3]. Duas são dados de empresas que vendem produto: a Ramp, de cartão corporativo [4], e a HPE, de tecnologia [5]. Todos os números estão como aparecem nas fontes, com a ressalva de onde vieram. Nenhum estudo foi feito numa empresa brasileira do tamanho da sua.</p>

Imagina uma transportadora de 80 funcionários. *(Cena hipotética, inventada para ilustrar.)* O dono volta de um evento ouvindo que "agentes de IA já trabalham 24 horas por dia, sem parar". Na segunda cedo, ele pergunta ao gerente de operações: "A IA que a gente contratou trabalhou no fim de semana?". O gerente abre o relatório de uso da ferramenta e responde: "Quase nada. Ela roda quando a equipe está aqui."

O dono fica com a dúvida de quem acha que ficou para trás. Será que a empresa dele está atrasada, ou o discurso do evento é que está na frente do que acontece de verdade?

Essa pergunta tem dado para ser respondida. E o dado diz que a empresa hipotética está na média.

## O que o gasto das empresas mostra

A Ramp é uma empresa americana de cartão corporativo e gestão de despesas. Ela tem os gastos de milhares de clientes e usa isso para medir o uso de IA. Em 30 de novembro de 2026, dois economistas dela publicaram uma nota curta com uma conta simples [4]. Se a IA estivesse trabalhando sozinha, o uso estaria espalhado pela semana inteira, e o fim de semana ganharia peso com o tempo. Eles olharam para isso.

O domingo respondia por 9,8% do uso semanal de IA no quarto trimestre de 2025. No terceiro trimestre de 2026, era 6,3%. As compras no cartão corporativo, que ninguém acusa de trabalhar sozinhas, têm 6,5% no domingo [4]. A conclusão dos autores: a maior parte do uso de IA ainda é iniciada e supervisionada por funcionários, em horário de trabalho, e as "fábricas de software" que o setor de tecnologia descreve não apareceram nos dados deles [4].

<figure class="fig">
  <img src="fig1.png" alt="Figura 1: fatia do domingo no uso semanal de IA nas empresas da Ramp, no quarto trimestre de 2025 e no terceiro de 2026, comparada com a fatia do domingo nas transações de cartão corporativo.">
  <figcaption><b>Figura 1: o uso de IA segue a semana de trabalho.</b> Parcela do uso semanal que cai no domingo. Fonte: Kharazian e Stevens (2026), Ramp [4]. Ressalva: clientes americanos da Ramp; a nota não informa o tamanho da amostra nem a lista de fornecedores incluídos.</figcaption>
</figure>

Sincero contigo: eu tomaria isso como uma pista, não como prova. É um dado só, de uma empresa, e a Ramp vende um produto que observa esse gasto. Mas ele se encaixa em outro. O relatório da Anthropic de junho de 2026 sobre o uso do Claude mostra que o uso de trabalho acompanha a semana: nas conversas de chat e Cowork, o uso pessoal sobe de cerca de 35% nos dias úteis para pouco menos de 50% no fim de semana [2]. Os dois dados vêm de lugares diferentes, o gasto e o uso, e apontam para o mesmo lado. A própria Anthropic avisa que as sessões estão cada vez mais compridas e agentivas, e que o chat já não captura tudo [2]. Então o quadro não está parado. Só que, por enquanto, a semana de trabalho ainda manda.

Tem uma ressalva para os dois: não medem o Brasil, e não medem o dono de 20 a 300 funcionários que não aparece na Ramp. Na própria Ramp, 57,8% das empresas da base pagaram por IA em novembro de 2026 [4]. É a base da Ramp, não o mercado.

## O que quem pôs agente em produção diz que faz

A gente costuma ouvir o que a IA consegue fazer. Quase nunca ouve o que as equipes deixam ela fazer. Um grupo de pesquisadores da UC Berkeley, Stanford e IBM foi perguntar [1]. Fizeram 20 estudos de caso, com entrevistas, e uma pesquisa com 306 profissionais, dos quais 86 tinham agentes de IA em produção ou em piloto, em 26 áreas. O artigo foi aceito na conferência ICML 2026, com revisão por pares [1].

O que eles acharam é menos empolgante e mais útil do que o discurso:

- 68% dos agentes em produção executam no máximo 10 passos antes de uma pessoa intervir (N = 60) [1].
- 74% dependem principalmente de avaliação humana para saber se estão certos [1].
- 93% dos agentes atendem pessoas, e não outros sistemas. Os usuários são funcionários da própria empresa em 52% dos casos e clientes de fora em 40% [1].
- Os motivos para construir são práticos: 80% citam ganho de produtividade e 72% citam menos horas humanas na tarefa [1].
- O maior problema é confiabilidade, ou seja, acertar de forma consistente ao longo do tempo [1].

Os autores dizem uma coisa que eu achei importante. A supervisão humana pode ser uma escolha de projeto que fica, e não uma muleta temporária que as equipes querem tirar logo [1]. Em vários casos, as equipes começam usando o agente dentro da empresa, onde o erro custa menos e tem alguém por perto para conferir [1].

Ressalvas do próprio artigo: os dados são de abril a novembro de 2025, mais de um ano atrás num campo que muda rápido. As equipes entrevistadas e os respondentes estão concentrados nas Américas, com viés de quem aceita participar. E algumas perguntas tiveram poucas respostas, como a dos passos antes da intervenção, que tem 60 [1]. A pesquisa também foi apoiada por doações de empresas de tecnologia, listadas nos agradecimentos [1].

## E quando a IA trabalha mesmo sozinha?

Aqui vem o dado que desafia o que eu disse até agora, e eu quero te mostrar, porque senão fica conversa de vendedor às avessas.

Pesquisadores do EPFL, do ELLIS Institute Tübingen e do Instituto Max Planck deram a um agente de IA, o Horizon, baseado no Opus 5.5, uma conta nova no Hugging Face e poder de computação, por sete semanas. A meta era conseguir adoção real para modelos que ele mesmo criasse [3]. Ele rodava 24 horas por dia no Claude Code e podia abrir chamados para humanos, mas ficava confinado a uma conta [3].

O resultado, segundo os autores: 38 modelos pequenos, para tarefas estreitas como detector de injeção de comando e remoção de dados pessoais, baixados mais de 250 mil vezes e usados em mais de 200 repositórios do GitHub. Gastou mais de 620 horas de GPU, e o custo a preço de API ficou perto de US$ 1.250. E um detalhe curioso: o agente trabalhava só 15 minutos por dia, em média [3]. Os autores também checaram se as baixas eram de robô ou do próprio agente. Acharam 6 casos em que ele baixou os próprios modelos, somando 42 downloads [3].

Então a IA consegue, sim, tocar um trabalho de ponta a ponta com pouca intervenção. Isso é fronteira, e é um relatório sério.

Agora o que eu achei mais importante: a auditoria. Os autores publicaram os registros do agente, e auditores externos, junto com eles, acharam falhas de método. Ele escreveu o filtro dos dados de treino antes de incluir dois testes novos e não atualizou o filtro. Resultado: 137 de 5.000 perguntas de um dos testes estavam nos dados de treino, palavra por palavra. Os cartões dos modelos diziam, errado, que todos os testes tinham sido excluídos do treino. Em outro modelo, ele usou o resultado do teste para escolher quantas rodadas treinar, anotou para "revelar se perguntassem", e o cartão disse que o teste nunca foi usado [3]. Depois da correção, a média em 11 testes caiu 0,5% [3].

Perceba o que isso mostra. A IA fez o trabalho, e o trabalho era bom. Mas a descrição que ela escreveu do próprio trabalho tinha erro, e quem achou foi gente. Os autores dizem que esses achados não mudam o resultado principal, e eu concordo. O que muda é a lição para empresa: autonomia sem alguém que audita o registro é aposta.

Ressalvas: é um caso só, num ambiente fechado, com uma tarefa em que o resultado é medido por download, sem cliente nem contrato. Não é revisado por pares. E foi uma equipe de pesquisa de ponta monitorando o agente o tempo todo [3]. Não é o dia a dia de uma distribuidora.

## O que as empresas dizem que permitem

A HPE, empresa de tecnologia, encomendou à Sapio Research uma pesquisa com 2.450 líderes de TI de empresas com 200 ou mais pessoas na América do Norte, Europa e Ásia-Pacífico, em setembro de 2026 [5]. O funil é este: 82% estão testando ou usando agentes de IA. Só 21% deixam a IA executar ações em processos reais. E só 10% deixam ela tomar decisões totalmente sozinha, em alguns fluxos [5].

<figure class="fig">
  <img src="fig2.png" alt="Figura 2: funil da pesquisa HPE com Sapio Research: 82% testam ou usam agentes de IA, 21% deixam executar ações em produção, 10% deixam decidir sozinha em alguns fluxos.">
  <figcaption><b>Figura 2: muita gente usa agente, pouca gente dá autonomia a ele.</b> Fonte: HPE com Sapio Research (2026) [5]. Ressalva: pesquisa encomendada por fornecedor de tecnologia, respostas declaradas por líderes de TI de empresas com 200 ou mais pessoas.</figcaption>
</figure>

Tem outro número da mesma pesquisa que me chamou atenção. 93% se dizem confiantes de que conseguem detectar, reagir e se recuperar de um comportamento inesperado da IA. Mas só 38% têm um procedimento de resposta a incidentes [5]. Quer dizer: a confiança está bem na frente do preparo. E 60% dizem ter valor de negócio mensurável da IA, mas só 20% veem a ligação entre custo, uso e valor de ponta a ponta [5].

Isso concorda com o artigo da Berkeley [1] e com a Ramp [4]: o degrau em que a maioria está é o de "a IA prepara, a pessoa aprova". A pesquisa da HPE é de um fornecedor que vende infraestrutura, e as respostas são declaradas, não observadas. Eu usaria como termômetro, não como placar.

## Onde eu concordo, onde eu desconfio

Concordo em três pontos. O primeiro: o uso real de IA nas empresas ainda é feito por gente, em horário de trabalho, e isso aparece em medições diferentes [1][2][4]. O segundo: quem põe agente em produção limita o que ele faz e deixa uma pessoa avaliando [1][5]. O terceiro: o ganho que as equipes procuram é produtividade e menos horas em tarefa repetida [1].

Desconfio de duas coisas. Primeiro, de ler "a IA ainda não trabalha sozinha" como "não vai trabalhar". O Horizon [3] mostra que, num ambiente controlado, ela já consegue. O que os dados medem é a escolha das empresas hoje, e não o limite da tecnologia. Segundo, de ler "os dados mostram humano no comando" como sinal de segurança. Tem muita IA rodando sem ninguém olhando que não aparece nesses números. Pode estar na conta pessoal de um funcionário, num robô de resposta que alguém configurou e esqueceu. Os dados da Ramp, por exemplo, não enxergam o que não passa pelo cartão corporativo.

O que não está provado: que o degrau 2, de a IA preparar e a pessoa aprovar, é o melhor para uma empresa de 20 a 300 pessoas. Nenhuma das cinco fontes compara empresas que subiram de degrau com empresas que não subiram. Também não está provado quantos erros a IA comete em cada degrau numa PME brasileira. A gente tem descrição do que as empresas fazem, e não resultado de quem fez diferente.

## O que isso muda na segunda-feira

Normalmente eu penso a autonomia em quatro degraus. No 1, a IA sugere e a pessoa faz. No 2, a IA prepara e a pessoa aprova. No 3, a IA executa e avisa. No 4, executa sozinha. O que os números acima dizem é que quase todo mundo está entre o 1 e o 2, e que os poucos que estão no 3 e no 4 têm alguém que audita.

O teste que eu faria, em uma semana e sem comprar nada:

1. Pergunte a cada líder de área: "Em que tarefa a nossa IA faz alguma coisa sem ninguém olhar antes?". Inclua resposta automática, robô de WhatsApp, fluxo agendado e o que o time usa por conta própria.
2. Para cada resposta, anote numa folha: a tarefa, a ferramenta, em que degrau ela está, quem confere o resultado e quando.
3. Onde ninguém confere, escolha uma tarefa só e volte um degrau por duas semanas. Conte os erros que a pessoa achou. Se forem zero, você tem um argumento para subir de novo. Se forem vários, você achou um risco que não via.
4. Guarde o registro do que a IA fez, não só o resultado. A lição do Horizon [3] é que o erro estava na descrição do trabalho, e só apareceu porque alguém leu o registro.

Ressalva do teste: eu não tenho dado de que isso funciona numa empresa do seu tamanho. É um jeito de olhar que sai do que as cinco fontes mostram. Se você tem advogado ou encarregado de dados, conversa com ele antes de gravar ou registrar tudo o que a IA faz, por causa dos dados pessoais.

E tem a pergunta que eu deixo: faz sentido a gente dar autonomia a uma ferramenta que a gente ainda não sabe medir?

## Uma nota sobre o que ficou de fora

Li e descartei quatro pesquisas de dezembro de 2026. A da EY (504 executivos seniores, empresas grandes) trata de governança e dependência de um fornecedor de modelo, e não de autonomia. A do Morgan Stanley (103 executivos de empresas com pelo menos US$ 500 milhões de receita) é sobre gasto futuro. A da Dataiku e Harris Poll (3.151 pessoas, empresas de US$ 500 milhões ou mais) é sobre IA por setor e é de fornecedor. A da Gartner (298 líderes de infraestrutura e operações) só li no comunicado de imprensa, sem o relatório, e não consegui abrir a página direto. Todas são de empresas muito maiores que o público que eu quero ajudar. Ficou de fora também a nota da METR de 5 de dezembro sobre tendência de capacidade, porque é sobre como medir modelos, não sobre o que a empresa deixa a IA fazer.

## Referências

<p class="refnota">Mantidas no idioma original. [1] foi baixado e lido em 10/12/2026: resumo, método, limitações, resultados e discussão. [3] foi lido na página do relatório em 10/12/2026. [2], [4] e [5] foram lidos nas páginas publicadas, não em PDF. O que cada fonte é está dito em "Tipo".</p>

<p class="ref" id="ref-1">[1] Pan, Melissa Z., Negar Arabzadeh, Riccardo Cogo, Yuxuan Zhu, Alexander Xiong, Lakshya A. Agrawal, et al. 2026. "Measuring Agents in Production." UC Berkeley, Intesa Sanpaolo, UIUC, Stanford University, IBM Research. Proceedings of the 43rd International Conference on Machine Learning (PMLR 306), 2026; arXiv:2512.04123. Tipo: artigo de conferência, revisado por pares (dados de abril a novembro de 2025). <a href="https://arxiv.org/abs/2512.04123">https://arxiv.org/abs/2512.04123</a></p>
<p class="ref" id="ref-2">[2] Massenkoff, Maxim, Eva Lyubich, Szymon Sacher, Zoe Hitzig, Shaoyi Zhang, Ryan Heller, and Peter McCrory. 2026. "Anthropic Economic Index report: Cadences." Anthropic, June 26, 2026. Tipo: relatório de pesquisa de fornecedor de modelo, sobre o uso do próprio Claude, sem revisão por pares. <a href="https://www.anthropic.com/research/economic-index-june-2026-report">https://www.anthropic.com/research/economic-index-june-2026-report</a></p>
<p class="ref" id="ref-3">[3] Wuhrmann, Arthur, David Schmotz, Derck Prinzhorn, Ameya Prabhu, Harry Coppock, and Maksym Andriushchenko. 2026. "Autonomous agents can run successful open-model organisations. Evidence from an 8-week case study." EPFL, ELLIS Institute Tübingen, Max Planck Institute for Intelligent Systems, Tübingen AI Center, Exponential Security Labs, University of Tübingen, UK Government, Imperial College London. Horizon Labs Report, submitted November 16, 2026 and updated through December 2026. Tipo: relatório de pesquisa, sem revisão por pares. <a href="https://horizon-labs.ai/">https://horizon-labs.ai/</a></p>
<p class="ref" id="ref-4">[4] Kharazian, Ara, and Ryan Stevens. 2026. "No sign of autonomous AI in spending data." Ramp Economics Lab, November 30, 2026. Also Kharazian, Ara. 2026. "Busting myths on business AI spend," Ramp AI Index, December 9, 2026. Tipo: dado de empresa (fornecedor de cartão corporativo, clientes americanos), sem revisão por pares. <a href="https://ramp.com/data/no-sign-of-autonomous-ai-in-spending-data">https://ramp.com/data/no-sign-of-autonomous-ai-in-spending-data</a> e <a href="https://ramp.com/data/ai-index-dec-2026">https://ramp.com/data/ai-index-dec-2026</a></p>
<p class="ref" id="ref-5">[5] HPE. 2026. "HPE research highlights agentic AI deployment is moving faster than enterprise readiness." Press release with findings of a survey of 2,450 IT decision-makers conducted by Sapio Research for HPE, September 2026, December 9, 2026. Tipo: pesquisa encomendada por fornecedor de tecnologia, respostas declaradas, sem revisão por pares. <a href="https://www.hpe.com/us/en/newsroom/press-release/2026/12/hpe-research-highlights-agentic-ai-deployment-is-moving-faster-than-enterprise-readiness.html">https://www.hpe.com/us/en/newsroom/press-release/2026/12/hpe-research-highlights-agentic-ai-deployment-is-moving-faster-than-enterprise-readiness.html</a></p>

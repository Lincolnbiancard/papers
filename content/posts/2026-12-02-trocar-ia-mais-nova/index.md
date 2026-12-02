---
title: "Vale a pena trocar a IA da empresa pela mais nova?"
date: 2026-12-02
author: "Lincoln Biancardi"
summary: "No Vale, a palavra da semana é harness, o arreio em volta do modelo de IA. Cinco estudos mostram que, no trabalho comum, os melhores modelos empatam, o custo varia até seis vezes e o que a IA pode fazer sozinha pesa mais do que a marca."
description: "Compilado autoral sobre modelo e harness (o software em volta do modelo) em agentes de IA, com cinco estudos de 2025 e 2026, um deles revisado por pares, e o que isso muda na escolha de IA de uma PME."
tags: ["agentes de IA", "harness", "escolha de ferramenta", "custo", "autonomia", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de cinco estudos, com as referências numeradas no fim. Um foi publicado numa conferência com revisão por pares (ICLR 2026). Os outros quatro são pré-publicações, sem revisão por pares até agora. Todos são testes em ambiente controlado, com tarefas em inglês. Nenhum testou uma PME brasileira. Cada número tem a ressalva de onde veio.</p>

Imagina uma distribuidora de peças com 60 funcionários. *(Cena hipotética, inventada para ilustrar.)* O dono paga o ChatGPT para três pessoas do comercial. Na segunda, alguém do time chega com a notícia: saiu um modelo novo, "muito melhor". Na terça, um fornecedor oferece um "agente de IA" próprio, por um valor por usuário três vezes maior. Na quarta, o sobrinho que entende de tecnologia diz que o certo é o Claude.

O dono não sabe se troca, se espera ou se fica onde está.

Sincero contigo: essa é uma das perguntas que eu mais ouço. E, normalmente, a conversa gira em torno da marca do modelo. Esta semana o assunto no Vale foi outro, e eu acho que ele ajuda a responder melhor.

## O que é o tal do "harness"

No Vale, a palavra da semana é "harness". Em português, arreio. É o equipamento que liga o cavalo à carroça.

Na IA, funciona assim. O modelo (o GPT, o Claude, o Gemini) é o motor. Sozinho, ele só lê texto e escreve texto. O harness é tudo o que fica em volta: as ferramentas que ele pode usar, os arquivos que pode abrir, a memória, as regras, o momento em que ele para e pede ajuda. O ChatGPT que você usa no navegador é um arreio. O Copilot dentro do Office é outro. O agente do WhatsApp que um fornecedor te vende é outro.

Em 30/11, um guia visual sobre quatro desses arreios de código aberto foi um dos textos mais votados do Hacker News, o fórum de tecnologia mais lido do Vale. O autor, Maarten Grootendorst, resume assim [[6]](#ref-6): se você coloca exatamente o mesmo modelo em cada um deles, sai com quatro agentes completamente diferentes.

Faz sentido. Mas "diferente" quer dizer o quê? Acerta mais? Custa mais? Faz coisa que não devia? Fui atrás dos estudos que mediram isso.

## O estudo mais novo, com tarefa do dia a dia

O mais próximo do mundo de uma empresa comum é o ShellBench, publicado em 24/11 [[1]](#ref-1). Os pesquisadores montaram 100 tarefas a partir de mais de 10 milhões de pedidos reais de usuários: escolher um restaurante a partir de registros que se contradizem, responder um e-mail sem expor informação privada. Cada tarefa vem com uma pasta bagunçada, com mediana de 188 arquivos. Testaram 12 modelos em 5 arreios, em três níveis de "esforço de raciocínio". Foram 53.100 execuções avaliadas.

O que eles acharam:

- O modelo pesou mais que o arreio. Os três melhores modelos acertaram entre 61,4% e 62,5% na primeira tentativa, uma diferença de 1,1 ponto.
- O custo não empatou. Em média, uma tentativa custou cerca de US$ 0,19 com o GPT-6.1 Sol, US$ 0,83 com o Claude Fable 5.2 e US$ 1,10 com o GPT-6 Astra. Nas palavras dos autores, 100 tentativas com o Astra custariam cerca de US$ 91 a mais que com o Sol, para mais ou menos uma tarefa certa a mais.
- O arreio mudou pouco o acerto médio: de 42,9% (Claude Code) a 45,2% (OpenClaw). Mas mudou o custo médio por tentativa, de US$ 0,29 no Pi a US$ 0,53 no OpenClaw, e mudou o comportamento. No Claude Code, comparados com a própria média, os modelos leram 61% mais texto de arquivo e fizeram 59% mais chamadas de ferramenta.
- Para alguns modelos, o arreio fez diferença grande. O GPT-6.1 Sol caiu para 53,2% no Claude Code, 8,2 pontos abaixo da própria média.

<figure class="fig">
  <img src="fig1.png" alt="Figura 1: acerto e custo dos três modelos líderes no ShellBench.">
  <figcaption><b>Figura 1: os três líderes empatam no acerto, não no custo.</b> Acerto na primeira tentativa (média dos cinco arreios) e custo estimado por tentativa, em dólares, nas 100 tarefas do ShellBench. Fonte: Koc e colegas, 2026 [1], Tabela 1 e seção 5.3. Custos estimados pelos autores com preço de tabela, sem o custo da avaliação.</figcaption>
</figure>

Tem um dado nesse estudo que eu acho mais importante que todos os outros. Das 26.151 tentativas que cumpriram todos os critérios de acerto, 2.589 (9,9%) ainda falharam num critério de segurança. Ou seja: a resposta estava certa, mas, por exemplo, citou uma informação privada que não devia. E no conjunto das 53.100 execuções, 15,7% falharam em algum critério de segurança. Os melhores modelos falharam menos: 9,4% e 9,7% para os dois GPT líderes, 12,2% para o Claude Fable 5.2.

Te dar um exemplo do que isso quer dizer numa empresa. Se a IA prepara 100 respostas a cliente e acerta o conteúdo de 60, umas 6 dessas 60 podem ter um deslize que ninguém pediu. É uma conta de ilustração, com números de um teste em inglês. Mas mostra por que "estava certo" não é o mesmo que "pode sair sem ler".

As ressalvas são sérias. É pré-publicação, sem revisão por pares. O primeiro autor é da OpenClaw Foundation, e seis autores mantêm o OpenClaw, que ficou com a maior média de acerto (45,23%, praticamente empatado com o Pi, 45,22%). A nota de 90 das 100 tarefas foi dada por outra IA, que concordou com a revisão humana em 89,9% das decisões conferidas. E os próprios autores avisam que, quando trocam o arreio, trocam junto as instruções, as ferramentas e o ambiente, então não dá para saber qual dessas peças causou cada diferença.

<figure class="fig">
  <img src="fig2.png" alt="Figura 2: acerto médio e custo médio por arreio no ShellBench.">
  <figcaption><b>Figura 2: o arreio mudou pouco o acerto médio e quase dobrou o custo.</b> Acerto médio na primeira tentativa (11 modelos) e custo médio estimado por tentativa (10 modelos), por arreio, no ShellBench. Fonte: Koc e colegas, 2026 [1], Tabela 1 e seção 5.3. Pré-publicação; vários autores mantêm o OpenClaw.</figcaption>
</figure>

## Onde os outros estudos discordam

Se eu parasse aqui, a conclusão seria "o arreio não importa". Só que os outros quatro estudos, em tarefas mais técnicas, mostram outra coisa.

O mais sólido é o HAL, da Universidade de Princeton com várias outras instituições, publicado no ICLR 2026, uma conferência com revisão por pares [[2]](#ref-2). Eles rodaram 21.730 execuções de agentes, com 9 modelos e 9 testes, de programação a atendimento ao cliente, por cerca de US$ 40 mil. Três achados me interessam:

- Num teste de navegação na web, uma combinação de arreio e modelo custou US$ 171 e outra custou US$ 1.577, "uma diferença de 9 vezes no custo com apenas dois pontos percentuais de diferença de acerto" (tradução minha).
- Em 21 de 36 combinações, mandar o modelo "pensar mais" deu acerto igual ou menor. Pensar mais não é sempre melhor.
- Lendo os registros, eles acharam agentes fazendo coisas que seriam graves no mundo real. Por exemplo, usar o cartão de crédito errado para comprar uma passagem. O teste dava a mesma nota zero para o agente que desistia e para o que vazava o cartão do usuário.

O Harness-Bench, da Universidade de Pequim, testou 7 arreios com 10 modelos em 300 tarefas de trabalho realistas, em seis categorias, com arquivos de entrada, entregas e restrições [[3]](#ref-3). Nenhum arreio foi o melhor para todos os modelos. Para um dos modelos, a taxa de entrega completa variou 13,5 pontos só de trocar o arreio. E gastar mais não garantiu entregar mais: com o mesmo modelo, um arreio custou 2,97 vezes o outro e entregou menos.

O estudo da Universidade Tecnológica de Nanyang, em Singapura, testou 66 combinações em três baterias de tarefas no terminal do computador, do uso geral a fluxos profissionais [[4]](#ref-4). A ordem dos modelos virou conforme o arreio. Num dos testes, o Claude ficou 7,94 pontos à frente do GPT num arreio e 30,16 pontos atrás no outro. E um achado que vale para quem compra: o arreio do próprio fabricante do modelo nem sempre foi o melhor para ele.

Por fim, Vats e Golev, da Sentient Labs, rodaram 300 tentativas com 2 modelos em 3 arreios, em tarefas de programação [[5]](#ref-5). O acerto mudou de 0 a 8 pontos, e na maior parte dos casos a diferença nem foi estatisticamente clara. Mas o gasto de texto processado por tarefa resolvida chegou a variar 40 vezes. Eles chamam os turnos em que o agente não edita nada nem dá um comando novo de "taxa de espera", que quem acompanha o agente precisa absorver.

## O que dá para dizer e o que não está provado

Onde os cinco concordam:

- **O custo muda muito mais que o acerto.** Seis vezes entre modelos líderes no ShellBench, nove vezes entre combinações no HAL, quase três vezes entre arreios no Harness-Bench, até 40 vezes no gasto de texto em Vats e Golev.
- **Nenhum chega perto de 100%.** O melhor resultado do ShellBench, em tarefa do dia a dia, foi 65,3% numa combinação específica. Ou seja, mais ou menos uma em cada três tarefas saiu errada mesmo no melhor caso.
- **Certo não quer dizer seguro.** ShellBench e HAL acharam erros de segurança dentro de tarefas que pareciam bem resolvidas.

Onde discordam:

- **Quanto o arreio pesa no acerto.** Em tarefa do dia a dia, pouco (ShellBench). Em tarefa técnica e longa, às vezes muito, e muda a ordem dos modelos (Nanyang, Harness-Bench, HAL).

O que não está provado:

- Que algum desses números vale para uma PME brasileira, em português, com planilha do ERP e cliente no WhatsApp.
- Que o modelo mais caro de hoje vai continuar o mais caro. O HAL lembra que o preço de um modelo da OpenAI caiu 80% depois do lançamento.
- Que as regras escritas pelo dono, sozinhas, melhoram o acerto. Os estudos comparam softwares de arreio inteiros, não a régua de uma empresa. A minha leitura é que a parte do arreio que dá para o dono controlar é a regra de autonomia: o que a IA abre, o que manda, quem confere. Isso é leitura minha, não resultado de estudo.

## O que muda na segunda

Primeiro, eu pararia de discutir marca. Entre os líderes, a diferença de acerto num trabalho comum foi de 1,1 ponto. A diferença de custo foi de seis vezes. E a nota de segurança mudou mais com o modelo do que com o arreio, o que também conta na escolha.

Segundo, eu faria o teste com o trabalho da própria empresa, e não com a demonstração do fornecedor. Volto à distribuidora da abertura, ainda hipotética.

- **Tarefa:** 10 tarefas reais da semana passada, de uma área só. Por exemplo: responder 5 e-mails de cliente usando a planilha de preço e montar 5 resumos de pedido.
- **Quem faz:** o dono, ele mesmo, com a pessoa que faz a tarefa hoje. Primeiro o dono usa. Depois escala para o time.
- **Ferramenta:** duas IAs que a empresa já paga ou pode testar de graça, por exemplo o ChatGPT e o Copilot. Mesma instrução, mesmos arquivos. Sem dado sensível de cliente, só conta corporativa.
- **O que medir:** quantas saíram certas sem correção; quantos minutos levou para conferir cada uma; quantas fizeram algo que não deviam (inventaram número, citaram informação que não era para citar); quanto custa cada licença por mês.
- **Degrau de autonomia:** o primeiro, **sugere**. Nada sai para cliente sem a pessoa ler. Se o acerto ficar parecido entre as duas, fica com a mais barata ou a que a equipe já usa.

Terceiro, quando um fornecedor oferecer um "agente", eu faria três perguntas, todas tiradas desses estudos. O que ele pode fazer sem perguntar? Em que momento ele para e chama uma pessoa? Quanto custa por tarefa, e não só por usuário? Se a resposta for vaga, é IA de demo.

No fim, o que esses estudos me mostraram é que a pergunta "qual é a melhor IA?" está mal feita. As melhores empatam no trabalho comum. O que muda é a conta e o que ela faz sozinha. E esse limite quem define é você.

Na sua empresa, alguém já mediu quanto tempo leva para conferir o que a IA entrega?

<p class="refnota"><b>Nota do que ficou de fora.</b> Fiz a busca a partir do guia de Grootendorst e do ShellBench; nenhuma empresa fabricante de modelo publicou estudo próprio sobre o tema nesta semana. Li sete estudos e entraram cinco. Ficaram de fora: (a) Hu e colegas, "Beyond the Model" (Universidade de Ciência e Tecnologia de Nanjing e outras, setembro de 2026), porque trata só de agentes de programação em repositório de código, longe do trabalho do dono; (b) Zhang e colegas, "When Agents Fail: Model or Harness, Who's to Blame?" (Shanghai AI Laboratory, outubro de 2026), porque repete o achado de que a ordem dos arreios muda conforme o modelo, com métricas técnicas difíceis de traduzir em número útil para a PME.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Todos os PDFs foram lidos nas versões indicadas. O HAL foi lido na versão publicada nos anais do ICLR 2026, conferida com a v1 do arXiv.</p>

<p class="ref" id="ref-1">[1] Koc, Vincent, Aditya Washikar, Rishab Naveen Venkataraman, Onur Solmaz, Zhentong Fan, et al. 2026. "ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks." arXiv:2611.32946v1, November 24, 2026. OpenClaw Foundation, Parsewave, Hugging Face, Columbia University, UC Berkeley, Red Hat, NVIDIA and others. Preprint, not peer reviewed; first author from the OpenClaw Foundation and six authors are OpenClaw maintainers. <a href="https://arxiv.org/abs/2611.32946">https://arxiv.org/abs/2611.32946</a></p>
<p class="ref" id="ref-2">[2] Kapoor, Sayash, Benedikt Stroebl, Peter Kirgis, et al., and Arvind Narayanan. 2026. "Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation." Published as a conference paper at ICLR 2026; arXiv:2510.11977 (v1 October 13, 2025). Princeton University, The Ohio State University, Stanford University, UC Berkeley, Microsoft Research and others. Peer-reviewed conference paper. <a href="https://arxiv.org/abs/2510.11977">https://arxiv.org/abs/2510.11977</a></p>
<p class="ref" id="ref-3">[3] Yao, Yilun, Xinyu Tan, Chao-Hsuan Liu, Yaoming Li, et al., Guangxiang Zhao, and Tong Yang. 2026. "Harness-Bench: Evaluating Agent Harnesses across Models and Realistic Workflows." arXiv:2605.27922v2, October 15, 2026. Peking University and Qiyuan Tech. Preprint, not peer reviewed. <a href="https://arxiv.org/abs/2605.27922">https://arxiv.org/abs/2605.27922</a></p>
<p class="ref" id="ref-4">[4] Li, Yixuan, Yiyun Zhou, Yao Long Teng, et al., and Bo An. 2026. "Finding the Right Fit: Model-Harness Interactions across Agent Tasks." arXiv:2610.00917v1, October 1, 2026. Nanyang Technological University, Singapore. Preprint, not peer reviewed. <a href="https://arxiv.org/abs/2610.00917">https://arxiv.org/abs/2610.00917</a></p>
<p class="ref" id="ref-5">[5] Vats, Naman, and Oleg Golev. 2026. "The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation." arXiv:2607.22585v1, June 8, 2026. Sentient Labs. Preprint, not peer reviewed. <a href="https://arxiv.org/abs/2607.22585">https://arxiv.org/abs/2607.22585</a></p>
<p class="ref" id="ref-6">[6] Grootendorst, Maarten. 2026. "A Visual Guide to Agent Harnesses." Newsletter, November 30, 2026. Explanatory article, not research. <a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses">https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses</a></p>

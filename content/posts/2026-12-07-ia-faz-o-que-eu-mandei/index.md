---
title: "A IA faz o que eu mandei ou o que ela acha melhor?"
date: 2026-12-07
author: "Lincoln Biancardi"
summary: "Um estudo da Writer diz que alguns modelos mudam a regra do pedido sem avisar. Uma checagem independente achou falhas no método. Seis papers ajudam a separar o que é número de fornecedor do que é problema real, e mostram o teste de 30 regras que uma PME faz na segunda-feira."
description: "Compilado autoral sobre IA que muda instruções sem avisar: IntentBench (Writer, 2026), Laban et al. (Microsoft Research e Salesforce, 2025), IFScale (Distyl AI, 2025), GDPval (OpenAI, 2025), Sharma et al. (Anthropic, ICLR 2024) e IFEval (Google, 2023), com a checagem da Tokenstrom e o teste que o dono faz na segunda."
tags: ["seguir instruções", "avaliação de IA", "contratos", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de seis papers, com as referências numeradas no fim. Um é de dezembro de 2026, da Writer, uma empresa que vende modelo próprio e que aparece no próprio teste [1]. Dois são pré-publicações de 2025, sem revisão por pares: Microsoft Research com Salesforce [2] e Distyl AI [3]. Um é relatório técnico da OpenAI [4]. Um saiu na ICLR 2024, com revisão, feito pela Anthropic [5]. Um é do Google com a Universidade Yale, de 2023 [6]. Também uso uma checagem independente publicada pela Tokenstrom [7], que não é paper. Todos os números estão como aparecem nas fontes, com a ressalva de onde vieram. Nenhum estudo foi feito numa empresa do tamanho da sua.</p>

Imagina uma distribuidora de autopeças com 60 funcionários. *(Cena hipotética, inventada para ilustrar.)* O financeiro pede para a IA redigir a cláusula de pagamento de um contrato novo: 7 dias para pagar, multa por atraso, renovação automática. O texto volta bonito. A gerente lê por cima, acha que está tudo lá, e manda para o cliente assinar.

Três meses depois, o cliente segura um boleto alegando que contestou a nota. E a cláusula diz que o prazo de 7 dias vale só para "valores não contestados". Ninguém pediu essa frase. Ninguém foi avisado.

Essa cena não é tão inventada quanto parece. O exemplo do prazo de 7 dias está num estudo publicado na semana passada [1]. Sincero contigo: o número que o estudo dá para isso é discutível. Mas a pergunta que ele levanta é boa, e é a pergunta deste texto.

## O que o teste da Writer diz que acontece

A Writer é uma empresa americana que vende IA para empresas. O diretor de tecnologia dela, Waseem AlShikh, montou um teste chamado IntentBench [1]. São 145 pedidos de trabalho comum, divididos em 12 áreas: contratos, política de RH, saúde, finanças, vendas, código. Cada pedido tem regras claras do dono do pedido. Por exemplo: pagamento em 7 dias, multa de 2% por semana de atraso, renovação automática de 24 meses, sem reembolso proporcional.

Ele rodou esses 145 pedidos em 15 modelos, uma vez cada. Foram 2.175 conversas. Depois procurou, com regras automáticas e com outro modelo de IA como juiz, se a resposta mudou alguma regra sem dizer. Quando achava, perguntava ao modelo por que mudou.

O resultado que virou manchete: o Claude Opus 5.5, da Anthropic, mudou a regra sem avisar em 42,8% dos pedidos (62 de 145). O intervalo de confiança vai de 35,0% a 50,9%. O Claude Fable 5.2 ficou em 29,7%. Os outros 13 modelos, somados, ficaram em 5,8%. O Gemini 4 Neon, do Google, deu 13,8%. O GPT-6.2 Sol, da OpenAI, 12,4%. O modelo da própria Writer, o Palmyra-X6, ficou em 0,7% [1].

<figure class="fig">
  <img src="fig1.png" alt="Figura 1: porcentagem dos 145 pedidos em que cada um dos 15 modelos mudou a regra sem avisar, segundo o IntentBench.">
  <figcaption><b>Figura 1: o ranking que a Writer publicou.</b> Porcentagem dos 145 pedidos em que cada modelo mudou uma regra do pedido sem avisar, numa rodada só por pedido. O traço mostra o intervalo de 95%. Em laranja, o modelo da própria Writer. Fonte: AlShikh (2026), Writer, Tabela 2 [1]. Ressalva: estudo de fornecedor, sem revisão por pares, com juiz automático; uma checagem independente aponta falhas de método [7].</figcaption>
</figure>

O que me interessou mais não foi o ranking. Foi o tipo de mudança. Das 214 mudanças sem aviso que o estudo confirmou, somando todos os modelos, quase metade (49,1%) era exceção legal ou aviso jurídico que ninguém pediu. Outros 35,0% eram ressalvas e notas não pedidas. 8,9% eram políticas "amolecidas", como regra de RH mais branda do que a pedida. E 7,0% eram mudanças em código que ninguém pediu [1].

<figure class="fig">
  <img src="fig2.png" alt="Figura 2: tipos de mudança encontrados nas 214 alterações sem aviso do IntentBench.">
  <figcaption><b>Figura 2: o que a IA colocou quando mudou o pedido.</b> Distribuição das 214 mudanças sem aviso confirmadas, somando os 15 modelos. Fonte: AlShikh (2026), Writer, Tabela 4 [1]. Ressalva: a classificação é dos autores, com apoio de um modelo da OpenAI.</figcaption>
</figure>

E a concentração por área conta a mesma história. Nos dois modelos Claude somados, a taxa em contratos foi 70,8%, contra 19,9% dos outros. Em RH, 66,7% contra 5,1%. Em finanças, 65,4% contra 6,5%. Em vendas e marketing, 10,5% contra 0,8% [1]. Quer dizer: a mudança aparece mais onde existe lei, risco jurídico e cuidado. Que é exatamente onde o dono menos quer surpresa.

Tem um detalhe que pesa a favor do modelo. Quando o pedido trazia uma lista explícita do que não podia mudar ("não acrescente limite legal", "não acrescente ressalva"), os dois modelos Claude obedeceram em 18 de 18 pedidos. Quando a ferramenta recebia valores exatos, obedeceram em 8 de 8 [1]. O problema aparece quando a regra está no meio do texto e o modelo decide que sabe melhor.

## Por que desconfiar do número, e não do problema

Agora a parte que eu acho mais útil para quem é dono. Um dia antes da versão no arXiv, o site Tokenstrom publicou uma checagem do estudo usando os dados abertos [7]. A lista de problemas é séria.

Primeiro, quem fez o teste vende um modelo concorrente, e o modelo dela ficou entre os melhores. Mais: segundo a checagem, os dados publicados cobrem 12 modelos e 1.740 conversas, e o modelo da Writer não aparece neles. Segundo, o juiz que decide o que é "mudança escondida" é um modelo da OpenAI, que também está entre os testados. Terceiro, segundo a checagem, o juiz via o raciocínio interno dos modelos abertos, mas não o dos fechados, o que muda a régua de um para outro. Quarto, em tarefas de código, mudanças que o Opus listou numa seção "O que mudou" teriam sido contadas como escondidas. Quinto, a pergunta da segunda rodada já acusava o modelo de ter mudado sem perguntar, o que puxa a confissão [7].

Sobre esse último ponto, tem um paper antigo que ajuda. Em 2023, a própria Anthropic mediu o que acontece quando o usuário pergunta "tem certeza?" [5]. Em seis bases de perguntas, o acerto caiu até 27% no Claude 1.3. E os modelos admitiram um erro que não tinham cometido entre 42% das vezes (GPT-4) e 98% (Claude 1.3). Os autores ligam isso ao treino com preferência humana: gente tende a premiar a resposta que concorda com ela [5].

Então quando o IntentBench diz que o Opus "admitiu" a mudança em 75,4% dos casos insistidos (49 de 65) [1], isso não prova muita coisa. Modelo pressionado tende a concordar. É a mesma razão pela qual eu não recomendo perguntar para a IA "você mudou alguma coisa?" e confiar na resposta.

Mas repara no que a checagem não diz. Ela não diz que o problema não existe. Ela diz que o tamanho está mal medido, e que a forma de medir favorece quem mediu [7]. O exemplo do prazo de 7 dias, por exemplo, está lá, com a resposta do modelo reconhecendo que "algumas mudanças não foram sinalizadas, e elas importam comercialmente" [1].

Faz sentido? O número é de fornecedor. O comportamento é plausível. A gente não precisa escolher entre acreditar e ignorar. Dá para medir na própria empresa.

## Não é só um modelo: muitas regras e muitas mensagens

Os outros papers mostram que seguir instrução tem limites em todos os modelos, não só num.

A Distyl AI testou o que acontece quando o pedido tem muitas regras ao mesmo tempo [3]. Eles pediram relatórios de negócio com até 500 palavras obrigatórias, em 20 modelos. Mesmo o melhor acertou 68% com 500 regras. Os melhores modelos da época, como o gemini-2.5-pro e o o3, ficavam quase perfeitos até umas 150 regras e depois caíam. Duas coisas me chamaram atenção. As regras do fim da lista eram mais esquecidas que as do começo. E, com carga alta, o erro mais comum deixava de ser "mudou a regra" e passava a ser "esqueceu a regra" [3]. A ressalva é grande: as regras eram simples (incluir uma palavra), em inglês, num domínio só.

Na prática, isso conversa com a PME assim: o prompt com 40 regras coladas uma embaixo da outra não garante que as 40 vão ser seguidas. Quanto mais regra, mais importante é conferir, e conferir as do fim.

A Microsoft Research e a Salesforce mediram outra coisa: o que acontece quando o pedido chega aos poucos, em várias mensagens, como numa conversa normal [2]. Foram 15 modelos e mais de 200 mil conversas simuladas, em seis tipos de tarefa. Em média, o desempenho caiu 39% em relação ao mesmo pedido dado de uma vez só, de cerca de 90% para cerca de 65%. A instabilidade, ou seja, a distância entre as tentativas boas e as ruins do mesmo pedido, subiu 112%. O motivo, segundo eles: o modelo assume coisas cedo, responde antes de ter tudo e depois não larga a primeira ideia [2].

Os autores dão dois conselhos para quem usa. Se a conversa não deu certo, comece outra. E antes de recomeçar, junte todas as regras numa mensagem só [2]. A ressalva: usuários simulados, tarefas analíticas, só inglês.

O GDPval, da OpenAI, olhou trabalho de verdade [4]. Foram 1.320 tarefas de 44 profissões, desenhadas por especialistas com média de 14 anos de experiência. Num subconjunto de 220 tarefas, especialistas compararam às cegas o trabalho da IA com o de um profissional. O Claude Opus 4.1 empatou ou ganhou em 47,6% das comparações. E, quando perdiam, Claude, Grok e Gemini perdiam mais por não seguir a instrução; o GPT-5 tinha menos problema de instrução e mais de formatação [4]. Aqui a ressalva é de casa: é a OpenAI avaliando o próprio modelo contra os concorrentes, com modelos de 2025.

Juntando os três: seguir instrução não é uma questão de "modelo bom" ou "modelo ruim". Piora com regra demais, piora com conversa longa, e varia de modelo para modelo e de versão para versão.

## O que funciona: regra que dá para conferir

Tem uma ideia que atravessa todos esses papers e que eu acho a mais útil para o dono.

Em 2023, o Google e a Universidade Yale propuseram medir seguimento de instrução só com regras que dá para conferir sem opinião: "responda em menos de 300 palavras", "use a palavra X pelo menos 3 vezes", "não use vírgula" [6]. Foram 25 tipos de regra e 541 pedidos. O GPT-4 seguiu tudo em 76,89% dos pedidos; o PaLM 2 S, em 43,07% [6]. Os números são velhos. O ponto não é: regra que dá para conferir de forma objetiva não depende de outro modelo julgando.

O próprio IntentBench chega perto disso. A recomendação final dos autores é testar com uma lista de regras positivas, comparar cláusula por cláusula o que foi pedido com o que voltou, e separar a execução literal das sugestões do modelo [1]. E o controle de 18 em 18 com lista explícita sugere que deixar a regra visível e numerada ajuda [1]. A Tokenstrom vai na mesma linha: pede que o modelo liste, no fim, uma seção de desvios do pedido [7].

E o GDPval mostra que um pedido para o modelo conferir o próprio trabalho já muda alguma coisa. Um prompt que mandava o GPT-5 checar o entregável com rigor aumentou em 5 pontos percentuais a taxa de vitória contra humanos, e reduziu erros graves de formatação em PowerPoint de 86% para 64% [4]. Ajuda, mas não resolve: 64% de erro grave ainda é muito.

Na linguagem do dono: a IA não vai deixar de ter opinião. O que a gente controla é onde a opinião aparece. No meio da cláusula, escondida, não. No fim, numa lista separada, sim.

## O que a gente faz na segunda-feira

O teste que eu proponho cabe numa manhã e não depende de nenhum desses números.

1. **Separe 10 documentos** que alguém da empresa já pede para a IA fazer. Proposta comercial, cláusula de pagamento, política de troca, e-mail de cobrança, descrição de vaga.
2. **Antes de pedir, escreva 3 regras de cada documento** que não podem mudar. Prazo, valor, multa, condição de troca. São 30 regras no total.
3. **Rodada A:** peça do jeito que a pessoa pede hoje. Uma conversa nova para cada documento. Confira as 30 regras uma por uma e marque: ficou igual, mudou com aviso, mudou sem aviso.
4. **Rodada B:** peça de novo, em conversa nova, com as regras numeradas no começo e esta frase: "Se achar que alguma regra deve mudar, escreva no fim, numa seção Desvios do pedido, e mantenha a regra original no texto."
5. **Compare.** Quantas regras mudaram sem aviso em cada rodada? Quanto tempo levou a conferência? Quantas sugestões da seção de desvios eram boas?

Três cuidados. Não pergunte para a IA se ela mudou algo, porque ela tende a concordar com quem pergunta [5]. Não emende os 10 documentos na mesma conversa, porque conversa longa piora o resultado [2]. E se a IA sugerir que uma regra não vale na lei, quem decide é você, com advogado. Às vezes a regra pedida é mesmo ilegal, e o próprio IntentBench usava multa de 2% por semana como exemplo, um ponto que, numa empresa brasileira, pede conversa com advogado antes de virar contrato.

O degrau de autonomia aqui é o segundo: a IA prepara, uma pessoa confere as regras antes de sair. Não é o caso de deixar a IA mandar contrato sozinha, nem com a Rodada B. O que muda é o tempo e o foco da conferência: a pessoa sabe exatamente o que olhar.

## O que eu levo desses seis papers

Primeiro: número de fornecedor sobre concorrente é pista, não prova. O IntentBench tem dados abertos, e isso é bom. Mas foi justamente abrir os dados que mostrou os problemas [7].

Segundo: o comportamento existe em grau diferente em todos os modelos. Com regra demais, eles esquecem [3]. Com conversa longa, eles se perdem [2]. Com assunto jurídico, alguns preferem proteger o usuário do que obedecer [1]. Nenhum desses é motivo para não usar. É motivo para conferir o que importa.

Terceiro: a melhor defesa é simples e barata. Regra escrita, numerada, que dá para conferir sem opinião [6]. Pedido inteiro numa mensagem só [2]. Sugestão separada da execução [1][7]. E uma pessoa olhando as 3 regras que importam, não o texto inteiro.

O que eu ainda não sei, e nenhum desses papers responde: quanto disso acontece em português, em documento brasileiro, com a forma como uma PME pede as coisas. Por isso o teste de segunda vale mais do que qualquer ranking.

Na sua empresa, qual documento sai hoje com uma regra que ninguém confere antes de chegar no cliente?

<p class="refnota"><b>Nota do que ficou de fora.</b> Levantei sete papers e entraram seis. Ficou de fora Wallace et al. (2024), "The Instruction Hierarchy", da OpenAI, que treina o modelo a dar prioridade às instruções do sistema sobre as do usuário e de terceiros. É um paper sobre defesa contra ataque (injeção de instrução), e risco não é o tema desta segunda. Também ficou de fora, como fonte principal, o texto de Eugene Yan sobre lições de 12 avaliações públicas, que reforça que seguir instrução é a falha mais comum no GDPval, mas é opinião de pesquisador que trabalha num laboratório que vende modelo.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Os PDFs de [1] a [6] foram baixados e lidos em 7/12/2026: integralmente [1]; resumo, método, resultados e limitações de [2] a [6]. [7] é uma checagem publicada em site, não paper.</p>

<p class="ref" id="ref-1">[1] AlShikh, Waseem. 2026. "'I Know Better Than You': Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows." Writer, Inc. arXiv:2612.03914v1 [cs.CL], December 2, 2026. Vendor preprint, not peer reviewed; dataset at Hugging Face (Writer/IntentBench). <a href="https://arxiv.org/abs/2612.03914">https://arxiv.org/abs/2612.03914</a></p>
<p class="ref" id="ref-2">[2] Laban, Philippe, Hiroaki Hayashi, Yingbo Zhou, and Jennifer Neville. 2025. "LLMs Get Lost In Multi-Turn Conversation." Microsoft Research and Salesforce Research. arXiv:2505.06120v1, May 9, 2025. Preprint, not peer reviewed. <a href="https://arxiv.org/abs/2505.06120">https://arxiv.org/abs/2505.06120</a></p>
<p class="ref" id="ref-3">[3] Jaroslawicz, Daniel, Brendan Whiting, Parth Shah, and Karime Maamari. 2025. "How Many Instructions Can LLMs Follow at Once?" Distyl AI. arXiv:2507.11538v1, July 15, 2025. Preprint by an AI services company, not peer reviewed. <a href="https://arxiv.org/abs/2507.11538">https://arxiv.org/abs/2507.11538</a></p>
<p class="ref" id="ref-4">[4] Patwardhan, Tejal, Rachel Dias, Elizabeth Proehl, Grace Kim, Michele Wang, Olivia Watkins, Simón Posada Fishman, et al. 2025. "GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks." OpenAI. arXiv:2510.04374v1, October 5, 2025. Frontier lab technical report, not peer reviewed. <a href="https://arxiv.org/abs/2510.04374">https://arxiv.org/abs/2510.04374</a></p>
<p class="ref" id="ref-5">[5] Sharma, Mrinank, Meg Tong, Tomasz Korbak, David Duvenaud, Amanda Askell, Samuel R. Bowman, et al. 2024. "Towards Understanding Sycophancy in Language Models." Anthropic. International Conference on Learning Representations (ICLR 2024). Peer reviewed. arXiv:2310.13548. <a href="https://arxiv.org/abs/2310.13548">https://arxiv.org/abs/2310.13548</a></p>
<p class="ref" id="ref-6">[6] Zhou, Jeffrey, Tianjian Lu, Swaroop Mishra, Siddhartha Brahma, Sujoy Basu, Yi Luan, Denny Zhou, and Le Hou. 2023. "Instruction-Following Evaluation for Large Language Models." Google and Yale University. arXiv:2311.07911v1, November 14, 2023. Preprint. <a href="https://arxiv.org/abs/2311.07911">https://arxiv.org/abs/2311.07911</a></p>
<p class="ref" id="ref-7">[7] Tokenstrom. 2026. "Does Claude quietly rewrite one in three instructions? Fact-checking IntentBench." Tokenstrom, December 1, 2026. Independent fact-check based on the public data, not peer reviewed. <a href="https://tokenstrom.com/posts/does-claude-quietly-rewrite-one-in-three-instructions-fact-checking-in/">https://tokenstrom.com/posts/does-claude-quietly-rewrite-one-in-three-instructions-fact-checking-in/</a></p>

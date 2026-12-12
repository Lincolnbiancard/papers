---
title: "Saiu uma IA nova e mais barata. Eu troco a da minha empresa?"
date: 2026-12-12
author: "Lincoln Biancardi"
summary: "A OpenAI lançou ontem um modelo que, num teste independente, ficou a 1 ponto do líder com custo por tarefa até 4 vezes menor. Seis fontes mostram por que trocar de IA sem medir é aposta, e o teste de 20 casos que o dono faz na segunda."
description: "Compilado autoral sobre trocar o modelo de IA de uma empresa: Artificial Analysis (2026), OpenAI (2026), Chen, Zaharia e Zou (2024), Narayanan e Kapoor (2023), Sclar et al. (2024), Epoch AI (2025) e Ramp (2026), com o teste cego de 20 casos e os degraus de autonomia."
tags: ["modelos de IA", "custo por tarefa", "avaliação", "autonomia", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de fontes de tipos bem diferentes, com as referências numeradas no fim. Uma é medição de um terceiro, publicada ontem [1]. Uma é material do fornecedor, a página de preços e o anúncio da OpenAI [2]. Dois são artigos revisados por pares, ambos com modelos de 2023 [3][5]. Uma é a crítica de dois pesquisadores a um desses artigos [4]. Uma é uma análise de dados da Epoch AI, sem revisão por pares [6]. Uma é a medição mensal de gasto da Ramp, com clientes americanos [7]. Uma é reportagem [8] e uma é um artigo de fornecedor que a gente já viu na segunda [9]. O que cada fonte é está dito em "Tipo", nas referências.</p>

Imagina uma distribuidora de materiais elétricos com 80 funcionários. *(Cena hipotética, inventada para ilustrar.)* O financeiro usa uma IA para escrever as mensagens de cobrança e o comercial usa outra para montar propostas. Funciona. Na sexta à noite, o sobrinho do dono, que "entende de tecnologia", manda no grupo da família: "Saiu uma IA nova, quatro vezes mais barata. Troca tudo na segunda."

A pergunta que eu quero tratar hoje é a do dono dessa cena: se sai uma IA nova e mais barata, eu troco a da minha empresa?

## O que saiu ontem e o que o número diz

Ontem, 11 de dezembro de 2026, a OpenAI lançou o GPT-6.3 Astra [2]. A Artificial Analysis, que mede modelos por conta própria, divulgou no mesmo dia o resultado dela [1]. No índice de inteligência dela, o Astra ficou com 64 pontos, atrás só do Claude Fable 5.2, com 65, e na frente do Gemini 4 Neon, com 62 [1]. Até aqui, só placar.

O número que chamou a atenção é outro. O custo para rodar as tarefas do índice, no esforço máximo de cada modelo: US$ 6,13 por tarefa no Astra, US$ 6,44 no Neon e US$ 26,54 no Fable [1]. É cerca de 4 vezes de diferença entre o primeiro e o terceiro, para uma nota quase igual.

<figure class="fig">
  <img src="fig2.png" alt="Figura 1: custo por tarefa do índice da Artificial Analysis, no esforço máximo: GPT-6.3 Astra US$ 6,13, Gemini 4 Neon US$ 6,44, Claude Fable 5.2 US$ 26,54.">
  <figcaption><b>Figura 1: a nota é quase a mesma, o custo por tarefa não é.</b> Fonte: Artificial Analysis (2026) [1]. Ressalva: são as tarefas do índice deles, não as da sua empresa, e é o esforço máximo de cada modelo.</figcaption>
</figure>

Olha de onde vem essa diferença, porque ela muda como a gente compara. O preço por token do Astra é o mesmo do modelo anterior da OpenAI: US$ 8 por milhão de tokens de entrada e US$ 40 por milhão de saída [2]. O que pesa na conta, segundo a Artificial Analysis, é o consumo: o Fable gasta cerca de 230 mil tokens de saída a mais por tarefa para ganhar 1 ponto [1]. Ou seja, a comparação que importa para o caixa é custo por tarefa concluída, e não o preço da tabela.

E tem o outro lado, que está no mesmo texto. Na medição de "inventar resposta quando não sabe" (o AA-Omniscience), o Astra piorou 5 pontos e ficou em 64%, acima dos 59% do modelo anterior e do Fable [1]. Em outra medição, a de automação de tarefas, ele perdeu 1 ponto e ficou em 76%, atrás do Neon, com 79% [1]. Um modelo "melhor na média" pode ser pior justamente no que a sua empresa faz.

Mais uma coisa, com a cabeça fria. Segundo a VentureBeat, este modelo saiu cerca de três semanas depois de o anterior ter recebido críticas fortes de desenvolvedores e de usuários corporativos. Sam Altman, numa coletiva com a imprensa, respondeu a uma pergunta deles com "We listened to our users" [8]. É o ritmo de agora: três semanas entre uma versão e outra. Quem decide trocar toda vez que sai uma versão vive em obra.

## O mesmo nome, outro comportamento

Antes de falar de preço, a pergunta mais velha: o "mesmo" modelo se comporta do mesmo jeito de um mês para o outro? Em 2023, pesquisadores de Stanford e Berkeley mediram isso. Compararam duas versões do GPT-4 e do GPT-3.5, de março e de junho daquele ano, em sete tarefas [3]. Numa delas, dizer se um número é primo ou composto (1.000 perguntas, metade primos, metade compostos), o GPT-4 acertou 84,0% em março e 51,1% em junho. O GPT-3.5 foi na direção oposta: de 49,6% para 76,2% [3].

<figure class="fig">
  <img src="fig1.png" alt="Figura 2: acerto na tarefa de primo ou composto: GPT-4 84,0% em março e 51,1% em junho de 2023; GPT-3.5 49,6% em março e 76,2% em junho.">
  <figcaption><b>Figura 2: o mesmo serviço, três meses depois.</b> Acerto em 1.000 perguntas de primo ou composto. Fonte: Chen, Zaharia e Zou (2024) [3]. Ressalva: uma tarefa de matemática, com modelos de 2023, e uma crítica diz que o que mudou foi o comportamento, e não a capacidade [4].</figcaption>
</figure>

Sincero contigo: esse número pede cautela, e quem analisou de perto também pediu. Dois pesquisadores, Arvind Narayanan e Sayash Kapoor, escreveram na época que o artigo não mostra que o modelo ficou mais burro [4]. O que mudou, na leitura deles, foi o hábito de responder: a versão de março quase sempre chutava "primo", e a de junho quase sempre chutava "composto". Segundo eles, a avaliação que analisaram só tinha números primos, e por isso o chute de março parecia acerto [4]. A versão 3 do artigo no arXiv, que eu li, tem 500 primos e 500 compostos [3]. A versão final da revista eu não li inteira. A crítica deles ainda vale como ideia: capacidade e comportamento são coisas diferentes, e o comportamento muda com os ajustes que o fornecedor faz [4].

Para o dono, a distinção é quase acadêmica, porque o efeito na rotina é o mesmo. Os autores do artigo dizem que, se a resposta da IA muda de repente, isso pode quebrar o processo que vem depois dela [3]. E concluem que o comportamento do "mesmo" serviço pode mudar bastante em pouco tempo, o que pede monitoramento contínuo [3]. Meu resumo: se a sua cobrança depende de a IA devolver o texto num formato, uma mudança de comportamento pode estragar a rotina sem que ninguém avise.

## O jeito de pedir também muda o resultado

Segundo ponto, que costuma ficar fora da conversa de preço. Um grupo da Universidade de Washington testou o quanto o resultado varia só pela forma do pedido, mantendo o significado igual: separador, maiúsculas, espaço, a ordem dos campos [5]. A diferença chegou a 76 pontos de acerto entre formatos equivalentes, no LLaMA-2-13B, e ficou em cerca de 10 pontos em média, em mais de 50 tarefas e vários modelos [5]. Não sumiu com modelo maior, com mais exemplos nem com treino para seguir instrução [5].

E a parte que mais importa para quem pensa em trocar: o desempenho de um formato de pedido só se correlaciona fracamente de um modelo para outro [5]. Traduzindo para a rotina da empresa: o pedido que funciona bem hoje no modelo atual pode ir pior no modelo novo, sem que o modelo novo seja pior. Quem compara dois modelos com o mesmo pedido, escolhido uma vez, pode estar medindo a sorte do pedido, e não a qualidade do modelo [5].

Cuidado com o limite: o artigo testou LLaMA-2, Falcon e GPT-3.5-Turbo, e tarefas de classificação e múltipla escolha. Eu não encontrei medição equivalente com os modelos de hoje, nem com texto de cobrança ou proposta comercial.

Esse ponto conversa com o que a gente viu na segunda. A Writer, uma fornecedora de IA para empresas, publicou um teste com 145 pedidos de trabalho comum e disse que alguns modelos mudam uma regra do pedido sem avisar: o Claude Opus 5.5 em 42,8% dos casos, contra 5,8% na média dos outros [9]. A checagem de um terceiro mostrou que o número é frágil, porque a Writer é concorrente e quem julga é outra IA. Eu uso o teste só como lembrete de que modelos diferentes obedecem de formas diferentes, e que o número do vendedor não substitui o seu.

## O preço cai, mas não igual para toda tarefa

Terceiro ponto: se esperar, fica mais barato? Até agora, sim. A Epoch AI olhou seis benchmarks e mediu o quanto caiu o preço para alcançar um mesmo desempenho. A queda foi de 9 vezes a 900 vezes por ano, dependendo da tarefa e do nível de desempenho. Por exemplo, o preço para alcançar o desempenho do GPT-4 num conjunto de perguntas de ciência de nível de doutorado caiu 40 vezes por ano [6]. A própria Epoch avisa que as quedas mais rápidas aparecem em períodos com menos de um ano de dados, então não está claro que continuem [6].

A Ramp, que mede gasto de empresas americanas no cartão dela, conta uma história parecida de outro ângulo. Em novembro, o gasto com a OpenAI caiu 6,2% e o com a Anthropic subiu 5,5%, e o total subiu 0,6% [7]. A explicação do economista deles para a queda do gasto por funcionário é que os preços caíram em todos os níveis de modelo, e não que as empresas migraram para modelos baratos: o peso dos modelos de fronteira no gasto sobe de 25,2% no primeiro mês de uma empresa para 64% no mês 21 [7]. A nota não informa o tamanho da amostra e só enxerga o que passa pelo cartão da Ramp [7].

Duas leituras para o dono. Primeira: a tabela da própria OpenAI tem, no mesmo dia, modelos de US$ 8, US$ 2 e US$ 0,10 por milhão de tokens de entrada [2]. É uma diferença de 80 vezes entre o maior e o menor. Para muita tarefa simples, o modelo pequeno basta, e é isso que o teste da segunda vai dizer. Segunda: o preço cai sozinho com o tempo [6][7], então a pressa de trocar hoje por economia vale menos do que a certeza de não quebrar o que já funciona.

## O que eu faria na segunda-feira

Este é o meu jeito de transformar tudo isso em um teste que o dono faz sem ser técnico. Cabe em uma tarde.

1. Escolha uma tarefa que a IA já faz na sua empresa e que alguém já confere: a mensagem de cobrança, a proposta, a resposta de uma dúvida de cliente. Uma só.
2. Separe 20 casos reais que já foram resolvidos, de preferência incluindo uns difíceis. Tire nome e dado pessoal antes.
3. Rode os 20 casos no modelo que você usa hoje e no modelo novo, com o mesmo pedido. Se quiser ir além, rode também com um segundo pedido escrito de outro jeito, para ver quanto o resultado depende do pedido [5].
4. Uma pessoa que conhece o trabalho confere as respostas sem saber qual veio de qual modelo (um colega embaralha as folhas). Ela marca "serve" ou "não serve" e anota o que mudou.
5. Anote o custo por tarefa (some o gasto do período e divida pelos 20 casos, a mesma lógica de custo por tarefa que a Artificial Analysis usa [1]) e o tempo, junto com o número de "serve".

**O que medir:** quantos dos 20 casos servem em cada modelo, o custo por tarefa e o tempo. Minha regra de bolso, sem estudo por trás: se o novo servir em quase todos e custar menos, vale um piloto. Se servir em bem menos, você acabou de evitar uma troca ruim.

**Degrau de autonomia:** o teste inteiro fica no degrau 1: a IA sugere, uma pessoa decide e nada sai para o cliente. Se a troca for aprovada, a primeira semana roda no degrau 2: a IA prepara, a pessoa aprova antes de enviar.

Ressalva do teste: 20 casos é uma amostra pequena e só pega diferença grande. Não prova que o modelo novo é melhor em geral, só que serve ou não para aquela tarefa, naquele mês. Daqui a três semanas pode sair outra versão [8], e aí o teste de 20 casos já está pronto para ser repetido. E eu não tenho dado de que isso poupa dinheiro numa empresa do seu tamanho: é um jeito de olhar que sai das fontes, e elas são de laboratório, de terceiros que medem e de relatos de fornecedor.

E aqui vai a pergunta que eu deixo: se o fornecedor da sua IA trocar o modelo por baixo na semana que vem, quem na sua empresa percebe?

## Uma nota sobre o que ficou de fora

Li duas coisas desta semana e deixei de lado. Uma foi a nota da Anthropic sobre o que 490 mil pessoas dizem querer da IA, de 10/12: a página que li não explica o método da amostra, então fica para outro dia. A outra foi a explicação do "Latent Space" sobre o projeto de lei dos EUA para baixar modelos abertos, que é política e ainda não é lei, e não trata de trocar de modelo numa empresa.

## Referências

<p class="refnota">Mantidas no idioma original. [1], [2], [6], [7] e [8] foram lidos nas páginas publicadas, nas datas indicadas. [3] e [5] foram baixados em PDF e lidos no texto do arXiv (a versão final de [3] na revista não foi lida inteira). [4] foi lido na página do blog. [9] é a fonte do compilado de 07/12, e os números citados aqui conferem com a reportagem do The Register de 07/12. O que cada fonte é está dito em "Tipo".</p>

<p class="ref" id="ref-1">[1] Artificial Analysis. 2026. "OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task." Artificial Analysis, December 11, 2026. Tipo: medição de um terceiro com índice próprio (Intelligence Index v5), publicada no dia do lançamento do modelo; sem revisão por pares. <a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence</a></p>

<p class="ref" id="ref-2">[2] OpenAI. 2026. "Introducing GPT-6.3 Astra" e "Pricing", OpenAI API. OpenAI, December 11, 2026. Tipo: material do fornecedor (anúncio e tabela de preços do próprio modelo); os números de benchmark que a OpenAI divulga são dela. <a href="https://openai.com/index/introducing-gpt-6-3-astra/">https://openai.com/index/introducing-gpt-6-3-astra/</a> e <a href="https://developers.openai.com/api/docs/pricing">https://developers.openai.com/api/docs/pricing</a></p>

<p class="ref" id="ref-3">[3] Chen, Lingjiao, Matei Zaharia, and James Zou. 2024. "How Is ChatGPT's Behavior Changing over Time?" Harvard Data Science Review, Issue 6.2, Spring 2024. Stanford University e UC Berkeley. arXiv:2307.09009. Tipo: artigo revisado por pares, com dados e código abertos; compara duas versões de 2023, de modelos que já não são os de hoje. <a href="https://hdsr.mitpress.mit.edu/pub/y95zitmz/release/2">https://hdsr.mitpress.mit.edu/pub/y95zitmz/release/2</a> e <a href="https://arxiv.org/abs/2307.09009">https://arxiv.org/abs/2307.09009</a></p>

<p class="ref" id="ref-4">[4] Narayanan, Arvind, and Sayash Kapoor. 2023. "Is GPT-4 getting worse over time?" AI Snake Oil, July 19, 2023. Tipo: texto de opinião e análise de dois pesquisadores, com um reteste próprio; comenta a primeira versão do artigo [3]; sem revisão por pares. <a href="https://www.aisnakeoil.com/p/is-gpt-4-getting-worse-over-time">https://www.aisnakeoil.com/p/is-gpt-4-getting-worse-over-time</a></p>

<p class="ref" id="ref-5">[5] Sclar, Melanie, Yejin Choi, Yulia Tsvetkov, and Alane Suhr. 2024. "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design or: How I learned to start worrying about prompt formatting." ICLR 2024. University of Washington, Allen Institute for AI e UC Berkeley. arXiv:2310.11324. Tipo: artigo de conferência revisado por pares; testa LLaMA-2, Falcon e GPT-3.5-Turbo em 53 tarefas de classificação e múltipla escolha, com modelos de 2023. <a href="https://arxiv.org/abs/2310.11324">https://arxiv.org/abs/2310.11324</a></p>

<p class="ref" id="ref-6">[6] Cottier, Ben, Benedikt Snodin, and David Owen. 2025. "LLM inference prices have fallen rapidly but unequally across tasks." Epoch AI, Data Insight, March 12, 2025 (dados atualizados em 20/11/2025). Tipo: análise de dados de um instituto de pesquisa, com código aberto e dados de preço e benchmark da Artificial Analysis e da Epoch; sem revisão por pares; os autores avisam que as quedas mais rápidas têm menos de um ano de dados. <a href="https://epoch.ai/data-insights/llm-inference-price-trends">https://epoch.ai/data-insights/llm-inference-price-trends</a></p>

<p class="ref" id="ref-7">[7] Kharazian, Ara. 2026. "Busting myths on business AI spend" (December 2026 Ramp AI Index). Ramp, December 9, 2026. Tipo: medição de gasto de empresas clientes da Ramp (Estados Unidos, cartão corporativo); a nota que li não informa o tamanho da amostra; a Ramp só enxerga o que passa pelo cartão dela. <a href="https://ramp.com/data/ai-index-dec-2026">https://ramp.com/data/ai-index-dec-2026</a></p>

<p class="ref" id="ref-8">[8] Franzen, Carl. 2026. "OpenAI launches GPT-6.3 Astra with native audio-video perception and 24-hour Persistent mode." VentureBeat, December 11, 2026. Tipo: imprensa especializada; a fala de Sam Altman é de uma entrevista coletiva com a imprensa e está reproduzida pelo veículo; a avaliação de que o modelo anterior recebeu críticas fortes é do veículo. <a href="https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode">https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode</a></p>

<p class="ref" id="ref-9">[9] AlShikh, Waseem. 2026. "I Know Better Than You: Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows." Writer, arXiv:2612.03914, December 2026. Tipo: artigo de fornecedor (a Writer vende modelo próprio que aparece no teste); dados e código abertos; sem revisão por pares; uma checagem independente apontou fragilidades no número de manchete. <a href="https://arxiv.org/abs/2612.03914">https://arxiv.org/abs/2612.03914</a></p>

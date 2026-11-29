---
title: "Na reposição de estoque, quando o comprador deve corrigir a IA?"
date: 2026-11-28
author: "Lincoln Biancardi"
summary: "A IA que sugere o pedido de reposição já chegou ao varejo brasileiro. A pergunta que sobra é outra: quando o comprador deve mexer na sugestão? Cinco estudos, dois deles experimentos de campo revisados por pares, mostram que o jeito de corrigir pesa mais do que o direito de corrigir."
description: "Compilado autoral sobre IA na compra e reposição de estoque e o papel do comprador, com dois experimentos de campo publicados na Management Science, três estudos em pré-publicação e um caso brasileiro de novembro de 2026, com referências."
tags: ["estoque", "reposição", "compras", "decisão humana", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de cinco estudos, com as referências numeradas no fim. Dois são experimentos de campo publicados na Management Science, com revisão por pares. Três são pré-publicações no arXiv, sem revisão por pares confirmada. Também cito um caso brasileiro contado pela própria empresa. Cada número tem a ressalva de onde veio.</p>

Imagina uma distribuidora de material elétrico com 70 funcionários. *(Cena hipotética, inventada para ilustrar.)* Toda segunda o comprador monta o pedido de reposição dos itens que mais giram. Neste mês a empresa ligou uma ferramenta de IA que sugere as quantidades. Na primeira semana, o comprador mexeu em quase metade das linhas. "Eu conheço o cliente, a ferramenta não", ele diz.

Ele pode estar certo. Pode estar errado. Sincero contigo: até esta semana, eu não sabia dizer qual das duas coisas costuma acontecer. Fui atrás.

## Por que eu voltei a este assunto

Na quinta, 26/11, a gente falou da Beny Lar, varejista de material de construção de Manaus. Segundo o fornecedor da solução, ela ganhou mais de 2 pontos de lucro bruto em menos de 3 meses usando IA em compra e reposição [[6]](#ref-6). É um caso de fornecedor, sem auditoria.

Duas semanas antes, em 12/11, o Carrefour Brasil contou como usa IA para recomendar o que comprar, em que quantidade e para qual loja. O sistema olha mais de 80 variáveis. Segundo a empresa, as perdas de perecíveis caíram 12% e o estoque parado caiu 4%. E um detalhe me chamou atenção: as recomendações passam pela avaliação e aprovação das equipes comerciais antes de valer, e a empresa testa em pequena escala antes de ampliar [[7]](#ref-7).

Ou seja, até quem tem um time de mais de 30 pessoas de dados mantém uma pessoa no meio. Então a pergunta prática não é "a IA ou o comprador?". É: em que momento, e de que jeito, o comprador deve mexer no que a IA sugeriu?

## O primeiro experimento: quando o comprador anula a decisão

Saravanan Kesavan (Universidade da Carolina do Norte) e Tarun Kushwaha (então na George Mason) fizeram um experimento de campo numa rede de autopeças dos Estados Unidos. O artigo saiu em 2020 na Management Science, com revisão por pares [[1]](#ref-1).

A rede tinha uma ferramenta que indicava quais produtos tirar das lojas, porque não estavam vendendo. Os compradores podiam discordar e manter o produto. Segundo o relato da universidade, eles discordavam em mais da metade das vezes [[2]](#ref-2).

O desenho do teste foi simples e bom. Em parte das lojas, valia a decisão do comprador. Em outras, sorteadas, valia a da ferramenta. O teste durou 12 meses e envolveu mais de 30 mil produtos [[2]](#ref-2).

O resultado médio: onde o comprador anulava a ferramenta, o lucro foi 5,77% menor [[1]](#ref-1).

Mas a média esconde uma parte importante. Nos produtos novos, ainda em fase de crescimento, o comprador acertou mais do que a ferramenta. Segundo o relato da universidade, ali a decisão dele deu mais de 23% de lucro a mais [[2]](#ref-2). Nos produtos maduros e em queda, que eram a maioria, a ferramenta ganhou [[1]](#ref-1).

A explicação que os autores dão faz sentido para quem compra. Produto novo não tem histórico. O comprador conversa com o fornecedor e sabe coisas que ainda não apareceram na venda. Produto antigo já tem anos de histórico, e aí o palpite perde para a conta [[2]](#ref-2).

## O segundo experimento: quando o comprador corrige o dado, e não a decisão

Cinco anos depois, Kesavan e Kushwaha, agora com Dayton Steele (Universidade de Minnesota), publicaram outro experimento de campo, também numa rede de autopeças e também na Management Science (online em julho de 2025) [[3]](#ref-3).

Desta vez o comprador não anulava a decisão final. Ele podia ajustar a previsão de demanda que entrava no algoritmo de estoque. Quem fazia a conta do pedido continuava sendo a ferramenta.

O resultado foi o oposto do primeiro: os ajustes do comprador aumentaram o lucro em 4,92%, em média, comparado à ferramenta sozinha [[3]](#ref-3). Os autores dizem que o ganho varia conforme a margem do produto, a fase de vida dele e o tamanho do fornecedor.

<figure class="fig">
<img src="fig1.png" alt="Figura 1: lucro comparado à ferramenta sozinha. Comprador anulando a decisão: menos 5,77%. Comprador ajustando a previsão: mais 4,92%.">
<figcaption><b>Figura 1: o mesmo tipo de comprador, dois jeitos de intervir, dois resultados opostos.</b> Lucro comparado à ferramenta sem intervenção. Fontes: Kesavan e Kushwaha, 2020 [1]; Kesavan, Kushwaha e Steele, 2025 [3]. Varejo de autopeças nos EUA. Os dois estudos não são comparáveis um a um.</figcaption>
</figure>

Tem uma frase no resumo desse segundo artigo que eu acho valiosa para o dono: acertar mais a previsão não garante mais lucro [[3]](#ref-3). Ou seja, o número que importa é o do caixa, não o da precisão da previsão.

Uma ressalva honesta. Os dois estudos não provam a regra "deixe o comprador informar a máquina, mas não deixe ele anular". As redes, os produtos e as contas de lucro podem ser diferentes, e nenhum dos dois sorteou um jeito contra o outro. Eu também só consegui ler os resumos completos e o relato da universidade, não o texto integral dos dois artigos.

## O terceiro: limitar quantas vezes o comprador pode corrigir

Este é o que mais me surpreendeu, porque a solução é quase boba de tão simples.

Minda Zhao (Georgia Tech) e colegas trabalharam com a Fengyi Technology, empresa chinesa com mais de 180 mil máquinas de venda automática. Um algoritmo central diz quanto repor de cada produto em cada máquina. Quem repõe é um funcionário, que pode mudar a quantidade [[4]](#ref-4).

Em 2023, por 46 dias, eles sortearam 553 repositores em três grupos. Um não podia reduzir a quantidade sugerida. Outro podia reduzir à vontade. O terceiro podia reduzir no máximo 2 produtos por máquina, em cada reposição. Todos podiam aumentar [[4]](#ref-4).

O resultado: quem cortava à vontade reduziu o estoque, mas também perdeu venda. Quem tinha o limite de 2 reduziu o estoque sem queda de venda estatisticamente significativa [[4]](#ref-4). Com o limite, o funcionário passa a escolher só as correções em que tem mais certeza. Os autores chamam isso de "filtragem seletiva".

<figure class="fig">
<img src="fig2.png" alt="Figura 2: efeito sobre estoque e vendas do corte livre e do corte limitado a 2 itens por máquina.">
<figcaption><b>Figura 2: com o limite de 2 correções, o estoque caiu e a venda segurou.</b> Efeitos em pontos log contra o grupo que não podia reduzir (para valores pequenos, perto de pontos percentuais). Fonte: Zhao et al., arXiv:2607.00420 [4]. Pré-publicação, sem revisão por pares confirmada.</figcaption>
</figure>

Dois detalhes que conversam com o primeiro experimento. Quem conhecia melhor aquela máquina e aquele produto acertava mais: a parcela de cortes que não deixaram faltar produto subiu de cerca de 75% para cerca de 89% [[4]](#ref-4). E nos produtos novos o corte limitado também funcionou bem. A experiência do funcionário vale, mas não em tudo.

Segundo os autores, depois do teste a empresa levou a regra para toda a rede e estima uma economia de cerca de 1 milhão de dólares por ano em custo de estoque [[4]](#ref-4). Essa estimativa é dos próprios autores, um deles funcionário da empresa.

## O quarto: a IA que explica funciona melhor do que a IA que manda

Os três primeiros estudos são sobre algoritmos de previsão, não sobre os chats de IA que todo mundo está testando. Então fui atrás de estudos com esses modelos.

Jackie Baek (NYU) e colegas da Columbia montaram um jogo de estoque com dados reais de demanda e chamaram 69 participantes, numa sala de aula [[5]](#ref-5). Cada um jogou em três modos:

- **A:** a pessoa recebe a conta pronta de um método clássico de estoque e decide.
- **B:** a pessoa recebe a conta pronta mais a sugestão e a explicação de um modelo de IA, e decide.
- **C:** a IA decide sozinha, e a pessoa só dá orientação de tempos em tempos.

O modo B ganhou dos outros dois, com diferença estatisticamente significativa. O modo C, em que a IA manda, ficou empatado com o modo A [[5]](#ref-5). E as duplas de pessoa com IA também ganharam da IA sozinha.

<figure class="fig">
<img src="fig3.png" alt="Figura 3: lucro normalizado nos três modos do experimento. B, pessoa decide com a explicação da IA, foi o maior.">
<figcaption><b>Figura 3: a melhor combinação foi a IA explicando e a pessoa decidindo.</b> Lucro normalizado, média e intervalo de 95%. Fonte: Baek et al., arXiv:2602.12631 [5]. Experimento em sala de aula, não em empresa. Pré-publicação.</figcaption>
</figure>

A ressalva aqui é grande. São participantes de sala de aula num jogo, não compradores de verdade com cliente ligando. E os próprios autores dizem que modelos melhores, ou outra forma de a pessoa orientar a IA, podem mudar a diferença entre B e C.

## O quinto: não peça ao chat para fazer a conta

Último estudo, e é o mais direto para quem pensa em abrir o ChatGPT e perguntar "quanto eu compro?".

Yaqi Duan (NYU), Yichun Hu (Cornell) e Jiashuo Jiang (HKUST) escreveram pensando justamente na pequena e média empresa, que não tem analista para usar os métodos clássicos de estoque [[8]](#ref-8). Eles compararam dois jeitos de usar IA. No primeiro, o chat (GPT-4o) conversa com o gerente e faz a conta sozinho. No segundo, a IA só conversa, entende os dados e explica, e uma calculadora de estoque de verdade faz a conta.

Em 70 cenários simulados, o segundo jeito teve custo de estoque 32,1% menor, em média [[8]](#ref-8). E o detalhe que eu acho mais importante: dar ao chat os números perfeitos não melhorou o resultado dele. O problema não era falta de informação. Era a conta [[8]](#ref-8). Os autores chamam essa diferença de "imposto da alucinação".

<figure class="fig">
<img src="fig4.png" alt="Figura 4: custo de estoque com o chat fazendo a conta sozinho, igual a 100, contra 67,9 com uma calculadora fazendo a conta.">
<figcaption><b>Figura 4: quando o chat faz a conta do pedido sozinho, o custo sobe.</b> Custo de estoque, com o chat sozinho igual a 100. O índice eu calculei a partir da redução média de 32,1%. Fonte: Duan, Hu e Jiang, arXiv:2601.00121 [8]. Cenários simulados, com um gerente imitado por IA. Pré-publicação.</figcaption>
</figure>

A ressalva: é simulação, com um "gerente" imitado por IA, e não teste com empresa real.

## O que eu tiro disso

Primeiro, onde os estudos concordam. A pessoa no meio vale, mas o jeito de ela entrar pesa mais do que o simples direito de mudar tudo. Corrigir à vontade a decisão final deu prejuízo no varejo de autopeças e perda de venda nas máquinas. Corrigir a entrada, ou corrigir pouco e com critério, deu resultado melhor.

Segundo, onde o comprador mais acrescenta: produto novo, sem histórico, e item que ele conhece de perto. Nos dois experimentos de campo, foi ali que a experiência humana ganhou da máquina.

Terceiro, sobre os chats. O papel que os dois estudos com modelos de IA sugerem é o de explicar e conversar, não o de fazer a conta do pedido. A conta fica com uma planilha ou um método de estoque.

Quarto, o que não está provado:

- Que isso vale para uma PME brasileira. Nenhum dos cinco estudos é no Brasil, e dois são em empresas grandes.
- Que a regra "informar, e não anular" é universal. Os dois estudos de autopeças não foram desenhados para comparar um jeito com o outro.
- Que o ganho da Beny Lar ou do Carrefour veio da IA. São números das próprias empresas e fornecedores, sem grupo de comparação publicado.
- Que um chat comum, sozinho, monta um bom pedido de compra. O estudo que testou isso diz o contrário.

E o ponto que liga com o que eu acredito: IA é ferramenta com limites, e quem decide o limite é o dono. Aqui o limite tem endereço. A IA sugere a quantidade, o comprador corrige onde sabe algo que o sistema não sabe, e alguém mede se a correção valeu.

## O que muda na segunda

Um exemplo hipotético, na distribuidora da abertura.

- **Tarefa:** a lista semanal de reposição dos 30 itens que mais giram (curva A).
- **Quem faz:** o comprador. O dono escolhe os itens e olha o resultado a cada semana.
- **Ferramenta:** uma planilha com venda e estoque exportados do sistema, sem dado de cliente, e uma conta simples de reposição (média de venda vezes prazo do fornecedor, mais uma margem de segurança). A IA corporativa entra para explicar a sugestão e apontar o que parece estranho, não para fazer a conta.
- **Regra de correção:** o comprador pode mudar no máximo 3 ou 4 linhas por semana, e escreve numa coluna o motivo de cada mudança. Produto novo fica livre.
- **O que medir:** quatro semanas antes e quatro depois. Rupturas na curva A, estoque parado e horas do comprador. E uma coluna extra: nas linhas corrigidas, quem acertou, a sugestão ou o comprador?
- **Degrau de autonomia:** o primeiro, **sugere**. Nenhum pedido sai sem a aprovação do comprador.

Depois de um mês, essa coluna de "quem acertou" vale mais do que qualquer apresentação de fornecedor.

## A pergunta que fica

Na última vez que o seu comprador mudou uma sugestão do sistema, alguém anotou se ele acertou?

<p class="refnota"><b>Nota do que ficou de fora.</b> Fiz a busca a partir do caso da Beny Lar e de estudos sobre correção humana em decisões de estoque. Entraram cinco estudos. Ficaram de fora: (a) Fildes, Goodwin, Lawrence e Nikolopoulos (2009), sobre ajustes de previsão em cadeias de suprimento, porque não consegui abrir o texto nesta rodada para conferir os números; (b) um estudo de 2026 no arXiv sobre desenho automático de políticas de estoque com IA (arXiv:2609.08071), técnico demais para o dono; (c) o caso Boticário (até 40% menos ruptura, segundo a empresa), por ser de empresa grande e de outubro; (d) um texto de blog de novembro de 2026 que compara os dois estudos de autopeças, que usei só como pista para achar o segundo artigo. Os dados de alguns detalhes do primeiro experimento (duração, número de produtos, mais de 23% em produtos novos) vêm do relato da universidade, porque o texto integral do artigo é pago.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Os links da editora INFORMS (DOI) abrem no navegador, mas recusam acesso automatizado.</p>

<p class="ref" id="ref-1">[1] Kesavan, Saravanan, and Tarun Kushwaha. 2020. "Field Experiment on the Profit Implications of Merchants' Discretionary Power to Override Data-Driven Decision-Making Tools." Management Science 66 (11): 5182 to 5190. Published online August 28, 2020. Peer reviewed. <a href="https://doi.org/10.1287/mnsc.2020.3743">https://doi.org/10.1287/mnsc.2020.3743</a></p>
<p class="ref" id="ref-2">[2] Kessler, Benjamin. 2021. "In an Algorithmic Workplace, How Can Humans Excel?" George Mason University News, November 16, 2021. Relato institucional da universidade de um dos autores. <a href="https://www.gmu.edu/news/2021-12/algorithmic-workplace-how-can-humans-excel">https://www.gmu.edu/news/2021-12/algorithmic-workplace-how-can-humans-excel</a></p>
<p class="ref" id="ref-3">[3] Kesavan, Saravanan, Tarun Kushwaha, and Dayton Steele. 2025. "Profit Implications of Judgmental Adjustments to Forecast Inputs: Evidence from a Large-Scale Field Experiment." Management Science 72 (1): 119 to 127. Published online July 25, 2025. Special Issue on the Human-Algorithm Connection. Peer reviewed. <a href="https://doi.org/10.1287/mnsc.2024.06321">https://doi.org/10.1287/mnsc.2024.06321</a></p>
<p class="ref" id="ref-4">[4] Zhao, Minda, Brian Rongqing Han, Xin Chen, and Tao Zhu. 2026. "A Simple Solution to Improving Human Supervision of Algorithms: Evidence from Smart Vending." arXiv:2607.00420. Georgia Institute of Technology, University of Illinois Urbana-Champaign, University of Texas at Dallas e Shenzhen Fengyi Technology. Pré-publicação (preprint), sem revisão por pares confirmada; um dos autores é da empresa estudada. <a href="https://arxiv.org/abs/2607.00420">https://arxiv.org/abs/2607.00420</a></p>
<p class="ref" id="ref-5">[5] Baek, Jackie, Yaopeng Fu, Will Ma, and Tianyi Peng. 2026. "AI Agents for Inventory Control: Human-LLM-OR Complementarity." arXiv:2602.12631. New York University e Columbia University. Pré-publicação (preprint), sem revisão por pares confirmada. <a href="https://arxiv.org/abs/2602.12631">https://arxiv.org/abs/2602.12631</a></p>
<p class="ref" id="ref-6">[6] Maloka.AI. "Case Beny Lar e Construção." Página de caso do fornecedor, consultada em novembro de 2026, sem data de publicação visível. Material de fornecedor. <a href="https://www.maloka.ai/cases/beny">https://www.maloka.ai/cases/beny</a></p>
<p class="ref" id="ref-7">[7] TI Inside. 2026. "Carrefour usa IA para prever demanda, reduzir perdas e ajustar preços no varejo." TI Inside Online, November 12, 2026. Reportagem com números informados pela empresa. <a href="https://tiinside.com.br/12/11/2026/carrefour-usa-ia-para-prever-demanda-reduzir-perdas-e-ajustar-precos-no-varejo/">https://tiinside.com.br/12/11/2026/carrefour-usa-ia-para-prever-demanda-reduzir-perdas-e-ajustar-precos-no-varejo/</a></p>
<p class="ref" id="ref-8">[8] Duan, Yaqi, Yichun Hu, and Jiashuo Jiang. 2026. "Ask, Clarify, Optimize: Human-LLM Agent Collaboration for Smarter Inventory Control." arXiv:2601.00121. New York University, Cornell University e Hong Kong University of Science and Technology. Pré-publicação (preprint), sem revisão por pares confirmada. <a href="https://arxiv.org/abs/2601.00121">https://arxiv.org/abs/2601.00121</a></p>

---
title: "A IA consegue conferir sozinha o atendimento da minha empresa?"
date: 2026-12-05
author: "Lincoln Biancardi"
summary: "A IA já consegue ler todas as conversas de atendimento, não só uma amostra. Seis papers, dois deles de empresas brasileiras, mostram onde ela acerta, onde engana e o que o dono precisa fazer antes de confiar na nota que ela dá: ensinar o que é erro, com exemplos marcados por gente, e conferir uma amostra."
description: "Compilado autoral sobre IA avaliando conversas de atendimento: Nubank (KDD 2026), Grupo Equatorial (ICAART 2026), Lumivate e Salesforce (arXiv 2026), Anthropic Clio (2024) e Shankar et al., UC Berkeley (UIST 2024), e o teste de 30 conversas que uma PME faz na segunda-feira."
tags: ["atendimento", "qualidade", "avaliação de IA", "WhatsApp", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de seis papers, com as referências numeradas no fim. Dois são de empresas brasileiras (Nubank e Grupo Equatorial), publicados em congressos com revisão. Dois são pré-publicações de 2026 (Lumivate e Salesforce), sem revisão por pares. Um é da Anthropic, um laboratório que vende IA (2024). Um é de um grupo da Universidade da Califórnia em Berkeley (2024). Todos os números estão como aparecem nos papers, com a ressalva de onde vieram. Nenhum deles foi feito numa empresa do tamanho da sua, e eu digo isso de novo onde importa.</p>

Imagina uma distribuidora de material de construção com 90 funcionários. *(Cena hipotética, inventada para ilustrar.)* O atendimento é por WhatsApp. São quatro pessoas respondendo orçamento, prazo e troca. Na sexta à tarde, a gerente comercial confere umas dez conversas, quando dá tempo. O dono lê na Exame que a Tramontina põe a IA para avaliar todas as conversas que já fecharam [7] e pensa: "por que a gente confere dez, se a máquina confere todas?".

A pergunta é boa. Sincero contigo: a resposta é "dá, mas não sozinha". E o motivo é menos óbvio do que parece.

## O que mudou: de algumas conversas para todas

Normalmente, a qualidade do atendimento numa PME é conferida por amostra pequena, quando é conferida. O motivo é simples. Ler conversa custa tempo de gente.

A IA muda essa conta. Um modelo de linguagem lê uma conversa inteira em segundos e responde a um questionário: o atendente confirmou o nome? Respondeu o que o cliente perguntou? Prometeu prazo? A Salesforce estimou, para o caso dela, que avaliar só com gente custaria cerca de duas ordens de grandeza a mais do que com o modelo [4]. É uma estimativa interna da empresa, e ela mesma diz que não é um cálculo de custo reproduzível. Mas a direção é clara: a redução de trabalho humano é enorme.

Então a pergunta deixa de ser "dá para ler tudo?". Passa a ser "a nota que a IA dá é confiável?". É aqui que os papers ficam interessantes.

## Primeira lição: acerto alto engana quando quase tudo está certo

O Grupo Equatorial, que atua em energia e saneamento, publicou no ICAART 2026 um estudo feito no próprio call center [2]. As ligações, em português do Brasil, foram transcritas. Um modelo aberto (Llama 3) recebia a transcrição e preenchia a ficha de qualidade que antes era do analista humano: 18 perguntas de sim ou não. Atendeu em até 3 segundos? Fez a abertura do roteiro? Confirmou o nome? Confirmou o telefone?

Antes do experimento, a equipe passou quatro meses ajustando a instrução e o modelo com dado marcado por gente [2]. Depois, comparou a IA com os analistas em 7.765 fichas.

O resultado, à primeira vista, é ótimo. Acerto acima de 85% em 12 das 18 perguntas [2]. Na pergunta 3 (o atendente usou todas as opções de busca para achar o cadastro?), o acerto foi de 99,6%.

Só que tem uma pegadinha. Quase todo atendente cumpria o roteiro. Se quase todas as respostas certas são "sim", uma IA que diz "sim" para tudo acerta quase sempre. Por isso os autores olharam outra medida, o acerto balanceado, que dá o mesmo peso ao caso raro: o atendente que falhou. Nessa medida, a mesma pergunta 3 ficou em 0,4989 [2]. Perto de 50%. É cara ou coroa. Os autores escrevem que, para a classe negativa, a previsão é aleatória [2].

<figure class="fig">
  <img src="fig1.png" alt="Figura 1: acerto e acerto balanceado da IA nas 18 perguntas da ficha de qualidade do Grupo Equatorial.">
  <figcaption><b>Figura 1: o acerto alto esconde o caso raro.</b> Em azul, o acerto simples da IA em cada uma das 18 perguntas da ficha de qualidade, em 7.765 ligações. Em laranja, o acerto balanceado, que pesa igual o atendente que cumpriu e o que falhou. A linha tracejada marca 50%, o acaso. Só 4 perguntas passam de 0,70 no acerto balanceado. Fonte: Menezes, Santos e Pinheiro (2026), ICAART 2026, Tabela 2 [2]. Ressalva: modelo aberto de 2024, um call center, um setor; modelos mais novos não foram testados nesse estudo.</figcaption>
</figure>

Te dar um exemplo do que isso significa na prática. O que o dono quer da conferência é justamente achar o caso raro: a conversa em que o cliente ficou sem resposta, o prazo prometido que não existe, o desconto que ninguém autorizou. Se a IA acerta 99% porque quase tudo está certo, e erra exatamente o 1%, ela não está conferindo nada. Está carimbando.

Isso não quer dizer que a IA não serve. Quer dizer que o número que o fornecedor mostra ("acerta 95%") não basta. A pergunta certa é: "dos problemas que uma pessoa acharia, quantos ela acha?".

## Segunda lição: a régua precisa ser ensinada por gente

O Nubank publicou no KDD 2026, um congresso com revisão por pares, como constrói e mede os agentes de IA do atendimento para uma base de mais de 100 milhões de clientes [1]. Aqui tem uma diferença importante: o "juiz" de IA avaliava conversas de um agente de IA, não de atendentes humanos. Mas a lição sobre a régua serve igual.

Antes de confiar no juiz, eles calibraram contra gente. Três analistas de operação marcavam cada caso com "sim" ou "não" e escreviam o porquê. Valia o voto da maioria [1]. Os conjuntos tinham de 90 a 888 casos por critério, e o texto diz que poucas centenas de exemplos bem marcados bastam para montar uma boa avaliação [1].

O dado que mais me chamou atenção está na Tabela 2 [1]. Num dos critérios (verificar o dado que o cliente informou), a instrução escrita à mão pelo time acertou 68,88%. Chutar sempre a resposta mais comum acertaria 77,78%. Ou seja: a instrução feita direto, por gente competente, ficou pior que não fazer nada. Depois de ajustada de forma automática com as explicações dos analistas, chegou a 88,89% [1].

<figure class="fig">
  <img src="fig2.png" alt="Figura 2: acerto do avaliador de IA do Nubank em quatro critérios, antes e depois do ajuste.">
  <figcaption><b>Figura 2: instrução escrita à mão não basta.</b> Acerto do avaliador de IA contra a marcação de três analistas, em quatro critérios, média de cinco rodadas. Cinza: chutar sempre a resposta mais comum. Laranja: instrução escrita pelo time. Azul: instrução ajustada com os exemplos e as explicações dos analistas. No critério E2, a instrução à mão ficou abaixo do chute. Fonte: Gupta et al. (2026), Nubank, KDD 2026, Tabela 2 [1]. Ressalva: o avaliador julgava conversas de um agente de IA, não de atendentes; empresa muito maior que uma PME.</figcaption>
</figure>

Tem outro número que diz muito. Com a instrução feita à mão, dois modelos diferentes (GPT-4.1 e GPT-5) quase não concordavam entre si: kappa de 0,109, numa escala em que 1 é concordância total [1]. Depois do ajuste, GPT-4.1 e GPT-4o chegaram a 0,895 [1]. Leitura de dono: quando a régua está mal escrita, cada modelo inventa a sua. Quando a régua está bem escrita, o modelo importa menos.

A Salesforce chegou num ponto parecido por outro caminho [4]. Testou um modelo do Google dando nota a conversas de voz, contra três avaliadores humanos, em 209 sessões e 8 critérios. Em 6 dos 8 critérios, a IA ficou a no máximo 1 ponto da média humana em 60% a 92% das sessões [4]. Mas em dois critérios nem os humanos concordavam entre si: correlação de 0,11 e 0,17 [4]. Os autores dizem com todas as letras que o problema ali era a régua, não a IA [4]. Normalmente, quando a equipe discorda sobre o que é "bom atendimento", a IA não resolve essa discordância. Ela só repete a confusão mais rápido.

E um detalhe para quem pensa em trocar de modelo: quando eles trocaram o modelo por outro da mesma família, a ordem das notas se manteve, mas o nível caiu. Em dois critérios, a concordância dentro de 1 ponto despencou para 34,9% e 37,3% [4]. A recomendação deles é refazer a conferência numa amostra pequena sempre que o modelo mudar [4].

## Terceira lição: a IA só acha o que a régua tem onde anotar

O estudo mais desconfortável é o menor. A Lumivate, uma startup de Singapura, mediu o juiz de IA do próprio agente de pedidos de café contra a revisão humana de todas as conversas [3]. O juiz pegou 2 de 9 padrões de problema num lote, 22%, com intervalo de 6,3% a 54,7% porque a amostra é pequena [3]. Noutro lote de 100 conversas, o portão automático não marcou nenhuma como falha, e a revisão humana achou 23 defeitos [3].

O motivo é o que eu acho mais útil para o dono. O juiz não era cego. Em 125 de 220 rodadas ele chegou a escrever, em texto livre, que suspeitava de um problema [3]. Mas a ficha dele só tinha três categorias: intenção, tom de marca e personalização. Não tinha onde registrar "esqueceu o que estava no carrinho" ou "não pediu confirmação antes de fechar o pedido". Então 113 de 114 desses avisos foram parar em "tom de marca", e nenhum virou alerta [3].

É uma pré-publicação, de uma empresa pequena, sem revisão por pares, e avaliando um robô, não gente. Mas a lição é de gestão, não de tecnologia. Se a sua ficha de conferência não tem a pergunta "o prazo prometido foi cumprido?", nenhuma IA vai achar prazo descumprido.

A equipe da UC Berkeley já tinha visto esse fenômeno em 2024, com nove profissionais que montavam avaliações de IA [6]. Eles deram um nome: deriva de critério. A pessoa precisa de critério para dar nota, mas só descobre o critério certo dando nota [6]. Ao ler as respostas, os participantes queriam acrescentar critérios novos e reinterpretavam os antigos [6]. Quer dizer: a régua não nasce pronta na cabeça do gestor. Ela aparece lendo as conversas. Por isso a primeira leitura é de gente.

## Quarta lição: olhar o padrão, não só a nota de cada um

A Anthropic publicou em 2024 como usa a própria IA para ler conversas em massa sem que alguém leia o texto bruto, o sistema que eles chamam de Clio [5]. É material de laboratório de fronteira, e serve de referência de método. Eles analisaram um milhão de conversas, com camadas de privacidade, para achar padrões de uso [5].

Dois números me interessam. Numa revisão manual de 200 conversas, 96% dos resumos feitos pela IA estavam corretos [5]. A falha mais comum: conversas longas, com vários assuntos, em que o resumo deixava parte dos pedidos de fora [5]. E num conjunto de 19.476 conversas sintéticas com temas conhecidos, o sistema reconstruiu as categorias com 94% de acerto [5].

Mesmo assim, a própria Anthropic escreve que o resultado do Clio é ponto de partida para investigar, que precisa de validação antes de virar decisão, e que agir de forma automática só com base nele exigiria análise mais rigorosa e supervisão humana [5]. Quem fez a ferramenta mais sofisticada do grupo pede para não decidir sozinho com ela.

Para o dono, a tradução é esta. A IA é muito boa em juntar padrão: "30% das reclamações de troca são sobre a mesma peça". É mais arriscada para dar nota individual a um atendente. A Tramontina, pelo que contou à Exame, usa a análise para achar dificuldade que se repete no produto [7]. Esse é o uso de menor risco.

## O que a gente faz na segunda-feira

Voltando à distribuidora da abertura, ainda hipotética, o teste fica assim:

- **Tarefa:** 30 conversas de WhatsApp já encerradas na semana passada, de um tipo só (orçamento, prazo ou troca).
- **Quem faz:** a pessoa que cuida do atendimento. O dono olha o resultado.
- **Régua:** 5 perguntas de sim ou não, cada uma com um exemplo de "sim" e um de "não". Por exemplo: respondeu o que o cliente perguntou? Prometeu prazo? O prazo existia no sistema?
- **Primeiro, gente:** a pessoa marca as 30 na mão. Anota quanto tempo levou e o que quis acrescentar na régua enquanto lia (é a deriva de critério [6], e é bem-vinda).
- **Depois, a IA:** a IA da conta corporativa marca as mesmas 30, com as mesmas perguntas. Tire nome, CPF e telefone antes de colar.
- **O que medir:** dos problemas que a pessoa achou, quantos a IA também achou. Quantos a IA inventou. Quanto tempo levou a conferência. E olhe à parte só as conversas com problema, porque é ali que o acerto engana [2].
- **Degrau de autonomia:** o primeiro, **sugere**. A IA não fala com o cliente e não dá nota a ninguém sem uma pessoa ler.

Se a IA achar a maior parte do que a pessoa achou, dá para subir: ela lê todas as conversas da semana e separa as suspeitas, e a pessoa confere só essas, mais uma amostra das que a IA aprovou. Se não achar, o problema quase sempre está na régua, não no modelo [1][4].

Duas ressalvas antes de começar. Conversa de cliente tem dado pessoal, e a LGPD pede base legal e o mínimo de dado necessário. E dar nota a atendente com IA mexe com a equipe. Comece usando para achar problema de processo, não para punir pessoa.

## O que eu levo desses seis papers

A IA lê todas as conversas. Isso é real, é barato, e libera muito tempo de gente. Mas nos dois estudos brasileiros a régua que funcionou passou primeiro por gente: três analistas no Nubank [1], quatro meses de ajuste no Equatorial [2]. E mesmo assim o caso raro, o que mais importa, é onde ela mais erra [2][3].

O que decide o resultado não é o modelo. É a régua do que é erro, escrita a partir de conversa real, e uma amostra conferida por gente de tempos em tempos. Faz sentido?

Na sua empresa, se você pedisse hoje para alguém escrever as cinco perguntas que definem um bom atendimento, sairia a mesma lista da cabeça do vendedor, da gerente e de você?

<p class="refnota"><b>Nota do que ficou de fora.</b> Levantei oito papers e entraram seis. Ficaram de fora: (a) Abdulhalim, Kim, Ofek, Shalev e Tron, "Deep learning in the service of customer service: the value of AI-enabled timely performance feedback" (International Journal of Research in Marketing, 2026), um experimento de campo com feedback de IA para atendentes; o SSRN bloqueou o texto integral para leitura automática e eu só li o resumo, então não cito número. (b) Aghabeigiha, "Automated Multi-Dimensional Quality Scoring for Customer Service Operations Using Large Language Models" (SSRN, 2026), autor único, numa plataforma de entrega de comida em 18 mercados; também só consegui ler o resumo. O caso do Banco PAN (100% das interações monitoradas, segundo a empresa) e o da Tramontina [7] são relatos das empresas, sem estudo publicado, e por isso aparecem só como contexto.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Os PDFs de [1] a [6] foram baixados e lidos em 5/12/2026: integralmente [2] e [3]; resumo, método, resultados e limitações de [1], [4], [5] e [6]. O item [7] é reportagem lida na web.</p>

<p class="ref" id="ref-1">[1] Gupta, Aman, Kevin Rossell, Edesio Alcobaça, Jose Chrystian Lima Pacheco, Carolina Baptista de Lima, Shao Tang, Luiz Paulo Rabachini, Luis Moneda, Herbert Fei, Daniel Silva, and Rohan Ramanath. 2026. "Building Customer Support AI Agents at 100M-User Scale: An Evaluation-Driven Framework." Nubank. In Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '26), August 2026. Peer-reviewed conference paper; arXiv:2606.08867v2, June 13, 2026. <a href="https://arxiv.org/abs/2606.08867">https://arxiv.org/abs/2606.08867</a> (DOI: <a href="https://doi.org/10.1145/3770855.3818332">10.1145/3770855.3818332</a>)</p>
<p class="ref" id="ref-2">[2] Menezes, Matheus, Ilana Santos, and Lucas Pinheiro. 2026. "Evaluating Customer Service with Large Language Models: A Case Study." Institute of Science and Technology Grupo Equatorial and Grupo Equatorial, São Luís, Brazil. In Proceedings of the 18th International Conference on Agents and Artificial Intelligence (ICAART 2026), Volume 3, pages 2201-2208. SCITEPRESS. Conference paper. <a href="https://doi.org/10.5220/0013975500004052">https://doi.org/10.5220/0013975500004052</a> (PDF: <a href="https://www.scitepress.org/Papers/2026/139755/139755.pdf">link</a>)</p>
<p class="ref" id="ref-3">[3] Zhang, Sawyer, Alexander Wang, and Sophie Lei. 2026. "Catching One in Five: LLM-as-Judge Blind Spots in Production Multi-Turn Transaction Agents." Lumivate (Lumi). arXiv:2606.10315v1 [cs.CL], June 9, 2026. Preprint, not peer reviewed. <a href="https://arxiv.org/abs/2606.10315">https://arxiv.org/abs/2606.10315</a></p>
<p class="ref" id="ref-4">[4] Sayyad, A., J. Emmons, S. Jones, T. Lin, and H. Krishnan. 2026. "A Reliability Assessment of LALM Audio Judges for Full-Duplex Voice Agents." Salesforce Applied AI Research. arXiv:2607.07985v1 [cs.CL], July 8, 2026. Preprint by a software vendor, not peer reviewed. <a href="https://arxiv.org/abs/2607.07985">https://arxiv.org/abs/2607.07985</a></p>
<p class="ref" id="ref-5">[5] Tamkin, Alex, Miles McCain, Kunal Handa, Esin Durmus, Liane Lovitt, Ankur Rathi, et al. 2024. "Clio: Privacy-Preserving Insights into Real-World AI Use." Anthropic. arXiv:2412.13678v1 [cs.CY], December 18, 2024. Frontier lab technical report, not peer reviewed. <a href="https://arxiv.org/abs/2412.13678">https://arxiv.org/abs/2412.13678</a></p>
<p class="ref" id="ref-6">[6] Shankar, Shreya, J.D. Zamfirescu-Pereira, Björn Hartmann, Aditya G. Parameswaran, and Ian Arawjo. 2024. "Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences." UC Berkeley and Université de Montréal. ACM Symposium on User Interface Software and Technology (UIST 2024); arXiv:2404.12272, April 18, 2024. Qualitative user study with nine practitioners. <a href="https://arxiv.org/abs/2404.12272">https://arxiv.org/abs/2404.12272</a></p>
<p class="ref" id="ref-7">[7] Exame. 2026. "Tramontina põe IA para revisar conversas em operação de 535 mil contatos por ano." Exame, December 1, 2026. Press report based on company data. <a href="https://exame.com/inteligencia-artificial/tramontina-ia-avaliacao-atendimento/">https://exame.com/inteligencia-artificial/tramontina-ia-avaliacao-atendimento/</a></p>

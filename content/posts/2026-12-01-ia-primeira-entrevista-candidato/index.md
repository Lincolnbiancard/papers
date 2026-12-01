---
title: "A IA pode fazer a primeira entrevista do candidato na minha empresa?"
date: 2026-12-01
author: "Lincoln Biancardi"
summary: "Uma empresa de atendimento no Brasil pôs um agente de IA para fazer a primeira entrevista das vagas operacionais e diz que a contratação caiu de 22 para 16 dias. Cinco estudos mostram onde isso ajuda, onde atrapalha e por que a decisão continua com gente."
description: "Compilado autoral sobre IA na triagem e na primeira entrevista de candidatos a vagas operacionais, com dois experimentos de campo, um estudo com dados reais de uma plataforma de empregos, uma auditoria de 14 modelos de IA e um estudo sobre currículo escrito por IA, com referências."
tags: ["RH", "recrutamento", "triagem", "decisão humana", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de cinco estudos, com as referências numeradas no fim. Dois são experimentos de campo com candidatos de verdade, um usa dados reais de uma plataforma de empregos, um é uma auditoria de modelos de IA e um analisa uma plataforma de freelancers. Nenhum foi revisado por pares até agora: são working papers e pré-publicações. Também cito um caso brasileiro contado pela própria empresa. Cada número tem a ressalva de onde veio.</p>

Imagina uma distribuidora de alimentos com 120 funcionários. *(Cena hipotética, inventada para ilustrar.)* Abriu vaga de auxiliar de expedição. Em dois dias chegaram 300 currículos pelo WhatsApp do RH, que é uma pessoa só. Ela lê os primeiros 40 com atenção. Os outros, ela passa o olho. O gerente da logística entrevista quem ela separar, no corredor, entre uma carga e outra. Cada entrevista sai de um jeito. Três semanas depois, a vaga ainda está aberta.

Aí aparece a pergunta: a IA pode fazer essa primeira conversa?

Sincero contigo: eu tinha um pé atrás. Contratar é decidir sobre a vida de alguém. Então fui atrás do que os estudos dizem. E o que eu achei é mais interessante do que eu esperava, para os dois lados.

## De onde veio o assunto

Em 10/11, a Cajuína publicou uma entrevista com a TP, antiga Teleperformance, que tem mais de 28 mil funcionários no Brasil [[6]](#ref-6). Desde abril, o candidato a vaga operacional de atendimento se inscreve e recebe um link para uma entrevista conduzida por um agente de IA. Segundo a empresa, foram 13.856 entrevistas, e o tempo médio de contratação caiu de 22 para 16 dias.

Três coisas me chamaram a atenção na fala do vice-presidente da TP.

Primeiro, o limite está escrito. A IA apoia a pré-seleção, mas não decide quem será contratado. As etapas seguintes e a decisão final ficam com recrutadores e gestores.

Segundo, a escolha de onde usar. A ferramenta entra onde tem muito candidato e requisito claro, que é a vaga operacional. Liderança, especialista e área corporativa continuam com o recrutador.

Terceiro, o aprendizado que ele mesmo conta: funciona melhor quando é construída junto com quem recruta.

É número da própria empresa, sem auditoria, e a TP é muito maior que a empresa de quem me lê. Na mesma linha, a Gupy disse à Exame, em setembro, que a triagem da rede de farmácias Panvel caiu de 18 para 10 dias no primeiro mês com a triagem pelo WhatsApp [[7]](#ref-7). É número de fornecedor, de outra empresa grande.

Então a pergunta certa não é "funciona na TP?". É: existe estudo sério, com grupo de comparação, sobre isso?

## O maior experimento até agora

Existe. E, por coincidência, numa empresa do mesmo grupo.

Brian Jabarian, de Carnegie Mellon, e Luca Henkel, da Erasmus University Rotterdam, fizeram um experimento com 70.884 candidaturas para vagas de atendimento de entrada nas Filipinas [[1]](#ref-1). O parceiro foi a PSG Global Solutions, empresa de recrutamento que é subsidiária da Teleperformance. Das candidaturas, 67.056 eram elegíveis e foram sorteadas. Uma parte foi entrevistada por um recrutador. Outra parte, por um agente de voz de IA, com o mesmo roteiro. Uma terceira parte escolheu com quem queria falar.

O ponto mais importante do desenho: em todos os casos, quem avaliou a entrevista e decidiu a contratação foi um recrutador. A IA só fez a conversa.

O resultado:

- Receberam oferta 8,70% dos entrevistados pelo recrutador e 9,73% dos entrevistados pela IA. É 12% a mais.
- Começaram no emprego 5,65% contra 6,71%.
- Seguiam empregados um mês depois 4,98% contra 5,89%. É 18% a mais, e a diferença se manteve até quatro meses.
- Num subgrupo de contratados com dados de desempenho, não houve diferença relevante na produtividade, medida pelo tempo de atendimento, pela nota do cliente e pela nota de qualidade da empresa.

<figure class="fig">
<img src="fig1.png" alt="Figura 1: oferta 8,70 contra 9,73; começou no emprego 5,65 contra 6,71; empregado após um mês 4,98 contra 5,89, recrutador contra IA.">
<figcaption><b>Figura 1: a IA fez a conversa, a pessoa decidiu.</b> Porcentagem dos candidatos sorteados para cada tipo de entrevista. Fonte: Jabarian e Henkel, arXiv:2607.28222 [1]. Vagas de atendimento de entrada nas Filipinas. Working paper, sem revisão por pares.</figcaption>
</figure>

Por que a IA foi melhor? Os autores leram as transcrições. A IA seguiu o roteiro com mais disciplina e fez a entrevista de um jeito mais parecido de um candidato para o outro, sem deixar de fazer perguntas de acompanhamento. O recrutador fazia mais perguntas extras, mas muitas vezes onde a resposta já estava boa. Eles chamam isso de "variância controlada". Eu traduzo assim: todo candidato passou pela mesma régua.

Teve mais coisa que eu não esperava. Quando podiam escolher, 78% dos candidatos escolheram a IA. A nota de recomendação da empresa foi quase igual nos dois grupos. A única queixa clara foi que a conversa com a IA pareceu menos natural. E um alerta: quem escolheu a IA tirou nota um pouco menor nas provas de língua e de raciocínio (3,14 contra 3,37 de 6, e 47,54 contra 49,77 de 100). Ou seja, deixar o candidato escolher muda quem vai para cada lado.

As ressalvas são sérias. É um país, um tipo de vaga e uma empresa de recrutamento em escala, com dezenas de recrutadores. Os próprios autores dizem que funciona onde dá para escrever antes o que importa na vaga e onde a diferença entre entrevistadores é ruído, não informação. E tem um conflito que eles mesmos declaram: depois da coleta dos dados, Jabarian aceitou um cargo não remunerado de economista-chefe na PSG.

Se quiser ouvir o autor explicando, a Chicago Booth Review gravou com ele:

{{< youtube id="oiRA5fK0708" title="Are AI interviews better? (Chicago Booth Review)" >}}

## Onde a coisa desanda

Agora o outro lado. Nem toda "entrevista por IA" é a mesma coisa.

Mallory Avery, Edwin Ip, Andreas Leibbrandt e Joseph Vecci fizeram outro experimento, com mais de 3.000 candidatos a vagas de tecnologia nos Estados Unidos [[2]](#ref-2). Uma parte recebeu um link para gravar respostas em áudio ou vídeo, sem ninguém do outro lado, e as respostas foram avaliadas por recrutadores e por uma ferramenta comercial de IA usada por grandes empresas americanas. Outra parte foi chamada para entrevista ao vivo por vídeo. E um grupo de controle só precisava confirmar interesse.

No controle, 85% seguiram no processo. Na entrevista ao vivo, 68%. Na entrevista gravada, 40%. Mais da metade de quem seguiria simplesmente desistiu. E desistiram também os mais qualificados. As mulheres completaram 5,1 pontos a menos que os homens. Num experimento complementar, a explicação mais provável foi a sensação de que o processo é mais concorrido e menos justo.

<figure class="fig">
<img src="fig2.png" alt="Figura 2: seguiram no processo 85% no controle, 68% na entrevista ao vivo e 40% na entrevista gravada.">
<figcaption><b>Figura 2: o link para gravar respostas espanta candidato.</b> Porcentagem de candidatos que seguiram no processo seletivo. Fonte: Avery, Ip, Leibbrandt e Vecci, Exeter Discussion Paper 26/02 e CESifo WP 12573 [2]. Vagas de tecnologia nos EUA. O grupo ao vivo teve só 94 pessoas. Working paper, sem revisão por pares.</figcaption>
</figure>

O curioso é que, no mesmo estudo, a nota da IA previu melhor que a nota humana quem conseguiu emprego nos 12 meses seguintes. A IA avaliou bem. O problema foi o formato, que afastou gente boa antes de chegar à avaliação.

Juntando com o estudo anterior: nas Filipinas, a IA conversava ao vivo, por voz, e os autores não acharam sinal de rejeição, nem na aceitação da oferta nem na nota de recomendação. Nos Estados Unidos, o candidato falava sozinho para uma câmera, e mais da metade foi embora. São vagas, países e públicos diferentes, então não dá para comparar direto. Mas a lição prática para mim é clara. Antes de pensar na IA, pense em como o candidato vai se sentir do outro lado.

E tem uma terceira peça. Anaïs Galdin, de Dartmouth, e Jesse Silbert, de Princeton, estudaram propostas de trabalho numa plataforma grande de freelancers [[5]](#ref-5). Antes do ChatGPT, a proposta caprichada, escrita sob medida para a vaga, indicava quem ia se esforçar e entregar. Depois, esse sinal quase sumiu, porque qualquer um gera um texto caprichado em segundos. Na simulação deles, sem esse sinal, os melhores 20% seriam contratados 19% menos, e os piores 20%, 14% mais.

Faz sentido? O currículo bonito e a mensagem bem escrita no WhatsApp dizem cada vez menos. O que volta a valer é a pergunta concreta, igual para todos, sobre o que a pessoa já fez.

## E o viés?

Essa é a pergunta que todo dono conservador faz, e com razão. A IA discrimina?

O estudo com melhor dado real que eu encontrei é de Silvia Barbareschi (UC Berkeley), Angelica Bozzi (Imperial College) e Francesca Miserocchi (Tilburg) [[3]](#ref-3). Uma plataforma italiana de empregos no setor de hotelaria e restaurantes faz a triagem para milhares de empregadores. Em 2025, ela passou essa triagem de pessoas para um modelo de IA, com a mesma régua escrita. São cerca de 320 mil candidaturas para 4.949 vagas de 1.433 empregadores, com avaliações feitas inclusive pelo WhatsApp.

O que eles acharam:

- Os triadores humanos discriminavam. Na mesma vaga, candidatos com nome de imigrante tinham 27,4% menos chance de ir para a lista curta, mesmo parecidos em tudo que o triador via.
- Rodando a IA nas mesmas candidaturas, a penalidade caiu 63%.
- IA e pessoas discordaram muito. Dos candidatos escolhidos por pelo menos um dos dois, só 33,1% foram escolhidos pelos dois.
- Quando parte da decisão passou para a IA, a diferença de contratação por origem praticamente sumiu, a lista curta saiu 1,33 dia mais rápido e não houve piora na satisfação dos empregadores.
- Mas a penalidade por idade, que a IA tinha tirado na triagem, voltou na hora em que o empregador escolheu.

A frase dos autores que eu guardaria: a IA pode tirar a discriminação de quem faz a triagem, mas não a que está na preferência de quem contrata.

Só que não dá para concluir que "a IA é justa". Zhenyu Gao, Wenxi Jiang e Yutong Yan, da Universidade Chinesa de Hong Kong, testaram 14 modelos de IA com pares de currículos iguais, mudando só o nome [[4]](#ref-4). O modelo de 2023, o GPT-3.5, favoreceu nomes associados a brancos em 2,12 pontos e homens em 1,92 ponto. Os modelos de 2024 em diante não mostraram diferença ou passaram a favorecer o outro lado, em até 3,01 pontos por raça e até 5,80 pontos a favor de mulheres. O viés mudou de direção conforme a versão do modelo.

Para mim, isso diz duas coisas. A IA não é neutra, ela tem o viés da versão que você está usando. E esse viés muda quando o fornecedor atualiza o modelo, sem te avisar. Por isso não adianta o vendedor dizer que a ferramenta "não tem viés". Quem precisa conferir é você, com os seus candidatos.

Esses testes são com nomes americanos, vagas americanas e uma pergunta de sim ou não. Ninguém testou isso com nomes brasileiros, sotaque nordestino em áudio ou vaga de expedição no interior. Fica como alerta, não como medida.

## O que muda na segunda

Primeiro, onde os estudos concordam. A IA ajuda quando a vaga tem muito candidato e requisito que dá para escrever antes. O ganho vem de fazer a mesma pergunta, do mesmo jeito, para todo mundo. E nos estudos com resultado bom, a decisão final continuou com uma pessoa.

Onde discordam: no formato. Conversa ao vivo com a IA, por voz, não mostrou rejeição. Link para gravar resposta sozinho espantou mais da metade. E no viés, o resultado depende do modelo, da versão e de como o teste foi feito.

O que não está provado:

- Que o 22 para 16 dias da TP vale para uma empresa de 120 pessoas. É número da empresa, sem grupo de comparação.
- Que algum desses resultados vale no Brasil, em português, com candidato mandando áudio no WhatsApp.
- Que a IA, sozinha, possa eliminar candidato com segurança. O estudo italiano fez isso para nota muito baixa, mas na Itália, e com uma plataforma especializada. Aqui, a LGPD dá ao titular o direito de pedir revisão de decisão tomada só por tratamento automatizado que afete seus interesses, inclusive as que definem o perfil profissional (art. 20) [[8]](#ref-8).

Agora volto à distribuidora da abertura, ainda hipotética.

- **Tarefa:** a próxima vaga operacional que tiver mais de 50 candidatos.
- **Quem faz:** a pessoa do RH, com o gestor da área. O dono aprova o roteiro.
- **O roteiro:** o gestor e o RH escrevem 6 perguntas e, ao lado de cada uma, o que conta como resposta boa e o que elimina de verdade (por exemplo, disponibilidade de horário ou CNH, quando a vaga exige). Isso é a régua. Sem régua, não tem teste.
- **Ferramenta:** a IA da conta corporativa da empresa. Os candidatos respondem as 6 perguntas por escrito ou em áudio, pelo canal que a empresa já usa. A IA organiza as respostas numa planilha, uma linha por candidato, com a nota de cada pergunta segundo a régua e o trecho da resposta que justifica a nota. Uma precaução minha, que nenhum estudo testou: a planilha que a IA lê vai sem nome, sem foto e sem idade, só com um número.
- **A conferência:** o RH lê todas as linhas, não só as melhores. Separa quem vai para a entrevista com o gestor. Ninguém é eliminado pela IA. Nas primeiras vagas, o RH também confere 10 candidatos que a IA pôs no fim da lista, sorteados.
- **O que medir, antes e depois:** dias da abertura da vaga até a primeira entrevista; horas do RH por vaga; quantos candidatos desistiram no meio; quantos contratados seguem na empresa depois de 30 e de 90 dias; e, nos 10 sorteados do fim da lista, quantos o RH teria chamado.
- **Degrau de autonomia:** o segundo, **prepara com aprovação**. A IA organiza e sugere. A pessoa decide quem segue. Eu não subiria para o terceiro degrau nessa área, nem depois de dar certo.

Um cuidado de formato, tirado do estudo americano: evite mandar o candidato gravar vídeo sozinho logo no começo. Pergunta curta, no canal que ele já usa, e retorno rápido de que ele passou de fase.

E um cuidado de LGPD: currículo e resposta de candidato são dados pessoais. Só conta corporativa, com a opção de não treinar com os dados, acesso restrito e prazo para apagar o que não for usado.

No fim, o que esses estudos me mostraram é que a IA não ganhou porque é mais esperta que o recrutador. Ganhou porque fez a mesma entrevista para todo mundo. Isso, a gente consegue começar a fazer até sem IA, escrevendo a régua. A IA só ajuda a aplicar a régua em 300 candidatos sem cansar.

Na sua empresa, dois candidatos à mesma vaga hoje passam pela mesma entrevista?

<p class="refnota"><b>Nota do que ficou de fora.</b> Fiz a busca a partir do caso da TP, que não publicou estudo próprio; o experimento [1] foi feito numa subsidiária do mesmo grupo, nas Filipinas. Entraram cinco. Ficaram de fora: (a) Meister e colegas, da Microsoft Research (NeurIPS 2026), que reproduziram 36 estudos de viés em triagem com IA e viram a conclusão virar em cerca de 22% das vezes só por mudar o desenho do teste, porque só consegui ler o resumo, não o texto integral; (b) Keita e colegas (arXiv, 27/11/2026), sobre pistas de identidade no currículo mudando a estimativa de salário feita por IA, porque trata de salário de vagas americanas, longe da triagem operacional; (c) Ashlagi, Johari, Kleinberg e Murthy (arXiv, setembro de 2026), porque é um modelo teórico, ainda rascunho preliminar; (d) um working paper do NBER de maio de 2026 sobre filtros de IA por diploma (w35192), porque o site recusou o acesso e não consegui ler; (e) Dell'Acqua (Harvard Business School), sobre recrutadores que relaxam quando a IA parece boa, porque já entrou no compilado de 30/11.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Todos os PDFs foram lidos nas versões indicadas. O estudo [2] foi lido na versão do discussion paper da University of Exeter (25 de março de 2026), que é a mesma do CESifo Working Paper.</p>

<p class="ref" id="ref-1">[1] Jabarian, Brian, and Luca Henkel. 2026. "Voice AI in Firms: A Natural Field Experiment on Automated Job Interviews." arXiv:2607.28222, v2 September 11, 2026. Carnegie Mellon University e Erasmus University Rotterdam; dados da PSG Global Solutions, subsidiária da Teleperformance. Working paper com experimento de campo pré-registrado (AEA RCT Registry 15385), sem revisão por pares; um autor aceitou cargo não remunerado na empresa parceira após a coleta. <a href="https://arxiv.org/abs/2607.28222">https://arxiv.org/abs/2607.28222</a></p>
<p class="ref" id="ref-2">[2] Avery, Mallory, Edwin Ip, Andreas Leibbrandt, and Joseph Vecci. 2026. "A Brave New World of Hiring: A Natural Field Experiment on How Asynchronous Interviews and AI Assessment Reshape Recruitment." CESifo Working Paper No. 12573 e University of Exeter Discussion Paper 26/02, version March 25, 2026. Monash University e University of Exeter. Working paper com experimento de campo, sem revisão por pares. <a href="https://doi.org/10.65864/xfhmwm34h6">https://doi.org/10.65864/xfhmwm34h6</a>. Cópia do PDF: <a href="https://exetereconomics.github.io/RePEc/dpapers/DP2602.pdf">https://exetereconomics.github.io/RePEc/dpapers/DP2602.pdf</a></p>
<p class="ref" id="ref-3">[3] Barbareschi, Silvia, Angelica Bozzi, and Francesca Miserocchi. 2026. "Humans, Generative AI, and Disparities in Access to Employment." Job market paper, November 10, 2026. UC Berkeley, Imperial College London e Tilburg University. Working paper com dados administrativos de uma plataforma italiana de empregos, sem revisão por pares. <a href="https://silviabarbareschi.com/Barbareschi_JMP.pdf">https://silviabarbareschi.com/Barbareschi_JMP.pdf</a></p>
<p class="ref" id="ref-4">[4] Gao, Zhenyu, Wenxi Jiang, and Yutong Yan. 2026. "Can LLMs Hire Fairly? Racial Bias in Resume Screening." arXiv:2606.28978, June 2026; também SSRN 7009038. CUHK Business School, The Chinese University of Hong Kong. Pré-publicação (preprint), sem revisão por pares confirmada. <a href="https://arxiv.org/abs/2606.28978">https://arxiv.org/abs/2606.28978</a></p>
<p class="ref" id="ref-5">[5] Galdin, Anaïs, and Jesse Silbert. 2025. "Making Talk Cheap: Generative AI and Labor Market Signaling." arXiv:2511.08785, November 11, 2025; também SSRN 5735785. Dartmouth College (Tuck) e Princeton University. Job market paper, sem revisão por pares. <a href="https://arxiv.org/abs/2511.08785">https://arxiv.org/abs/2511.08785</a></p>
<p class="ref" id="ref-6">[6] Loureiro, Michele. 2026. "Como a TP reduziu em 27% o tempo de contratação com inteligência artificial." Cajuína, November 10, 2026. Entrevista com a empresa; números informados por ela, sem auditoria. <a href="https://cajuina.org/principais/como-faz/tp-uso-de-ia/">https://cajuina.org/principais/como-faz/tp-uso-de-ia/</a></p>
<p class="ref" id="ref-7">[7] Branco, Leo. 2026. "'Tecnologia virou ponto de partida': a aposta da Gupy em agentes de IA para o RH." Exame, September 9, 2026. Números do caso Panvel informados pela Gupy, fornecedora. Material com dado de fornecedor. <a href="https://exame.com/negocios/tecnologia-virou-ponto-de-partida-a-aposta-da-gupy-em-agentes-de-ia-para-o-rh/">https://exame.com/negocios/tecnologia-virou-ponto-de-partida-a-aposta-da-gupy-em-agentes-de-ia-para-o-rh/</a></p>
<p class="ref" id="ref-8">[8] Brasil. 2018. Lei nº 13.709, de 14 de agosto de 2018 (Lei Geral de Proteção de Dados Pessoais), art. 20, com redação dada pela Lei nº 13.853, de 2019. Texto legal. <a href="https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm">https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm</a></p>

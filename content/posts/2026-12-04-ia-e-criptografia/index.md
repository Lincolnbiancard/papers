---
title: "Preciso me preocupar com a criptografia da minha empresa por causa da IA?"
date: 2026-12-04
author: "Lincoln Biancardi"
summary: "O cuidado da semana. Uma IA achou um caminho teórico contra a matemática de padrões novos de criptografia, a NSA mandou acelerar a troca e o Chrome marcou uma data. Seis fontes técnicas mostram o que é fato, o que é teoria e o que o dono de uma empresa de 20 a 300 pessoas pode perguntar na segunda-feira, sem pânico."
description: "Compilado autoral sobre os quatro papers de criptografia de reticulados publicados pela Anthropic em 30/11/2026, a avaliação independente do CIRG, a estimativa do Google Quantum AI para quebrar RSA, os padrões e o calendário do NIST e o aviso do Chrome, e o que isso muda para uma PME."
tags: ["cuidado da semana", "criptografia", "segurança", "inventário", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de seis fontes técnicas, com as referências numeradas no fim. Quatro são papers ou avaliações técnicas (três de empresas que vendem IA e computação, Anthropic e Google, e uma de um grupo independente de criptógrafos), duas são publicações oficiais do NIST, o instituto de padrões dos EUA, e há ainda comunicados e reportagens de apoio. Nenhum dos papers novos foi revisado por pares ainda. Cada número tem a ressalva de onde veio. Eu não sou criptógrafo. Li o que dá para um dono ler e marquei o que não deu.</p>

Imagina uma transportadora com 120 funcionários. *(Cena hipotética, inventada para ilustrar.)* O dono abre o celular na quinta de manhã e lê que "a IA quebrou a criptografia". O bitcoin caiu mais de 10% no mesmo dia. Ele liga para o responsável de TI e pergunta: "o nosso sistema está seguro?". A resposta é "acho que sim". Os dois sabem que "acho que sim" não é uma resposta.

Sincero contigo: essa dúvida é legítima, mas a manchete errou o tamanho. Ninguém demonstrou que a criptografia que protege o Pix, o WhatsApp ou o sistema da empresa foi quebrada. O que aconteceu é mais útil para o dono do que a manchete: o prazo para trocar a criptografia ficou menor, e quem não sabe onde ela está não consegue planejar a troca.

## O que aconteceu em quatro dias

Na segunda, 30/11, a Anthropic publicou quatro papers de matemática sobre uma família de problemas chamada reticulados (*lattices*, em inglês). É a base de dois padrões novos de criptografia, o ML-KEM e o ML-DSA, que o NIST padronizou em 2024 para resistir a computadores quânticos [5]. Os resultados foram achados por um modelo de IA ainda não lançado, segundo a empresa, e compartilhados antes com um grupo de criptógrafos externos e com o governo dos EUA [1][3].

Na quarta, 2/12, a NSA, junto com a CISA e o escritório de cibersegurança da Casa Branca, mandou os donos e fornecedores de sistemas de segurança nacional acelerarem a migração para criptografia pós-quântica. O comunicado diz que as descobertas de laboratórios de IA "impactam" alguns sistemas em uso, e o texto reproduzido pela CNBC e por O Globo diz também que elas não representam ameaça imediata e generalizada [7].

Na quinta, 3/12, o NIST disse que continua confiante nos padrões pós-quânticos, mas pediu que as organizações acelerem a migração e anunciou que vai publicar um calendário de substituição mais agressivo [8]. No mesmo dia, o time de segurança do Chrome avisou que, a partir de 15/03/2027, o navegador vai deixar de confiar em autoridades certificadoras que usam chave ECDSA P-256. Os visitantes de sites com certificado ligado a uma delas verão uma tela de aviso cheia [9]. E a Cloudflare, que mantém uma parte enorme da infraestrutura da internet, adiantou de 2029 para 2027 a data em que quer estar toda pós-quântica [10].

<figure class="fig">
  <img src="fig1.png" alt="Figura 1: linha do tempo de 30/11/2026 a 2035.">
  <figcaption><b>Figura 1: o calendário ficou mais curto, a ameaça prática continua sem prova.</b> Em azul, o que aconteceu entre 30/11 e 3/12/2026. Em laranja, datas anunciadas: o Chrome para 15/03/2027 [9]; o NIST, no relatório final IR 8547 (outubro de 2026), passa a classificar RSA e curvas elípticas como "depreciados" depois de 2030 e a proibi-los depois de 2035 [6]. As datas do NIST valem para padrões e sistemas do governo americano e servem de referência para o mercado.</figcaption>
</figure>

## O que os papers dizem de verdade

O texto principal da Anthropic tem 283 páginas [1]. Li o resumo, a visão geral e a seção de limitações. A parte de provas, eu não li, e não vou fingir que li. O que o resumo diz, em linguagem de dono: há um algoritmo quântico que, em teoria, resolve alguns dos problemas matemáticos por trás do ML-KEM e do ML-DSA mais depressa do que se sabia. Só que o ganho aparece em tamanhos de chave muito maiores do que os usados na vida real. O próprio paper escreve que os algoritmos são "galácticos", ou seja, rápidos em teoria e lentos demais para tamanhos reais, e que "não são práticos" para os parâmetros dos padrões [1].

A Cloudflare fez a conta em cima do paper. Para atacar o menor ML-DSA, a ordem de grandeza seria 2 elevado a um expoente maior que mil, enquanto o nível de segurança alvo é 2 elevado a 128. Seria preciso um computador quântico com bilhões de qubits lógicos, e os atuais têm da ordem de milhares de qubits [10]. Esse cálculo é da Cloudflare, uma empresa que vende segurança, e usa as estimativas do paper. Não é medida independente.

O segundo paper trata de reduções entre problemas de reticulados [2]. Na leitura da própria Anthropic, esse e os outros dois papers aumentam a confiança em reticulados "não estruturados", enquanto o resultado principal diminui um pouco a confiança de longo prazo nos "estruturados", que são os do ML-KEM e do ML-DSA. Eu li só o resumo. É a interpretação da empresa, e o grupo independente (abaixo) concorda com a leitura, não é só ela quem diz.

O CIRG, grupo de criptógrafos de universidades como MIT e Stanford, recebeu o material em 16/11 e publicou uma avaliação em 30/11 [3]. Três pontos me chamaram atenção:

- O ataque exige computação quântica em larga escala, que custa muito mais do que computação comum do mesmo tamanho.
- Eles esperam que o ataque seja melhorado em breve, e a pergunta aberta é se as melhorias vão reduzir o custo de atacar os padrões de verdade.
- A recomendação é continuar a transição, escolher o nível mais alto de segurança que cada aplicação aguenta, usar combinações de esquemas diferentes e desenhar sistemas que consigam trocar um esquema rápido.

Essa última frase é a que mais importa para o dono. Chama-se agilidade criptográfica, e eu traduzo como "poder trocar a fechadura sem trocar a porta".

<figure class="fig">
  <img src="fig2.png" alt="Figura 2: qubits estimados para quebrar RSA de 2048 bits, 2019 e 2025.">
  <figcaption><b>Figura 2: a conta do quântico já tinha ficado mais barata antes desta semana.</b> Estimativa de qubits físicos ruidosos para fatorar um número RSA de 2048 bits em menos de uma semana, sob as hipóteses do autor (taxa de erro de 0,1% por porta). Fonte: Gidney, Google Quantum AI, 2025 [4], que reduz a estimativa de 2019 (20 milhões, publicada com Ekerå) para menos de 1 milhão. Preprint no arXiv, de uma empresa que fabrica computadores quânticos.</figcaption>
</figure>

Esse paper do Google é de maio de 2025 e não tem nada a ver com a Anthropic [4]. Eu o trago porque ele mostra o outro lado da história. O RSA, que ainda é muito usado em certificados e assinaturas, cai antes dos reticulados num mundo com computador quântico grande. O autor diz que não vê como reduzir mais uma ordem de grandeza sem mudar as hipóteses físicas, e que a estimativa serve de referência para quão rápido os sistemas devem migrar. Esse computador não existe hoje. Segundo a Cloudflare, as máquinas atuais têm da ordem de milhares de qubits [10], e a estimativa do paper pede perto de um milhão [4].

Por fim, o NIST. O relatório final IR 8547, de outubro de 2026, define o calendário [6]. O NIST vai classificar como depreciados, depois de 2030, os algoritmos de chave pública vulneráveis a computador quântico (RSA, ECDSA, EdDSA e outros), e vai proibir o uso deles depois de 2035. Para os sistemas mais sensíveis do governo americano, os prazos são antes: até 31/12/2030 para troca de chaves e até 31/12/2031 para assinaturas digitais. O texto lembra que as trocas anteriores de criptografia levaram de 10 a 20 anos, e que esses prazos deixam pouca margem [6]. O documento menciona também o risco de "coletar agora, decifrar depois": alguém guarda hoje um dado cifrado para abrir quando puder. Isso pesa mais para dado que precisa continuar secreto por muitos anos, como prontuário, projeto industrial ou contrato.

## Onde as fontes concordam, onde discordam, o que não está provado

Concordam em três coisas. Primeiro, que o resultado da Anthropic não é uma quebra prática dos padrões atuais. Anthropic, CIRG, Cloudflare e NIST dizem isso, cada um por conta própria [1][3][8][10]. Segundo, que é razoável esperar melhorias no ataque. Terceiro, que migrar para criptografia pós-quântica, de forma que dê para trocar depois, é a direção certa.

Discordam no tom. A NSA e o NIST falam em urgência. A Cloudflare diz que "nada indica uma ameaça prática" e, ao mesmo tempo, adiantou o próprio calendário em dois anos [10]. No Brasil, a Febraban chamou o aviso da NSA de "orientação preventiva" e disse que não há indicação pública de risco imediato e generalizado para o setor financeiro [11]. Já Filippo Valsorda, que mantém as bibliotecas de criptografia da linguagem Go, deduziu das orientações da NSA que as curvas elípticas de 256 bits, muito usadas na internet, provavelmente estão quebradas ou mais fracas do que se supunha, sem precisar de computador quântico. A reportagem do Times Brasil registra que isso é uma inferência dele, e que a agência não confirmou [11]. Eu trato como hipótese de um especialista, não como fato.

O que não está provado:

- Que alguma IA já quebrou RSA, curvas elípticas ou os padrões pós-quânticos. Ninguém mostrou isso em público.
- O que exatamente a NSA sabe. O comunicado fala de descobertas que ela não detalhou, e o texto dela não diz se são as mesmas dos papers da Anthropic. A reportagem do Times Brasil também aponta que não se sabe se o aviso trata do mesmo episódio [11].
- Que a data do Chrome, 15/03/2027, seja a data de ameaça. É a data de um plano do Google para os próprios usuários, não uma medida de risco.
- O impacto para uma PME brasileira. A ICP-Brasil, que valida certificados digitais por aqui, criou em junho um grupo de trabalho e concluiu só o diagnóstico da autoridade raiz. Prazos ainda não foram definidos [12].
- Que "o fornecedor já está cuidando". Uma pesquisa da PwC citada na mesma reportagem diz que menos de 10% das organizações ouvidas priorizam a preparação quântica no orçamento e só 3% adotaram todas as medidas necessárias. É dado de consultoria, com amostra global que eu não conferi [11].

## O que muda na segunda-feira de uma empresa de 20 a 300 pessoas

Primeiro: nada de comprar nada por causa da manchete. Nenhum dos documentos que li pede isso a uma PME.

Segundo: trocar a pergunta. Em vez de "a gente está seguro?", perguntar "onde a gente depende de criptografia, e quem consegue trocar?". A NSA e o NIST, cada um à sua maneira, pedem o mesmo primeiro passo: um inventário. Para quem opera sistema de segurança nacional, a NSA pede isso expressamente. Para uma PME, é uma folha de papel.

Voltando à transportadora da abertura, ainda hipotética, o teste fica assim:

- **Tarefa:** montar um inventário de uma página com cinco linhas: site da empresa, ERP ou sistema de gestão, acesso remoto (VPN), backup e certificado digital (o de assinar nota e contrato). Para cada linha, duas perguntas ao fornecedor: "quem atualiza a criptografia desse item?" e "dá para trocar o algoritmo por atualização, sem trocar o equipamento ou o sistema? Até quando?".
- **Quem faz:** o dono, com o responsável de TI ou com a software house. O dono manda o e-mail, não delega a pergunta.
- **Ferramenta:** uma IA de uso geral pode rascunhar o questionário e resumir as respostas. A pessoa de TI confere, e ninguém cola nela dado sensível da empresa.
- **O que medir:** antes, quantas das cinco linhas têm hoje um responsável e uma data. Depois, quantas voltam com nome, resposta e prazo em até duas semanas. Quantas respostas foram "não sei" também conta.
- **Degrau de autonomia:** o primeiro, **sugere**. A IA ajuda a escrever e a resumir. Quem decide o que fazer com o fornecedor é a pessoa.

Terceiro: dois itens têm prazo ou vida longa. O primeiro é o certificado do site. Quem administra o site precisa ver se algum certificado da cadeia vem de uma autoridade com chave P-256, e falar com a hospedagem antes de 15/03/2027 [9]. O segundo é equipamento e sistema que a empresa compra para durar anos. A NSA avisa que assinatura de firmware e raiz de confiança de hardware podem ser difíceis ou impossíveis de atualizar depois da compra, e que isso pode exigir trocar o aparelho [7]. Então, na próxima compra de equipamento com vida de 5 a 10 anos, vale incluir no contrato uma pergunta simples: "a criptografia desse aparelho pode ser atualizada pelo fabricante?".

Quarto: sem pânico. Nenhuma fonte diz que alguém vai esvaziar a conta de uma empresa por causa disso. Elas dizem que as trocas anteriores demoraram de 10 a 20 anos [6]. Quem começa a olhar agora gasta pouco.

No fim, o que esses documentos me mostraram é que o cuidado desta semana não é de IA e não é de pânico. É de gestão. A IA só encurtou um prazo que já existia. O que decide o resultado é saber onde a empresa depende de criptografia, quem responde por cada item e se dá para trocar sem refazer tudo.

Na sua empresa, se o responsável de TI sair de férias amanhã, alguém sabe dizer onde a criptografia está e quem consegue trocá-la?

<p class="refnota"><b>Nota do que ficou de fora.</b> Levantei oito fontes técnicas e entraram seis. Ficaram de fora: (a) o paper 3 da Anthropic, "A converse of the dual attack" (95 páginas), e (b) o paper 4, "Public-key encryption from GapSVP within Õ(n), classically" (49 páginas). Li os dois resumos. São resultados teóricos específicos que sustentam a confiança em reticulados não estruturados, já coberta por [2] e [3], e não mudam o que o dono faz na segunda. Não li as páginas de prova de nenhum dos quatro papers, e da FIPS 203 usei só o resumo. A postagem de Valsorda ficou fora por ser inferência, não estudo. Não há paper revisado por pares sobre o episódio, porque ele tem quatro dias.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Os PDFs de [1], [2], [4], [5] e [6] foram baixados e lidos nos trechos indicados. Os itens [3] e [7] a [12] são páginas na web, lidas em 4/12/2026. O comunicado da NSA [7] bloqueou a leitura direta, e o conteúdo veio por buscador, conferido com a CNBC e O Globo.</p>

<p class="ref" id="ref-1">[1] Anthropic. 2026. "Galactic quasi-polynomial quantum algorithms for integral and module lattices." Technical paper, November 2026, 283 pages, with Lean 4 formalization. Company research artifact, not peer reviewed. <a href="https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf">https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf</a> (repository: <a href="https://github.com/anthropics/formal-math/tree/main/lattices">https://github.com/anthropics/formal-math/tree/main/lattices</a>)</p>
<p class="ref" id="ref-2">[2] Anthropic. 2026. "Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP." Technical paper, November 2026, 114 pages. Company research artifact, not peer reviewed. <a href="https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/02-search-svp-to-sis-and-lwe.pdf">https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/02-search-svp-to-sis-and-lwe.pdf</a></p>
<p class="ref" id="ref-3">[3] Cryptography Incident Review Group (CIRG). 2026. "Initial Assessment of Anthropic's Findings on Lattice Cryptography." Statement, November 30, 2026. Independent group of cryptographers, not peer reviewed. <a href="https://cirg.org/statements/1/">https://cirg.org/statements/1/</a></p>
<p class="ref" id="ref-4">[4] Gidney, Craig. 2025. "How to factor 2048 bit RSA integers with less than a million noisy qubits." Google Quantum AI. arXiv:2505.15917 [quant-ph], v1 of May 21, 2025 (document dated June 9, 2025). Preprint by a quantum hardware company. <a href="https://arxiv.org/abs/2505.15917">https://arxiv.org/abs/2505.15917</a></p>
<p class="ref" id="ref-5">[5] National Institute of Standards and Technology (NIST). 2024. "Module-Lattice-Based Key-Encapsulation Mechanism Standard." FIPS 203, August 13, 2024. U.S. federal standard. <a href="https://doi.org/10.6028/NIST.FIPS.203">https://doi.org/10.6028/NIST.FIPS.203</a></p>
<p class="ref" id="ref-6">[6] Moody, Dustin, Ray Perlner, Andrew Regenscheid, Angela Robinson, and David Cooper. 2026. "Transition to Post-Quantum Cryptography Standards." NIST Internal Report 8547, October 2026 (final version; the initial public draft of November 2024 was withdrawn on October 27, 2026). Official report. <a href="https://doi.org/10.6028/NIST.IR.8547">https://doi.org/10.6028/NIST.IR.8547</a></p>
<p class="ref" id="ref-7">[7] National Security Agency (NSA). 2026. "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems." Press release, December 2, 2026. Official statement. <a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/</a>. Coverage: Subin, Samantha. CNBC, December 2, 2026. <a href="https://www.cnbc.com/2026/12/02/nsa-post-quantum-cryptography-ai-risk.html">https://www.cnbc.com/2026/12/02/nsa-post-quantum-cryptography-ai-risk.html</a></p>
<p class="ref" id="ref-8">[8] NIST. 2026. "NIST Statement on Implications of Recent Research on Cryptographic Security." December 3, 2026. Official statement. <a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security</a></p>
<p class="ref" id="ref-9">[9] Chrome Security Team. 2026. "Keeping HTTPS Connections Safe in Chrome." Google blog, December 3, 2026. Vendor announcement. <a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">https://blog.google/security/keeping-https-connections-safe-in-chrome/</a></p>
<p class="ref" id="ref-10">[10] Galicer, Mari, Christopher Patton, and Bas Westerbaan. 2026. "Post-quantum cryptography is still safe." Cloudflare Blog, December 1, 2026 (updated December 3, 2026). Vendor analysis. <a href="https://blog.cloudflare.com/pq-is-still-safe/">https://blog.cloudflare.com/pq-is-still-safe/</a></p>
<p class="ref" id="ref-11">[11] Ravagnani, Allan. 2026. "Crise da criptografia preocupa investidores em cripto; brasileiros se perguntam se Pix e bancos correm riscos." Times Brasil | CNBC, December 3, 2026. Press report with interviews. <a href="https://timesbrasil.com.br/colunas/ai-451/crise-criptografia-cripto-pix-brasileiros/">https://timesbrasil.com.br/colunas/ai-451/crise-criptografia-cripto-pix-brasileiros/</a>. Complemento: Romani, Bruno. O Globo, December 4, 2026. <a href="https://oglobo.globo.com/economia/tecnologia/noticia/2026/12/04/avancos-da-ia-podem-ameacar-criptografia-que-protege-mensagens-do-whatsapp-e-apps-de-bancos-entenda-o-alerta-global.ghtml">link</a></p>
<p class="ref" id="ref-12">[12] Instituto Nacional de Tecnologia da Informação (ITI). 2026. "ID Talk | Enylson Camolesi: da modernização da identificação à criptografia pós-quântica, os próximos passos da ICP-Brasil." Entrevista ao Crypto ID. Fonte oficial, entrevista com o diretor-presidente. <a href="https://www.gov.br/iti/pt-br/assuntos/noticias/iti-na-midia/id-talk-enylson-camolesi-da-modernizacao-da-identificacao-a-criptografia-pos-quantica-os-proximos-passos-da-icp-brasil">link</a></p>

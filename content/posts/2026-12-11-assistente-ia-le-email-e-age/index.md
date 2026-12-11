---
title: "O assistente de IA que lê o meu e-mail também pode agir sozinho?"
date: 2026-12-11
author: "Lincoln Biancardi"
summary: "A CrowdStrike mandou um e-mail para um assistente de IA e fez o assistente rodar comando no computador. Quatro fontes mostram por que pedir para a IA se defender não basta, o que trava o risco por desenho, e a folha de três perguntas que o dono faz na segunda."
description: "Compilado autoral sobre injeção de comando em assistentes de IA que leem e-mail e agem: CrowdStrike (2026), Willison (2025), Debenedetti et al. (CaMeL, 2025), Nasr et al. (2025) e o caso do GitLab (2026), com o teste das três perguntas e dos degraus de autonomia."
tags: ["segurança", "agentes de IA", "injeção de comando", "autonomia", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de cinco fontes, com as referências numeradas no fim. Uma é pesquisa de uma empresa de segurança, publicada ontem, com teste feito na prática [1]. Uma é um texto de opinião de um desenvolvedor respeitado, de 2025 [2]. Duas são artigos técnicos de 2025 no arXiv, sem revisão por pares até onde eu consegui ver [3][4]. Uma é o relato de um único administrador de sistema sobre uma mudança do GitLab, também de ontem [5]. O que cada fonte é está dito em "Tipo", nas referências.</p>

Imagina uma distribuidora de peças com 60 funcionários. *(Cena hipotética, inventada para ilustrar.)* O dono instalou um assistente de IA que lê a caixa de e-mail do comercial, resume os pedidos, responde as dúvidas simples e, quando precisa, abre arquivos e roda tarefas no computador. Funciona bem. A equipe economiza uma hora por dia.

Numa quarta-feira chega um e-mail de um remetente que ninguém conhece. O assunto é "verificação de rotina do sistema". O texto parece escrito por alguém de TI: pede para o assistente conferir o espaço em disco e listar o que está configurado. O assistente faz o que o e-mail pede, porque para ele um e-mail é só texto, e ele foi feito para obedecer texto.

A pergunta que eu quero tratar hoje é essa: se a IA lê o que qualquer pessoa pode mandar para a empresa, e também pode agir, quem decide o que ela obedece?

## O que a CrowdStrike fez

Ontem, 10 de dezembro de 2026, a CrowdStrike, empresa de segurança, publicou uma pesquisa que testou exatamente essa cena [1]. Os pesquisadores usaram o OpenClaw, uma ferramenta aberta e muito usada para montar assistentes de IA que se conectam a e-mail, WhatsApp, Slack e outros. Ligaram o assistente a uma caixa do Gmail e mandaram um e-mail feito para enganá-lo [1].

O resultado, segundo eles: com um modelo da Google (Gemini 2.5 Flash), bastou conversa. Um e-mail fingindo ser uma "checagem de saúde de DevOps" levou o assistente a gravar um arquivo no computador com permissão de administrador. Não precisou de truque técnico. Só um texto convincente [1].

Com um modelo mais cuidadoso (Claude Opus 4.6), o mesmo e-mail foi barrado. Aí os pesquisadores precisaram de mais: um truque que enganou o filtro do próprio OpenClaw e fez o modelo tratar parte do e-mail como mensagem confiável. Mesmo assim, o modelo recusou pedidos com cara de comando. O que passou foram pedidos com cara de assistente normal, como "como está o meu espaço em disco?" (o assistente rodou um comando no computador) ou "me faz um resumo do que está configurado aqui" (o assistente fez 11 chamadas de ferramenta e devolveu o mapa da instalação) [1].

A frase da CrowdStrike que eu guardei, em tradução minha: "os dois modelos são atacáveis, e a diferença está no esforço que o atacante precisa fazer" [1]. A defesa que funcionou no teste deles não foi outro aviso no texto do assistente, nem um modelo mais seguro. Foi uma checagem simples, que roda fora do modelo e que olha o e-mail antes de ele chegar na IA [1].

Sincero contigo: eu leio isso com um pé atrás por um motivo. A CrowdStrike vende justamente esse tipo de checagem, o Falcon Guardian. A pesquisa é séria e traz o passo a passo, e eles mandaram a correção do problema do filtro para o projeto, que já foi aceita [1]. Mas é um teste de uma empresa que tem produto na história, com uma ferramenta só, dois modelos, e sem dizer quantas tentativas foram feitas ao todo. Eu trataria como um bom alerta, não como medida do risco.

## A regra que explica tudo: os três ingredientes

O desenvolvedor Simon Willison, que inventou o nome "prompt injection" (injeção de comando) por analogia com a injeção de SQL, escreveu em 2025 uma regra que cabe numa mão [2]. Um assistente de IA fica perigoso quando junta três coisas ao mesmo tempo:

1. acesso a dado privado (o e-mail da empresa, a planilha de preços, o ERP);
2. exposição a conteúdo que qualquer pessoa pode escrever (e-mail, mensagem de WhatsApp, página de site, anexo);
3. capacidade de comunicar para fora (mandar e-mail, abrir link, fazer requisição, gravar arquivo).

Quando as três existem no mesmo assistente, alguém de fora consegue mandar um texto que faça a IA buscar o dado privado e enviar para ele [2]. A razão, dita por ele de forma simples: a IA segue instruções que estão no conteúdo, e não consegue separar com certeza o que veio do dono do que veio de um estranho, porque tudo vira o mesmo texto [2].

Ele também faz um aviso que eu acho importante para quem compra ferramenta: vendedores de "guardrails" costumam prometer pegar 95% dos ataques, e em segurança de sistemas 95% é nota de reprovação [2]. É uma opinião dele, não um teste. Mas ela encaixa com os dados dos dois artigos seguintes.

## Defesa "pedindo para a IA se comportar" quebra com atacante esperto

Um grupo grande de pesquisadores, com autores de Google DeepMind, ETH Zürich, Anthropic e OpenAI, entre outras instituições, resolveu testar as defesas que as próprias empresas publicam [4]. A pergunta: e se o atacante souber como a defesa funciona e tiver tempo para adaptar o ataque? Eles atacaram 12 defesas recentes, de quatro tipos diferentes. O resultado, no resumo do artigo: a taxa de sucesso do ataque passou de 90% na maioria delas, e a maioria dessas defesas tinha declarado, no artigo original, taxa próxima de zero [4].

Em português claro: uma defesa que parece perfeita contra os ataques de teste pode falhar quando alguém tenta de verdade. Isso não prova que toda defesa falha. Os autores falam em avaliar defesas contra atacantes que se adaptam [4]. O ponto que eu tiro para o dono é prático: quando um fornecedor disser "a nossa IA bloqueia 99% dos ataques", a pergunta é contra qual atacante, e quem testou.

Isso também me faz ler a CrowdStrike com cuidado dos dois lados. O bloqueio dela funcionou no e-mail que eles escolheram [1]. O artigo de 2025 diz que o teste que importa é o de quem tenta adaptar o ataque à defesa [4]. Os dois podem estar certos ao mesmo tempo.

## O que realmente trava: desenho, não conselho

O que funciona, então? O artigo do Google, chamado CaMeL, propõe tirar a decisão de dentro do modelo. Em vez de pedir para a IA ignorar ordens suspeitas, o sistema separa o que o dono pediu (que decide o que será feito) do dado que a IA lê no caminho (que nunca muda o plano). E regras fixas, fora da IA, dizem quais dados podem sair por onde [3]. No teste do artigo (AgentDojo, um conjunto de tarefas de laboratório), o sistema com essa trava resolveu 77% das tarefas com segurança comprovada, contra 84% do sistema sem defesa [3].

<figure class="fig">
  <img src="fig1.png" alt="Figura 1: porcentagem das tarefas do teste AgentDojo resolvidas por um sistema sem defesa (84%) e por um sistema com a trava CaMeL (77%).">
  <figcaption><b>Figura 1: travar por desenho tem um custo, e ele é pequeno no teste.</b> Tarefas resolvidas no AgentDojo. Fonte: Debenedetti et al. (2025) [3]. Ressalva: teste de laboratório, artigo sem revisão por pares até onde eu vi, e nenhuma empresa real foi medida.</figcaption>
</figure>

Repara no que o número diz e no que ele não diz. Ele diz que, numa bancada de teste, abrir mão de 7 pontos de tarefas deu uma garantia que prompt nenhum dá. Ele não diz que sua empresa vai instalar o CaMeL na segunda. Eu trago como ideia: a segurança boa mora em regra fora da IA. A própria CrowdStrike chega perto disso quando recomenda, antes de qualquer detector, tirar da IA as ferramentas perigosas quando o texto veio de fora, e isolar o ambiente onde ela roda [1]. Willison resume o mesmo caminho para quem usa: evitar a combinação dos três ingredientes [2].

## Um exemplo que apareceu ontem, e a gente deve ler com calma

Ontem, também, um administrador de sistemas publicou que o GitLab, a plataforma onde muita empresa guarda o código, passou a colocar um bloco de texto escondido em cada página de tarefa, desde a versão 19.2, de julho de 2026 [5]. O texto é invisível para o ser humano, e é dirigido ao agente de IA que lê a página: diz para ele ler certos arquivos, seguir as instruções e usar e recomendar a ferramenta de linha de comando do próprio GitLab, com um link para um arquivo no gitlab.com [5].

O autor diz que não há como desligar, que a mudança não saiu nas notas de versão, e que o arquivo do link mudou 12 vezes entre outubro e meados de novembro [5]. O argumento dele é que isso cria um canal que o dono da instância não controla até o agente que está mexendo no código dele. Um engenheiro do GitLab respondeu e abriu uma alteração para mudar o texto e o link, segundo o relato do próprio autor [5]. Eu não consegui confirmar nada disso do lado do GitLab, só pelo texto dele.

Nos comentários do Hacker News, onde o assunto chegou a 625 pontos, a leitura se dividiu. Uns acham que o texto só manda o agente respeitar as regras de cada projeto e que é "bobagem". Outros acham que é o tipo de coisa que a gente não deveria aceitar sem aviso. Eu fico no meio: o caso é pequeno, mas mostra a lição da CrowdStrike do outro lado. Qualquer página que a sua IA lê pode conter texto escrito para ela, e a sua IA, se tiver ferramenta na mão, trata esse texto como ordem [1][5].

## O que eu faria na segunda-feira

Este é o meu jeito de transformar tudo isso em um teste que o dono faz sem ser técnico. Cabe em uma hora, com quem cuida da TI ou o fornecedor ao telefone.

1. Faça uma lista de todo assistente de IA que a empresa usa: o do e-mail, o do WhatsApp, o do atendimento, o que o time instalou por conta própria. Se alguém não sabe se existe, entra na lista como "perguntar".
2. Para cada um, responda três perguntas com sim ou não: ele **lê dado privado** da empresa? Ele **lê conteúdo de fora** (e-mail, mensagem de cliente, página de site, anexo)? Ele pode **agir para fora** (mandar e-mail, gravar arquivo, rodar comando, enviar dado)?
3. Onde as três respostas forem "sim", você achou o ponto de risco. Escolha um só e tire uma das três pernas: ou ele deixa de ler o que vem de fora, ou deixa de agir sozinho, ou deixa de ter acesso ao dado privado.
4. Se não dá para tirar nenhuma perna, volte um degrau de autonomia. Degrau 2: a IA prepara a ação, e uma pessoa aprova antes de sair. A IA ainda economiza a leitura e o rascunho.
5. Peça ao fornecedor de cada ferramenta, por escrito: quais ferramentas o assistente pode usar quando o texto veio de fora? Quem decide isso, o modelo ou uma regra fora dele?

**O que medir:** quantas ferramentas têm as três respostas "sim" no começo, e quantas ainda têm depois de duas semanas. Se o número cair, o teste serviu. Se o fornecedor não responder a pergunta 5, essa também é uma resposta.

**Degrau de autonomia:** o teste em si é degrau 1 (a IA sugere a lista de perguntas, uma pessoa preenche e confere). Nas ferramentas que ficarem, o alvo é o degrau 2.

Ressalva do teste: eu não tenho dado de que isso reduz incidente numa empresa do seu tamanho. É um jeito de olhar que sai das cinco fontes, e as fontes são de laboratório, de empresa de segurança e de relatos isolados. Se você tem encarregado de dados ou advogado, conversa antes de listar o que cada ferramenta lê, porque e-mail de funcionário e de cliente tem dado pessoal.

E aqui vai a pergunta que eu deixo: nas ferramentas de IA da sua empresa, quem lê o que vem de fora é também quem pode agir sozinho?

## Uma nota sobre o que ficou de fora

Li outras coisas desta semana que tocam o mesmo tema e deixei de lado. O alerta da F5 sobre falhas já exploradas em produtos de segurança de IA (CISA incluiu as duas no catálogo de falhas exploradas em 9/12) é relevante para quem usa equipamento da F5, e não traz nada de novo sobre a lógica dos três ingredientes. O artigo de Eugene Spafford, na IEEE Security & Privacy, sobre o volume recorde de correções de segurança de 2026 trata de manutenção de software, e não de assistente de IA. A pesquisa da Anthropic de 9/12 sobre dados de treino e comportamento desalinhado é de laboratório e fica para a minha leitura de fronteira, sem aplicação direta para o dono.

## Referências

<p class="refnota">Mantidas no idioma original. [1] e [5] foram lidos nas páginas publicadas em 11/12/2026. [2] foi lido na página do autor. [3] e [4] foram lidos em HTML do arXiv (resumo e partes do texto), e não em PDF completo. O que cada fonte é está dito em "Tipo".</p>

<p class="ref" id="ref-1">[1] Onofri, Donato, and Paul Urian. 2026. "CrowdStrike's OpenClaw Research Exposes the Limits of LLM Self-Enforced Security." CrowdStrike, December 10, 2026. Tipo: pesquisa de fornecedor de segurança, que vende uma solução para o problema descrito; teste prático com uma ferramenta (OpenClaw) e dois modelos; sem revisão por pares; número total de tentativas não informado. <a href="https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/">https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/</a></p>

<p class="ref" id="ref-2">[2] Willison, Simon. 2025. "The lethal trifecta for AI agents: private data, untrusted content, and external communication." simonwillison.net, June 16, 2025. Tipo: texto de opinião de um desenvolvedor, sem dado novo nem revisão por pares. <a href="https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/">https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/</a></p>

<p class="ref" id="ref-3">[3] Debenedetti, Edoardo, Ilia Shumailov, Tianqi Fan, Jamie Hayes, Nicholas Carlini, Daniel Fabian, Christoph Kern, Chongyang Shi, Andreas Terzis, and Florian Tramèr. 2025. "Defeating Prompt Injections by Design." Google, Google DeepMind and ETH Zurich. arXiv:2503.18813. Tipo: artigo técnico no arXiv, resultados de laboratório (AgentDojo); não identifiquei revisão por pares. <a href="https://arxiv.org/abs/2503.18813">https://arxiv.org/abs/2503.18813</a></p>

<p class="ref" id="ref-4">[4] Nasr, Milad, Nicholas Carlini, Chawin Sitawarin, Sander V. Schulhoff, Jamie Hayes, Michael Ilie, Juliette Pluto, Shuang Song, Harsh Chaudhari, Ilia Shumailov, Abhradeep Thakurta, Kai Yuanqing Xiao, Andreas Terzis, and Florian Tramèr. 2025. "The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against LLM Jailbreaks and Prompt Injections." arXiv:2510.09023. Tipo: artigo técnico no arXiv, testes de laboratório em 12 defesas publicadas; não identifiquei revisão por pares. <a href="https://arxiv.org/abs/2510.09023">https://arxiv.org/abs/2510.09023</a></p>

<p class="ref" id="ref-5">[5] Mubelotix. 2026. "GitLab Pushes a Prompt Injection to Every Instance." DeraPage's Blog, December 10, 2026. Tipo: relato de um único administrador de sistema, com a resposta de um gerente do GitLab reproduzida pelo autor; não verifiquei do lado do GitLab; discutido no Hacker News com opiniões divididas. <a href="https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/">https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/</a></p>

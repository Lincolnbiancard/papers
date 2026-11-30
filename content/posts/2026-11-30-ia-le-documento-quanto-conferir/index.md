---
title: "A IA lê o documento com 96% de acerto. Quanto eu ainda preciso conferir?"
date: 2026-11-30
author: "Lincoln Biancardi"
summary: "Uma transportadora brasileira passou a receber o canhoto de entrega em 15 minutos, e a IA confere se ele é da viagem, com 96% de acerto segundo a empresa. Seis estudos mostram por que esse número não dispensa conferência, e como conferir sem cansar a equipe."
description: "Compilado autoral sobre IA lendo documentos de negócio e a conferência humana, com três benchmarks de 2026, três experimentos sobre revisores de IA e um caso brasileiro de novembro de 2026, com referências."
tags: ["documentos", "faturamento", "conferência", "decisão humana", "PME", "compilado"]
---

<p class="refnota">Compilado autoral. Não é tradução de um paper só. É a minha leitura de seis estudos, com as referências numeradas no fim. Três são testes de leitura de documento por IA, publicados no arXiv em 2026, sem revisão por pares confirmada. Três são experimentos com pessoas conferindo o trabalho da IA: um aceito para publicação num periódico revisado, dois working papers. Também cito um caso brasileiro contado pela própria empresa. Cada número tem a ressalva de onde veio.</p>

Imagina uma distribuidora de material de limpeza com 80 funcionários e seis caminhões. *(Cena hipotética, inventada para ilustrar.)* Toda sexta, a pessoa do faturamento tem uma pilha de canhotos para conferir. Alguns chegaram amassados. Outros chegaram por foto no WhatsApp do motorista. Uns ainda nem voltaram. Um vendedor de sistema aparece e diz: "a nossa IA lê o canhoto com 96% de acerto".

O dono faz a conta de cabeça. 96% é quase tudo. Dá para parar de conferir?

Sincero contigo: eu também faria essa conta. Então fui atrás do que os estudos dizem sobre isso.

## De onde veio o 96%

Em 24/11, a Abralog publicou o caso da Carsten, operadora logística com mais de 700 ativos [[7]](#ref-7). Antes, o comprovante de entrega ficava com o motorista até ele voltar para a matriz. Isso podia levar até 45 dias. Agora o motorista manda pelo aplicativo, e o documento fica disponível cerca de 15 minutos depois da entrega.

A IA entra num ponto estreito. Ela reconhece o arquivo e verifica se ele corresponde à viagem, para barrar comprovante antigo ou trocado. Segundo a empresa, a leitura teve 96% de acurácia, com mais de 26 mil arquivos em 30 dias [[7]](#ref-7).

É um bom caso. O ganho de verdade é financeiro: serviço sem comprovante não fatura. Mas é número contado num evento, sem auditoria. E "96% de acurácia" não diz duas coisas que eu queria saber. É 96% por campo ou por documento? E o que acontece com os outros 4%?

Na mesma semana, um fornecedor de sistema para transportadora disse que a IA dele preenche os dados do CT-e "com total precisão" [[8]](#ref-8). Guarda essa frase. Ela vai ficar estranha daqui a pouco.

## Primeiro: 96% de quê?

A IBM Research montou um teste com 1.777 formulários de governo dos Estados Unidos, preenchidos com dados inventados para que a resposta certa fosse conhecida [[1]](#ref-1). Cada formulário tinha, na mediana, 11 campos para extrair. Eles testaram 20 modelos de IA.

O melhor, o Gemini 2.5 Pro, acertou 98,0% dos campos. Mas só 82,8% dos documentos saíram inteiros certos, sem nenhum campo errado. O GPT-4o acertou 94,8% dos campos e só 64,3% dos documentos [[1]](#ref-1).

<figure class="fig">
<img src="fig1.png" alt="Figura 1: acerto por campo contra documentos inteiros certos. Gemini 2.5 Pro 98,0 e 82,8; Qwen3-VL 8B 96,6 e 78,2; GPT-4o 94,8 e 64,3.">
<figcaption><b>Figura 1: acerto por campo não é acerto por documento.</b> Porcentagem de campos certos e de documentos sem nenhum erro, no formato de imagem. Fonte: Barzelay et al., VAREX, arXiv:2603.15118 [1]. Formulários de governo dos EUA preenchidos com dados sintéticos. Pré-publicação.</figcaption>
</figure>

Faz sentido? Se o documento tem 11 campos e cada um tem uma pequena chance de erro, a chance de pelo menos um estar errado cresce rápido. Para o faturamento, o que importa é o documento. Uma nota com o número certo e a data errada continua sendo um problema.

A ressalva: são formulários limpos, com dados sintéticos, em inglês. Canhoto amassado fotografado dentro da cabine é bem mais difícil. Os próprios autores estimam cerca de 1,5% de erro residual no gabarito deles.

E quando o documento é bagunçado? A Universidade de Zhejiang, na China, montou um teste com 10.656 recibos reais: táxi, hotel, passagem, conta de serviço [[2]](#ref-2). Aqui a medida é outra (F1, uma nota de 0 a 1 que junta acerto e cobertura). O GPT-5 ficou em 0,7076 e o Gemini 3 Pro em 0,7373. O modelo que os próprios autores treinaram chegou a 0,7950.

Mas o que me pegou foi o tipo de erro. Quando o número da nota não aparecia na imagem, o Gemini muitas vezes inventava um número plausível, em vez de deixar o campo vazio. Em recibo com vários itens, os modelos às vezes mudavam o preço de um item, ou criavam uma linha de imposto que não existia, para a soma bater com o total [[2]](#ref-2). Também trocavam dia e mês em data ambígua.

Te dar um exemplo do que isso significa na prática. O erro perigoso não é o campo em branco. Em branco, alguém vê. O perigoso é o número bonito, no formato certo, que não está no papel.

Ressalva: recibos majoritariamente em inglês, e os autores têm interesse em mostrar que o modelo deles é melhor.

## Segundo: a IA não sabe dizer onde errou

Normalmente a gente faria o óbvio: perguntar para a IA "de quais você não tem certeza?". Um engenheiro da Perfios, empresa indiana que vende processamento de documentos, testou isso com faturas de 55 campos [[3]](#ref-3). Nesse teste, o GPT-4o errou 26% dos campos.

Quando pediram para o próprio modelo dar uma nota de confiança de 0 a 100, a nota quase não separou o certo do errado. Na prática, o modelo se dizia confiante em praticamente tudo [[3]](#ref-3). Tirar várias respostas e ver se concordam também não resolveu, e custou cinco vezes mais.

O que funcionou foi juntar sinais de fora da conversa: ler o documento de dois jeitos diferentes e ver onde discordam, conferir a qualidade da imagem, a leitura do OCR e a posição do campo na página. Com isso, separando os 80% de campos com mais confiança, o acerto nesse grupo chegou a 99,1%. Os outros 20% iam para uma pessoa [[3]](#ref-3).

Ressalvas: é um trabalho de workshop, de uma pessoa só, que trabalha num fornecedor do setor. Só faturas em inglês. E o método exige montar um sistema que a PME não vai montar sozinha.

Mas a lição serve para qualquer empresa. Não pergunte à IA se ela acertou. Compare com algo que ela não controla. No canhoto, essa régua já existe: a lista de notas que saiu no caminhão, no seu sistema.

## Terceiro: quem confere também cansa

Até aqui, a conclusão parece simples: a IA lê, a pessoa confere o que for duvidoso. Só que tem um problema que os estudos de leitura de documento não medem. A pessoa que confere muda de comportamento.

Fabrizio Dell'Acqua, da Harvard Business School, contratou 181 recrutadores profissionais para avaliar 44 currículos cada [[4]](#ref-4). Por sorteio, uns tinham uma IA boa (cerca de 85% de acerto), outros uma IA pior (cerca de 75%), outros nenhuma. Havia ainda um grupo com uma IA quase perfeita. Todos sabiam qual tinham.

O resultado parece ao contrário. Quem tinha a IA pior foi mais preciso do que quem tinha a IA boa. Gastou cerca de 10 segundos a mais por currículo que o grupo sem IA, que levava em média 20,2 segundos, e seguiu menos a recomendação automática [[4]](#ref-4). E o efeito veio dos mais experientes: com a IA boa, eles relaxaram. Ele chama isso de "dormir ao volante".

Ressalva honesta: numa das duas medidas de acerto, a diferença entre IA boa e IA pior não foi estatisticamente significativa. Na outra, ficou no limite (p de 0,05 a 0,06). E é um working paper de 2022, com currículos de um banco de dados, não contratação de verdade.

Agora, o estudo que mais me fez pensar. Kacey Fang e colegas, de Harvard e da farmacêutica GSK, puseram 17 estudantes de doutorado em farmácia para conferir resumos feitos por IA de relatos de efeito adverso de remédio [[5]](#ref-5). Foram 12 semanas e 10.088 revisões. Cada resumo tinha 18 campos.

Primeiro número: sem nenhuma intervenção, os revisores acharam só cerca de 24% dos erros reais da IA [[5]](#ref-5). Um em cada quatro. E eram pessoas treinadas, pagas e sabendo que estavam num estudo.

Aí veio o teste. O sistema plantava erros de propósito em alguns resumos, sem avisar quais. Com poucos erros plantados (cerca de 1% dos campos), os revisores pioraram: acharam cerca de 20% dos erros reais. Com dose média (cerca de 5%), nada mudou. Com dose alta (cerca de 15%, acima dos cerca de 10% de erro real da IA), eles passaram a achar cerca de 31% dos erros reais [[5]](#ref-5). Não aumentou o alarme falso. O tempo por resumo subiu de 4,4 para cerca de 5,1 minutos, e a confiança na IA caiu.

<figure class="fig">
<img src="fig2.png" alt="Figura 2: porcentagem dos erros reais da IA achados pelos revisores. Sem erro plantado 24%, pouco 20%, médio 25%, muito 31%.">
<figcaption><b>Figura 2: plantar erro de propósito ajuda, mas só em dose alta.</b> Proporção dos erros reais da IA que os revisores acharam, em valores brutos, por quantidade de erros plantados (em porcentagem aproximada dos campos). Fonte: Fang, Powell, Painter, Bate e Li, SSRN 7108438 [5]. 17 revisores, 10.088 revisões. Working paper, sem revisão por pares.</figcaption>
</figure>

Os autores são diretos: mesmo na melhor condição, cerca de dois terços dos erros passaram. Plantar erro é uma peça da conferência, não a solução. E é um estudo pequeno em número de pessoas, com estudantes, numa tarefa simulada.

O terceiro estudo mostra o tempo agindo. Xinyu Fu, Narayan Ramasubbu e Dennis Galletta acompanharam 240 funcionários de atendimento de uma empresa de software na China, conferindo rascunhos de e-mail feitos por IA no meio do trabalho normal [[6]](#ref-6). No primeiro dia, o grupo de comparação achou 62,2% dos erros. No sétimo dia, 44,5%. Eles também passaram a gastar menos tempo e a consultar menos o material de referência.

<figure class="fig">
<img src="fig3.png" alt="Figura 3: taxa de detecção de erros do dia 0 ao dia 7. Mensagem neutra: 62,2% para 44,5%. Mensagem com a deixa da própria pessoa: 64,0% para 51,7%.">
<figcaption><b>Figura 3: com a rotina, quem confere a IA acha menos erro.</b> Taxa média de detecção de erros embutidos em rascunhos de IA. Fonte: Fu, Ramasubbu e Galletta, arXiv:2609.01976 [6], estudo 2, 240 funcionários. Aceito no Journal of Management Information Systems.</figcaption>
</figure>

O que segurou um pouco a queda foi barato. No primeiro dia, a pessoa escreveu com as próprias palavras por que certos rascunhos estavam errados, e escolheu uma "deixa" curta para lembrar disso. Essa deixa aparecia numa mensagem diária. Com ela, a queda foi mais lenta: terminou em 51,7%, contra 44,5% [[6]](#ref-6). No outro estudo dos mesmos autores, com 400 pessoas, quem escreveu a própria explicação dos erros antes de receber a explicação pronta achou 78% dos erros depois, contra 68% de quem só recebeu a explicação pronta.

Ressalva: tarefa de conferir e-mail com material de consulta, numa empresa só, na China. Os rascunhos eram fixos e os erros foram colocados pelos pesquisadores.

## O que eu tiro disso

Onde os estudos concordam. A IA lê documento bem, mas "bem" por campo vira "nem tanto" por documento. Quando erra, muitas vezes erra bonito, com um número plausível. E ela não sabe apontar onde errou.

Onde eles se completam. Os testes de documento dizem: confira com uma régua de fora. Os testes com pessoas dizem: a conferência também falha, e falha mais quando a IA parece boa e a rotina pesa.

Onde eles não respondem. Nenhum dos seis testou canhoto, nota fiscal brasileira ou português. Nenhum é numa PME. Três são pré-publicações, dois são working papers, e só um já foi aceito num periódico revisado. Os números do caso da Carsten são da própria empresa.

O que não está provado:

- Que 96% de acerto da Carsten é por documento. Pode ser por campo, e aí o número por canhoto inteiro seria menor.
- Que plantar erro funciona numa equipe de faturamento. O estudo é com estudantes de farmácia, e a dose que funcionou foi alta.
- Que algum sistema lê documento "com total precisão". Nenhum dos estudos chegou perto disso.

E o ponto que liga com o que eu acredito. IA é ferramenta com limites, e quem define o limite é o dono. Aqui o limite é claro. A IA lê e aponta. A comparação é feita por uma régua que ela não controla. E alguém mede, de tempos em tempos, se a conferência está pegando erro de verdade.

## O que muda na segunda

Volto à distribuidora da abertura, ainda hipotética.

- **Tarefa:** os comprovantes de entrega da semana passada. Comece com 50.
- **Quem faz:** a pessoa que hoje confere canhoto e libera o faturamento. O dono escolhe a amostra e olha o resultado na sexta.
- **Ferramenta:** a IA da conta corporativa, com a opção de não treinar com os dados. Ela lê cada foto e devolve uma linha: número da nota, data, se tem assinatura, se está legível. Se não achar o número, a instrução é deixar em branco, nunca completar.
- **A régua de fora:** a lista de notas da viagem, exportada do sistema. Uma fórmula na planilha compara. Não é a IA que diz se bateu.
- **A conferência:** a pessoa olha tudo o que não bateu e mais 10 que bateram, sorteados. Antes de começar, ela escreve em três linhas os erros que já viu em canhoto. Se quiser ir além, coloque 3 ou 4 canhotos com erro conhecido no meio da pilha. Pelo estudo, a dose precisa ser alta para fazer diferença, então trate isso como teste, não como garantia.
- **O que medir:** dias entre a entrega e o documento pronto para faturar, antes e depois. Minutos por canhoto. Quantos a IA marcou como divergentes. Nos 10 sorteados, quantos erros ela deixou passar. E, se plantou erro, quantos a pessoa achou.
- **Degrau de autonomia:** o primeiro, **sugere**. A IA lê e aponta. Nada é baixado no sistema nem faturado sem a pessoa.

Depois de um mês, a coluna "erros que a IA deixou passar nos sorteados" vale mais que qualquer porcentagem de catálogo. E se ela ficar zerada por muito tempo, desconfie primeiro da conferência, não comemore a IA.

## A pergunta que fica

Na sua empresa, quem confere o trabalho da IA sabe dizer, com número, quantos erros pegou no último mês?

<p class="refnota"><b>Nota do que ficou de fora.</b> Fiz a busca a partir do caso da Carsten, que não publicou estudo. Entraram seis. Ficaram de fora: (a) Dratsch et al. (Radiology, 2023), sobre radiologistas seguindo sugestão errada de IA em mamografia, porque só consegui ler o resumo e o contexto médico é distante; (b) "Safe Invoice Data Extraction" (ACM DocEng 2026), sobre validação automática de faturas, porque não consegui abrir o texto integral para conferir os números; (c) um working paper do NBER sobre radiologistas combinando a própria leitura com a da IA (w31422), porque trata de como o médico atualiza a opinião, outra pergunta; (d) um estudo de 2026 no arXiv sobre um segundo modelo revisando o primeiro (arXiv:2610.01471), técnico demais para o dono e que não li a fundo; (e) o caso Siimp [8], que entrou só como exemplo de promessa de fornecedor, não como evidência.</p>

## Referências

<p class="refnota">Mantidas no idioma original. Os links do SSRN recusam acesso automatizado; o PDF do estudo [5] foi lido na cópia indicada. O PDF do estudo [4] foi lido numa cópia pública do working paper.</p>

<p class="ref" id="ref-1">[1] Barzelay, Udi, Ophir Azulai, Inbar Shapira, Idan Friedman, Foad Abo Dahood, Madison Lee, and Abraham Daniels. 2026. "VAREX: A Benchmark for Multi-Modal Structured Extraction from Documents." arXiv:2603.15118, v2 April 9, 2026. IBM Research. Pré-publicação (preprint), sem revisão por pares confirmada. <a href="https://arxiv.org/abs/2603.15118">https://arxiv.org/abs/2603.15118</a></p>
<p class="ref" id="ref-2">[2] Wang, Yandi, Libin Zhan, Ziwei Huang, Tiancheng Luo, Yuxuan Jiang, Wang Dong, Leilei Gan, and Jun Chen. 2026. "From Recognition to Reasoning: Benchmarking and Enhancing MLLMs on Real-World Receipt Document Understanding." arXiv:2605.22413. Zhejiang University. Pré-publicação (preprint), sem revisão por pares confirmada. <a href="https://arxiv.org/abs/2605.22413">https://arxiv.org/abs/2605.22413</a></p>
<p class="ref" id="ref-3">[3] Kumar, Nitesh. 2026. "Beyond Logprobs: A Multi-Signal Confidence Engine for LLM-Based Document Field Extraction." arXiv:2606.24420. Perfios Software Solutions. Versão estendida de trabalho aceito no RobustifAI Workshop, IJCAI-ECAI 2026; o autor trabalha num fornecedor do setor. <a href="https://arxiv.org/abs/2606.24420">https://arxiv.org/abs/2606.24420</a></p>
<p class="ref" id="ref-4">[4] Dell'Acqua, Fabrizio. 2022. "Falling Asleep at the Wheel: Human/AI Collaboration in a Field Experiment on HR Recruiters." Working paper, Laboratory for Innovation Science, Harvard Business School. Working paper, sem revisão por pares. Resumo institucional: <a href="https://aiinstitute.hbs.edu/is-ai-making-your-team-lazy/">https://aiinstitute.hbs.edu/is-ai-making-your-team-lazy/</a>. Cópia do PDF: <a href="https://www.almendron.com/tribuna/wp-content/uploads/2023/09/falling-asleep-at-the-whee.pdf">https://www.almendron.com/tribuna/wp-content/uploads/2023/09/falling-asleep-at-the-whee.pdf</a></p>
<p class="ref" id="ref-5">[5] Fang, Kacey, Greg Powell, Jeffery Painter, Andrew Bate, and Michael Lingzhi Li. 2026. "The Right Amount of Wrong: Error Injection for AI Oversight." SSRN Working Paper 7108438, August 5, 2026. Harvard Medical School, GSK, London School of Hygiene and Tropical Medicine e Harvard Business School. Working paper com experimento pré-registrado, sem revisão por pares; dois autores são da GSK, parceira do estudo. <a href="https://doi.org/10.2139/ssrn.7108438">https://doi.org/10.2139/ssrn.7108438</a>. Cópia do PDF: <a href="https://javastats.com/publications/ssrn-7108438.pdf">https://javastats.com/publications/ssrn-7108438.pdf</a></p>
<p class="ref" id="ref-6">[6] Fu, Xinyu, Narayan Ramasubbu, and Dennis F. Galletta. 2026. "Knowing Is Not Enough: Information Retrievability as a Precondition to Effective LLM Oversight." arXiv:2609.01976. Georgia State University e University of Pittsburgh. Aceito para publicação no Journal of Management Information Systems (revisado por pares); versão lida é a pré-publicação. <a href="https://arxiv.org/abs/2609.01976">https://arxiv.org/abs/2609.01976</a></p>
<p class="ref" id="ref-7">[7] Abralog. 2026. "Carsten reduz espera de caminhões e eleva eficiência com gestão de dados." Abralog, November 24, 2026. Relato da empresa no Frota Summit 2026, com números informados por ela. <a href="https://www.abralog.com.br/noticias/carsten-reduz-espera-de-caminhoes-e-eleva-eficiencia-com-gestao-de-dados/">https://www.abralog.com.br/noticias/carsten-reduz-espera-de-caminhoes-e-eleva-eficiencia-com-gestao-de-dados/</a></p>
<p class="ref" id="ref-8">[8] Transporte Moderno. 2026. "IA corta em 95% o tempo de preenchimento do CT-e." Transporte Moderno, November 18, 2026. Estimativa do fornecedor (Siimp Sistemas). Material de fornecedor. <a href="https://transportemoderno.com.br/2026/11/18/ia-corta-em-95-o-tempo-de-preenchimento-do-ct-e/">https://transportemoderno.com.br/2026/11/18/ia-corta-em-95-o-tempo-de-preenchimento-do-ct-e/</a></p>

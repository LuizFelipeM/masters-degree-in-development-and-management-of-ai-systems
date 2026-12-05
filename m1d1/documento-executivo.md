# Decisão de abordagem para o suporte ao cliente

**Documento executivo** · E-commerce de médio porte · Alto volume de tickets  
**Decisão:** híbrido em fases. FAQ e triagem por regras agora. Classificador só se a duplicata continuar. Assistente generativo só no resíduo, com saída humana. Os números citados são os divulgados pelas empresas ou por seus fornecedores, não auditoria independente, e não são meta desta operação.

---

## 1. Contexto do problema

A empresa vende online em porte médio e discute quatro propostas: FAQ, classificador de tickets, assistente com modelo de linguagem e uma combinação com atendimento humano. A diretoria quer menos tempo de resposta, menos custo e menos chamado repetitivo.

Hoje a dúvida chega direto à fila. Não há etapa obrigatória que responda o que já é conhecido, junte duplicados ou separe o caso que exige pessoa. As dores se acumulam: volume alto, repetição e duplicata, tempo de resposta alto e custo que cresce porque a resposta da empresa é ampliar o time. Volume e repetição nascem da falta de triagem antes do chamado. Tempo e custo são efeito de fila e ficam visíveis porque a entrada não é filtrada.

O prejuízo, ainda sem medição interna, segue esse mecanismo: o ticket repetido consome o mesmo atendente que o caso novo; atraso em entrega, troca e pagamento gera recontato; a fila cheia tira tempo da exceção. O escopo é só o suporte reativo. Fora dele ficam recomendação, preço, fraude e a decisão final de reembolso ou exceção comercial.

Premissas usadas adiante: o time já reconhece perguntas frequentes; há histórico, sem projeto de rotulagem; a tolerância a erro em pedido, pagamento e troca é baixa. Não há meta numérica nem orçamento fechado neste material.

## 2. Hipóteses de solução

Não há uma solução que ataque entrada e fila com o mesmo custo e o mesmo risco. A ordem de teste importa tanto quanto a tecnologia.

### 2.1 Regras e FAQ

FAQ escrito pelo suporte, com as dúvidas que o time já vê repetir, e triagem de perguntas fechadas antes da abertura do chamado. Se a regra casa, a resposta encerra o contato ou pede um dado objetivo, como o código de rastreio. Se não casa, abre ticket já separado para uma pessoa. Cada resposta tem dono e data de revisão.

Atua na entrada, que é a causa. É a opção mais barata e a mais rápida: o gasto é conteúdo e um ajuste leve no canal, sem custo por mensagem. O limite é a cobertura. Fora da lista, ou com política vencida, a regra erra ou não responde. O erro é visível e pode ser desligado.

O marketplace Carousell, com cerca de 30 mil tickets por mês, usa central de ajuda e um agente que aponta o artigo certo. A central passa de 1,1 milhão de visitas por mês. O desvio publicado é de 24% das dúvidas gerais e de 7% de todos os contatos; 77% dos tickets restantes são respondidos em menos de 24 horas [1]. A diferença entre os dois percentuais importa: autoatendimento rende no motivo simples e rende pouco no total se a maior parte do volume for exceção.

### 2.2 Classificador

Modelo treinado no histórico para agrupar parecidos, apontar duplicados e mandar o caso ao motivo certo. Não fala com o cliente e não impede a abertura. Encurta o manuseio e, com o tempo, mostra motivos que deveriam entrar no FAQ.

Não é o primeiro passo. O time já nomeia boa parte do que se repete. Treinar antes de medir o FAQ gasta rótulo e retreino para redescobrir categorias conhecidas. Passa a fazer sentido se, depois das regras, ainda houver duplicata escrita de formas muito diferentes.

A IBM roteia tickets de suporte de software com modelos de classificação em 67 linhas de produto. Em 2021 a acurácia geral foi de 88% em mais de um milhão de tickets. No terceiro trimestre de 2022, a empresa estimou mais de 57 mil horas poupadas no roteamento de mais de 228 mil tickets, acima de US$ 5 milhões frente ao roteamento manual [2]. O artigo também descreve retreino e vigilância de deriva: o modelo não se mantém sozinho. A Uber, num assistente que sugere categoria e resposta pronta ao atendente, reduziu em mais de 10% o tempo de resolução em inglês na primeira versão; a versão com rede neural, em teste A/B, reduziu mais 6,6% o tempo de manuseio em relação à anterior, com retreino automático porque o desempenho decai [3]. São ganhos de fila, não de volume de abertura, e bem menores do que o discurso de “a IA resolve o suporte”.

### 2.3 Assistente com modelo de linguagem

Conversa em linguagem livre. Dois papéis, que não devem estrear juntos: copiloto, em que a pessoa envia a mensagem, e atendimento direto ao cliente. Cobre pergunta aberta e caso composto. Pode consultar a base curada e o status do pedido. Custa inferência, revisão e integração em toda conversa. Sem filtro, o custo sobe justo no trecho repetitivo, que a regra resolveria por custo quase fixo. O erro também muda de natureza: política inventada, prazo que o sistema não confirma, dado de outro pedido.

A Klarna divulgou, no primeiro mês do assistente (fevereiro de 2024), 2,3 milhões de conversas, cerca de dois terços dos chats, trabalho equivalente a 700 agentes em tempo integral, satisfação no nível dos humanos, queda de 25% em consultas repetidas e resolução de menos de 2 minutos, contra 11 minutos antes. A estimativa da própria empresa foi de US$ 40 milhões de melhora de lucro em 2024 [4]. Em maio de 2025 o CEO afirmou que o peso do custo na organização do atendimento produziu qualidade menor, e que o cliente precisa poder falar com uma pessoa. A empresa manteve o assistente na maior parte dos contatos e abriu um piloto humano; o discurso passou a ser velocidade da máquina e julgamento da pessoa, não substituição [5].

A varejista New Look, com média de 9.500 contatos por semana, lançou agentes de IA em e-mail e chat no fim de 2024. O relato do fornecedor aponta 42% das dúvidas resolvidas sem pessoa, 305.761 contatos desviados, primeira resposta de 16,5 horas para 5 minutos e produtividade do atendente 66% maior, com copiloto de tom e macros. Os agentes operam sem integração com os sistemas de retaguarda. Na central de ajuda, 88% dos visitantes encontram a resposta sem abrir ticket [6]. O caso mostra o teto de um generativo sem consulta ao pedido: resolve o que está no texto da política e não o status daquele pedido.

### 2.4 Híbrido em fases

**Fase 1.** FAQ e triagem, com saída humana em todo passo. Medir desvio, recontato, satisfação e tempo do que resta na fila.  
**Fase 2.** Classificador apenas se a duplicata que a regra não pega continuar alta. O modelo organiza a fila e alimenta o FAQ. Não fala com o cliente.  
**Fase 3.** Assistente no motivo residual e caro. Copiloto primeiro. Canal direto só com base versionada, consulta ao pedido e bloqueio de tema sensível. A Klarna é o exemplo do que acontece quando a fase 3 vira a fase 1 e o critério dominante é custo [4][5].

## 3. Critérios e matriz

Escala ordinal. Em custo, tempo e risco, baixo é melhor. Em precisão, manutenção, escalabilidade e governança, alto é melhor. A coluna híbrida é o caminho em fases, não a soma de ligar tudo no primeiro dia. Os patamares de precisão e de risco usam os casos da seção 2.

| Critério | Regras e FAQ | Classificador | Assistente (LLM) | Híbrido em fases |
| --- | --- | --- | --- | --- |
| Custo de implantação | Baixo | Médio | Alto | Baixo; sobe por fase |
| Custo operacional | Baixo, fixo | Médio; retreino [2][3] | Alto em todo ticket [4][5] | Contido |
| Tempo até o efeito | Semanas | Médio | Médio a longo | Curto na fase 1 |
| Precisão esperada | 24% das dúvidas gerais; 7% do total [1] | 88% no roteamento [2]; 6,6% a 10% de tempo [3] | 42% sem sistema de pedido [6] | Regra no repetitivo; geração no permitido |
| Risco de erro | Conteúdo genérico ou vencido | Fila errada | Resposta inventada ou dado indevido [5] | Porta: base, pedido e humano |
| Manutenção | Edição manual | Retreino [2][3] | Base única | Começa no conteúdo |
| Escalabilidade | Alta no FAQ conhecido | Alta na fila; não reduz abertura | Alta no texto; custo sobe com uso | Repetido sai antes da inferência |
| Governança | Alta | Média | Baixa sem escopo | Alta antes do assistente |

Regras ganham em custo, prazo e governança. O classificador organiza a fila. O assistente foi o que mais encurtou resposta e o que mais expõe a marca quando o custo manda na qualidade. O híbrido gasta primeiro na causa.

## 4. Impacto financeiro

Não há volume nem custo por ticket desta empresa, então não há economia prometida em reais. Há uma conta para preencher e uma faixa publicada para não confundir escala.

Economia da fase 1 ≈ tickets do mês × parcela desviada × custo médio do ticket. A parcela desviada, nos casos de central de ajuda, ficou em 7% de todos os contatos e em 24% das dúvidas gerais [1]. Quem já chegou à central, no caso New Look, deixou de abrir ticket em 88% das visitas [6]. São denominadores diferentes: o segundo não se aplica à fila inteira. Um e-commerce médio deve orçar a fase 1 na faixa de Carousell, não na de um assistente que absorve dois terços dos chats.

O classificador, na IBM, passou de US$ 5 milhões num trimestre porque o denominador era enorme: mais de 228 mil tickets só naquele trimestre, em dezenas de linhas de produto [2]. A Uber mediu ganho de tempo na casa de um dígito percentual [3]. Para esta empresa, a fase 2 só se paga se a hora de triagem manual que sobrar depois do FAQ custar mais que rótulo, treino e retreino.

O número de US$ 40 milhões da Klarna é estimativa da própria companhia para 2024, sobre uma base de 2,3 milhões de conversas num único mês e 150 milhões de consumidores [4]. Não é premissa transferível. O fato posterior é o que entra na decisão: quando o custo predominou, a qualidade caiu e a empresa voltou a garantir humano [5]. Nesta operação, ligar o assistente em todo ticket troca salário por fatura de inferência antes de saber qual fatia é repetitiva.

## 5. Evidência de qualidade da fase 1

A fase 1 precisa de um teste, não de uma impressão do time.

**Antes de publicar.** Classificar quatro semanas de tickets em “já existe resposta estável” e “exige pessoa ou status do pedido”. A primeira parcela é o teto do que o FAQ pode desviar. Se ela for pequena, a hipótese de causa enfraquece e a conversa sobre fase 2 começa mais cedo, ainda com a regra no ar para o que for estável.

**Depois de quatro a seis semanas**, comparar com a semana-base:

| Medida | Para que serve | Referência publicada, não meta copiada |
| --- | --- | --- |
| Contatos encerrados sem ticket, no total e nas dúvidas gerais | Separa ganho real de volume | 7% de tudo e 24% das dúvidas gerais [1] |
| Visitas à ajuda que não viram ticket | Qualidade do conteúdo para quem o achou | 88% [6] |
| Recontato depois da resposta automática | Pega FAQ genérico ou vencido | Klarna usou a queda de repetição como sinal de acerto [4] |
| Satisfação de quem foi desviado e de quem ficou na fila | Impede comemorar volume às custas do cliente | Paridade com humano foi a régua inicial da Klarna [4]; o episódio de 2025 mostra que ela não basta se o humano sumir [5] |
| Tempo de primeira resposta da fila que restou | Mostra se o time ficou mais leve | 77% em menos de 24 h no residual da Carousell [1] |

**Porta.** A fase 1 segue se o desvio das dúvidas gerais aparecer nessa ordem de grandeza e o recontato não subir. A fase 2 abre se a duplicata continuar alta em texto que a árvore não reconhece. A fase 3 abre se o resíduo for caro, a resposta puder ser checada no pedido e existir bloqueio de tema sensível. Copiloto antes do canal direto, como no ganho de produtividade com sugestão de macro da New Look [6], e não como atendimento autônomo de cara.

## 6. Recomendação, limites e riscos

**Fazer agora:** FAQ do suporte e triagem na abertura, com pessoa disponível em todo passo.  
**Não fazer agora:** classificador e assistente na frente do cliente.  
**Reavaliar com os números da seção 5.**

A alavanca mais barata é a resposta conhecida antes da fila [1][6]. Esse conteúdo depois impede o assistente de improvisar política. Regra vencida se desliga; categoria errada manda à fila errada [2]; resposta generativa errada chega ao cliente [5]. O limite aceito é a fase 1 não entender pergunta fora do script. Sem volume próprio não há economia em reais; se o grosso for exceção, o FAQ desvia pouco; antecipar a fase 3 desfaz a recomendação.

| Risco da solução escolhida | Mitigação |
| --- | --- |
| FAQ genérico ou vencido | Resposta só para política estável; dono e data; status do pedido vai para humano |
| Triagem que prende o cliente | Atalho humano em todo passo; medir abandono |
| Queda de ticket obtida à força | Ler juntos desvio, recontato, satisfação e tempo da fila restante |
| Classificador ou assistente em paralelo, “para ganhar tempo” | Não abrir fase sem a porta da seção 5 |
| Assistente em todo atendimento, ou base divergente do FAQ | Lista fechada de motivos; uma fonte versionada; copiloto primeiro |
| Dado de outro pedido ou instrução interna no modelo | Ferramenta restrita ao pedido autenticado |

**Síntese.** Aprovar regras e FAQ, medir pela seção 5 e condicionar qualquer modelo à porta. Neste ciclo o generativo aumentaria o custo do contato repetitivo e o risco de informar mal, sem remover a causa do volume.

## 7. Fontes

1. Zendesk. *Carousell expands with multilingual self-service*. Publicado em 23 set. 2020; página atualizada em 26 set. 2024. https://www.zendesk.com/customer/carousell/
2. Ackerman, S.; Alexander, L.; Bennett, M.; Chen, D.; Farchi, E.; Houseknecht, A.; Santhanam, P. Deploying automated ticket router across the enterprise. *AI Magazine*, v. 44, p. 97–111, 2023. https://doi.org/10.1002/aaai.12079
3. Uber Engineering. *Scaling Uber’s Customer Support Ticket Assistant (COTA) System with Deep Learning*. 23 ago. 2018. https://www.uber.com/us/en/blog/cota-v2/
4. Klarna. *Klarna AI assistant handles two-thirds of customer service chats in its first month*. 27 fev. 2024. https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/ — os mesmos números estão em OpenAI, *Klarna’s AI assistant does the work of 700 full-time agents*, https://openai.com/index/klarna/
5. CX Dive. *Klarna changes its AI tune and again recruits humans for customer service*. 9 mai. 2025. https://www.customerexperiencedive.com/news/klarna-reinvests-human-talent-customer-service-AI-chatbot/747586/
6. Zendesk. *New Look cuts FRT by 99.5% with Zendesk AI agents*. Publicado em 27 out. 2025. https://www.zendesk.com/customer/new-look/

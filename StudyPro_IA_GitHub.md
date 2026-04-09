**FACULDADE DE TECNOLOGIA ROCKETSEAT**

**PÓS-GRADUAÇÃO**

**DISCIPLINA: IA GENERATIVA E ALTA PERFORMANCE**

**NATHÃN MACCARI**

**STUDYPRO IA – ASSISTENTE ESPECIALIZADO DE ESTUDOS E ALTA PERFORMANCE
NO GOOGLE NOTEBOOKLM**

Cuiabá - MT

2026

**NATHÃN MACCARI**

**STUDYPRO IA – ASSISTENTE ESPECIALIZADO DE ESTUDOS E ALTA PERFORMANCE
NO GOOGLE NOTEBOOKLM**

> Trabalho apresentado à Faculdade de Tecnologia Rocketseat, na
> disciplina IA Generativa e Alta Performance, como requisito avaliativo
> do desafio prático de criação de um assistente especializado com o
> Google NotebookLM.

Cuiabá - MT

2026

# 1 INTRODUÇÃO

O avanço da inteligência artificial generativa vem transformando a forma
como estudantes e profissionais acessam, organizam e utilizam
informações. Em um cenário de excesso de conteúdo, leituras fragmentadas
e necessidade constante de atualização, torna-se essencial adotar
ferramentas capazes de converter materiais dispersos em conhecimento
aplicável. Nesse contexto, o Google NotebookLM destaca-se como um
assistente de pesquisa apoiado em fontes selecionadas pelo usuário,
permitindo interações contextualizadas e maior confiabilidade nas
respostas.

A proposta deste trabalho é apresentar o desenvolvimento conceitual do
StudyPro IA, um assistente especializado de estudos e alta performance
construído no Google NotebookLM. A solução foi idealizada para apoiar
estudantes de graduação, pós-graduação, candidatos a concursos públicos
e profissionais em formação continuada, oferecendo suporte para leitura
orientada, revisão de conteúdos, síntese de informações e preparação
para avaliações.

Além de configurar um assistente, o desafio exige a atuação sob duas
perspectivas complementares: a de criador de produto, responsável por
definir problema, público, proposta de valor e experiência de uso; e a
de engenheiro de prompts, encarregado de estruturar instruções capazes
de orientar a IA para resultados úteis, objetivos e coerentes com o
propósito pedagógico do projeto.

Assim, o StudyPro IA foi concebido como uma solução prática para elevar
a produtividade acadêmica, reduzir o tempo gasto com buscas manuais e
melhorar a qualidade do estudo a partir de interações fundamentadas nas
fontes inseridas no notebook. O resultado esperado é um ambiente de
aprendizagem mais organizado, eficiente e aderente aos princípios de
alta performance.

# 2 OBJETIVOS

## 2.1 Objetivo geral

Desenvolver a proposta de um assistente especializado no Google
NotebookLM, denominado StudyPro IA, com foco em apoio aos estudos,
organização do conhecimento e promoção de alta performance acadêmica.

## 2.2 Objetivos específicos

> • identificar um problema real relacionado à dificuldade de
> organização e revisão de conteúdos de estudo;
>
> • definir o público-alvo, a proposta de valor e as funções centrais do
> assistente;
>
> • estruturar uma base de conhecimento adequada para uso no NotebookLM;
>
> • desenvolver prompts especializados para diferentes situações de
> aprendizagem;
>
> • demonstrar como a ferramenta pode contribuir para produtividade,
> foco e retenção do conhecimento;
>
> • analisar limitações, cuidados éticos e boas práticas no uso da IA
> generativa em contextos educacionais.

# 3 FUNDAMENTAÇÃO DO PROJETO

O Google define o NotebookLM como um assistente de pesquisa impulsionado
por inteligência artificial, voltado à organização de ideias e à
interação com conteúdos fornecidos pelo próprio usuário. Entre suas
capacidades, a plataforma permite adicionar fontes como PDFs, websites,
vídeos do YouTube, arquivos de áudio, Google Docs e Google Slides,
mantendo as respostas vinculadas ao material carregado no notebook.

Um dos diferenciais mais relevantes da ferramenta é o mecanismo de
respostas fundamentadas nas fontes, com citações em linha. Esse recurso
amplia a transparência do processo, favorece a verificação das
informações e reduz o risco de respostas descontextualizadas, o que é
especialmente importante em ambientes de estudo e produção acadêmica.

De acordo com orientações oficiais do Google, cada notebook pode reunir
um conjunto amplo de materiais, permitindo ao usuário trabalhar um tema
ou projeto específico a partir de múltiplas perspectivas. Isso torna a
plataforma adequada para cenários em que há grande volume de leituras,
como disciplinas de pós-graduação, revisões bibliográficas, preparação
para provas e construção de trabalhos científicos.

Outro recurso importante é a geração de materiais de apoio a partir das
fontes. O NotebookLM passou a oferecer funcionalidades como Audio
Overviews, que convertem documentos em conversas em áudio, além de
recursos voltados à aprendizagem, como guias de estudo, questões de
revisão e apoio tutorial. Tais características reforçam o potencial da
ferramenta para aprendizagem ativa e personalização do estudo.

# 4 PROPOSTA DO ASSISTENTE STUDYPRO IA

## 4.1 Nome e conceito do produto

O nome StudyPro IA foi escolhido para comunicar, de maneira direta, a
união entre estudo, profissionalização e inteligência artificial. O
assistente é concebido como um parceiro de aprendizagem capaz de
transformar materiais brutos em conteúdos sintetizados, organizados e
reutilizáveis.

Sua concepção parte da ideia de que estudar com desempenho elevado não
depende apenas de tempo disponível, mas principalmente de método,
clareza de prioridades e qualidade da revisão. Nesse sentido, o produto
busca atuar como uma camada inteligente de mediação entre o estudante e
suas fontes.

## 4.2 Problema a ser resolvido

Estudantes frequentemente acumulam apostilas, slides, artigos, anotações
e vídeos sem conseguir organizar esses materiais de forma estratégica.
Isso gera perda de tempo, dificuldade para localizar conceitos
importantes e insegurança na preparação para avaliações e apresentações.

O StudyPro IA foi projetado para enfrentar esse problema ao centralizar
as fontes em um único notebook e utilizar a IA para resumir, explicar,
comparar, revisar e priorizar conteúdos relevantes.

## 4.3 Público-alvo

O público-alvo do assistente é composto por estudantes de graduação e
pós-graduação, candidatos a concursos, profissionais em processo de
certificação e docentes interessados em estruturar materiais de ensino.
Trata-se de um público que lida com grande volume de informação e
necessita de mecanismos que acelerem a compreensão sem comprometer a
qualidade.

## 4.4 Proposta de valor

A proposta de valor do StudyPro IA consiste em transformar conteúdo
disperso em conhecimento utilizável. Em vez de atuar como um chatbot
genérico, o assistente trabalha sobre fontes previamente selecionadas,
promovendo respostas mais contextualizadas, sínteses orientadas ao
objetivo do usuário e suporte contínuo à revisão. Seu valor central está
na economia de tempo, no aumento da organização cognitiva e na ampliação
da eficiência do estudo.

# 5 ESTRUTURAÇÃO NO GOOGLE NOTEBOOKLM

## 5.1 Curadoria das fontes

Para que o assistente opere com qualidade, a etapa de curadoria é
decisiva. Devem ser inseridos documentos confiáveis, atualizados e
aderentes ao objetivo do estudo, como apostilas, textos-base da
disciplina, artigos acadêmicos, legislações, normas técnicas, slides do
professor e anotações próprias.

A qualidade das respostas depende diretamente da qualidade dessas
fontes. Portanto, a lógica do produto pressupõe menos volume aleatório e
mais seleção intencional do material que servirá de base para as
interações.

## 5.2 Organização temática do notebook

O notebook deve ser organizado por disciplina, projeto ou eixo temático.
Essa segmentação evita confusão entre assuntos, facilita a manutenção do
contexto e melhora a recuperação de informações. Em cenários acadêmicos,
é recomendável criar um notebook específico para cada matéria ou para
cada trabalho em desenvolvimento.

## 5.3 Configuração do comportamento do assistente

Embora o NotebookLM trabalhe de forma orientada às fontes, o
comportamento final da experiência depende da maneira como o usuário
interage com o sistema. Por isso, o desenho do StudyPro IA inclui
prompts que delimitam o papel do assistente, o formato das respostas e o
foco esperado em cada solicitação. Essa camada de instrução é essencial
para transformar a ferramenta em uma solução especializada e
consistente.

# 6 ENGENHARIA DE PROMPTS DO STUDYPRO IA

A engenharia de prompts é a etapa responsável por orientar a IA para
tarefas específicas e resultados de maior qualidade. No StudyPro IA, os
prompts foram planejados para atender diferentes momentos do ciclo de
aprendizagem: leitura inicial, compreensão, revisão, comparação,
preparação para avaliação e comunicação oral.

| **Tipo de prompt**      | **Objetivo**                          | **Exemplo de instrução**                                                                                                                   |
|-------------------------|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Resumo didático         | Sintetizar conteúdo extenso.          | Com base exclusivamente nas fontes, produza um resumo didático destacando conceitos centrais e pontos com maior probabilidade de cobrança. |
| Explicação simplificada | Facilitar compreensão inicial.        | Explique o tema em linguagem simples, preservando a precisão conceitual e utilizando exemplos quando possível.                             |
| Revisão para prova      | Transformar conteúdo em estudo ativo. | Crie um guia de revisão rápida com tópicos curtos, palavras-chave e conceitos essenciais.                                                  |
| Perguntas e respostas   | Fixar o conteúdo.                     | Elabore 10 perguntas com respostas objetivas com base nas fontes carregadas.                                                               |
| Comparação conceitual   | Diferenciar teorias e autores.        | Compare os principais conceitos presentes nas fontes, apontando semelhanças, diferenças e aplicações práticas.                             |
| Priorização de estudo   | Direcionar esforço e foco.            | Identifique os tópicos mais relevantes para avaliação e organize-os em ordem de prioridade.                                                |
| Roteiro oral            | Apoiar apresentações.                 | Gere um roteiro curto com introdução, desenvolvimento e conclusão sobre o tema estudado.                                                   |

Os prompts acima mostram que o valor do assistente não está apenas na
presença da IA, mas na clareza das instruções. Quanto mais específico
for o pedido em relação ao objetivo, ao formato da resposta e ao limite
de uso das fontes, melhor tende a ser o resultado obtido.

No contexto da alta performance, a engenharia de prompts possibilita
reduzir retrabalho e obter respostas mais próximas da necessidade do
usuário já na primeira interação. Isso gera ganho de tempo, maior foco e
uso mais estratégico do conhecimento disponível.

# 7 FLUXO DE USO DO ASSISTENTE

O fluxo de uso do StudyPro IA pode ser descrito em cinco etapas. A
primeira consiste na definição do objetivo de estudo, como preparar-se
para uma prova, compreender um artigo ou revisar uma disciplina
completa. A segunda etapa corresponde à seleção e inserção das fontes
relevantes no NotebookLM.

Na terceira etapa, o usuário realiza interações iniciais para mapear o
conteúdo, solicitar resumos, identificar conceitos-chave e verificar
lacunas de compreensão. Em seguida, na quarta etapa, o assistente passa
a ser utilizado em modo de aprofundamento, com perguntas dirigidas,
comparações, geração de guias de revisão e elaboração de questões.

Por fim, a quinta etapa corresponde ao uso orientado para performance,
em que o sistema ajuda a priorizar tópicos, estruturar revisões curtas,
criar roteiros de apresentação e até gerar materiais em áudio para
reforço de aprendizagem. Dessa forma, o NotebookLM deixa de ser apenas
um repositório de fontes e passa a operar como um ambiente de estudo
assistido.

# 8 CONTRIBUIÇÕES PARA ALTA PERFORMANCE

O conceito de alta performance, aplicado ao contexto acadêmico, envolve
mais do que produtividade acelerada. Ele pressupõe foco, consistência,
qualidade na execução, capacidade de aprender continuamente e uso
inteligente dos recursos disponíveis. O StudyPro IA contribui para esse
objetivo ao reduzir o esforço operacional de buscar, reler e reorganizar
conteúdos manualmente.

Entre os principais ganhos proporcionados pela solução, destacam-se:
otimização do tempo de estudo; melhoria da retenção por meio de revisão
ativa; redução da sobrecarga cognitiva causada pelo excesso de
informação; maior clareza sobre prioridades; e possibilidade de
personalização da aprendizagem conforme o nível de conhecimento do
usuário.

Além disso, o assistente favorece o desenvolvimento de autonomia, pois o
estudante deixa de depender exclusivamente de materiais prontos e passa
a construir trilhas de estudo baseadas em suas próprias fontes. Isso
fortalece o protagonismo do aprendiz e amplia a efetividade do processo
educativo.

# 9 LIMITAÇÕES, RISCOS E CUIDADOS ÉTICOS

Apesar de suas vantagens, o uso do NotebookLM exige leitura crítica e
responsabilidade acadêmica. Como a ferramenta responde com base nas
fontes disponibilizadas, materiais incompletos, enviesados ou
desatualizados podem comprometer o resultado. Assim, a curadoria das
fontes permanece como responsabilidade essencial do usuário.

Outro cuidado importante está relacionado ao uso ético da IA generativa.
O assistente deve ser compreendido como apoio à aprendizagem e não como
substituto do esforço intelectual do estudante. A utilização adequada
pressupõe conferência das informações, interpretação própria do conteúdo
e respeito às normas institucionais sobre autoria e integridade
acadêmica.

Também é necessário considerar aspectos de privacidade e
confidencialidade ao inserir documentos na plataforma, evitando o envio
de conteúdos sensíveis sem a devida autorização. Em síntese, a alta
performance apoiada por IA deve estar associada à qualidade do
julgamento humano, e não à dependência automática da ferramenta.

# 10 CONCLUSÃO

O desenvolvimento do StudyPro IA demonstra que a criação de um
assistente especializado com o Google NotebookLM pode ir muito além da
simples configuração de uma ferramenta de inteligência artificial.
Quando se combinam visão de produto, curadoria de fontes e engenharia de
prompts, torna-se possível construir uma solução com utilidade concreta,
foco definido e impacto real na aprendizagem.

A proposta apresentada atende ao desafio prático da disciplina ao
evidenciar como a IA generativa pode ser aplicada de forma estratégica
em estudos e alta performance. O assistente foi concebido para resolver
um problema claro, possui público-alvo bem delimitado, funções coerentes
com a plataforma e um conjunto de interações planejadas para gerar valor
em diferentes momentos do processo de aprendizagem.

Conclui-se, portanto, que o StudyPro IA constitui uma proposta viável,
relevante e alinhada às demandas contemporâneas de produtividade
acadêmica. Seu maior diferencial está em utilizar a inteligência
artificial de forma contextualizada, fundamentada e orientada a
resultados, transformando fontes dispersas em conhecimento organizado,
acionável e útil para o desempenho do estudante.

# REFERÊNCIAS

GOOGLE. Learn about NotebookLM. Google NotebookLM Help. Disponível em:
\<https://support.google.com/notebooklm/answer/16164461\>. Acesso em: 9
abr. 2026.

GOOGLE. Introducing NotebookLM. Google Blog, 12 jul. 2023. Disponível
em:
\<https://blog.google/innovation-and-ai/technology/ai/notebooklm-google-ai/\>.
Acesso em: 9 abr. 2026.

GOOGLE. NotebookLM now lets you listen to a conversation about your
sources. Google Blog, 11 set. 2024. Disponível em:
\<https://blog.google/innovation-and-ai/products/notebooklm-audio-overviews/\>.
Acesso em: 9 abr. 2026.

GOOGLE. 8 expert tips for getting started with NotebookLM. Google Blog,
18 out. 2024. Disponível em:
\<https://blog.google/innovation-and-ai/products/notebooklm-beginner-tips/\>.
Acesso em: 9 abr. 2026.

GOOGLE. 6 ways to use NotebookLM to master any subject. Google Blog, 8
set. 2025. Disponível em:
\<https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-student-features/\>.
Acesso em: 9 abr. 2026.

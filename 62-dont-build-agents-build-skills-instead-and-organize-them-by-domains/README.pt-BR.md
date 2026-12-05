| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# Não crie agentes, crie Skills. E organize-as por domínios.

_Uma proposta de arquitetura para organizar, descobrir e compor Agent Skills em ambientes corporativos._

**Resumo**: Minha proposta é mudar a forma como pensamos a especialização em arquiteturas baseadas em agentes: em vez de criar um agente para cada especialidade, devemos tratar Skills como unidades de conhecimento procedural que podem ser descobertas, combinadas e utilizadas por agentes conforme a necessidade. Para que isso funcione em ambientes corporativos, defendo organizar as Skills por domínios de negócio e estabelecer relações explícitas de dependência e associação entre elas. Essa estrutura precisa ser acompanhada de um mecanismo de descoberta e resolução capaz de selecionar as capacidades relevantes e carregá-las sob demanda, sem sobrecarregar o contexto do modelo. Também precisamos de um runtime responsável por coordenar essa composição, executar ferramentas e aplicar governança, permissões e controles operacionais. O objetivo não é eliminar agentes, mas construir uma arquitetura em que a especialização esteja nas Skills e a inteligência de orquestração permita encontrar e compor a capacidade certa, no contexto certo e sob as permissões corretas.

---

Em dezembro de 2025, Barry Zhang e Mahesh Murag, da Anthropic, apresentaram a palestra "[Don't Build Agents, Build Skills Instead](https://www.youtube.com/watch?v=CEvIs9y1uog)". A discussão voltou a circular recentemente nas redes sociais e chamou minha atenção por levantar uma questão que considero cada vez mais relevante para a arquitetura de sistemas baseados em IA: estamos criando agentes especializados para resolver problemas que poderiam ser tratados por mecanismos mais simples e reutilizáveis?

Minha primeira reação à proposta foi de ceticismo. Disponibilizar centenas ou milhares de Skills para um agente parecia introduzir um problema evidente. Como evitar que tantas capacidades dificultem a descoberta da habilidade correta, aumentem o consumo de tokens e tornem o contexto cada vez mais complexo? Afinal, substituir dezenas de agentes por um catálogo extenso de instruções não significa necessariamente simplificar uma arquitetura. A complexidade pode apenas mudar de lugar.

Ainda assim, decidi examinar a proposta com mais atenção. Até então, meu raciocínio seguia outra direção. Em um artigo anterior, "[Além dos agentes generalistas: uma arquitetura baseada em micro-agentes](https://cpzjunior.substack.com/p/alem-dos-agentes-generalistas-uma)", explorei como distribuir responsabilidades entre agentes especializados, cada um com conhecimentos, instruções e ferramentas próprios. Eu já conhecia o conceito de Skills, mas a perspectiva apresentada pelos engenheiros da Anthropic me levou a reconsiderar como essas capacidades poderiam ser organizadas e utilizadas em uma arquitetura desse tipo. A questão passou a ser outra: será que precisamos de agentes diferentes para cada especialidade ou podemos manter agentes mais generalistas e delegar a especialização às Skills, incorporadas conforme a tarefa exige?

Isso não significa que arquiteturas multiagentes perderam sua relevância. Significa que precisamos distinguir especialização de conhecimento de independência de execução. A existência de uma especialidade, por si só, não justifica a criação de outro agente. Essa distinção muda a maneira de pensar a modularização e abre espaço para uma arquitetura em que as capacidades sejam independentes, reutilizáveis e organizadas segundo os domínios de negócio.

## Skills como unidade de especialização

Uma Skill representa uma capacidade reutilizável que reúne instruções, conhecimentos, procedimentos e recursos auxiliares necessários para realizar determinada atividade. Ela descreve como uma tarefa deve ser conduzida, quais informações precisam ser consideradas, quais ferramentas podem ser utilizadas e quais condições devem ser observadas durante a execução.

Em um ambiente de e-commerce, por exemplo, poderíamos ter Skills para análise de pedidos, validação de estoque, cálculo de frete, conciliação de pagamentos e detecção de pedidos suspeitos. Cada capacidade poderia ser desenvolvida, versionada e evoluída independentemente, sem exigir a criação de um agente específico.

Essa separação permite distinguir três elementos que frequentemente acabam misturados nas arquiteturas de agentes. O agente é responsável pelo raciocínio, pela interação e pela coordenação da tarefa. A Skill concentra o conhecimento procedural necessário para realizar uma atividade especializada. As Tools disponibilizam operações executáveis e integrações com sistemas externos. Uma ferramenta de consulta de estoque, por exemplo, pode ser utilizada por diferentes Skills, sem pertencer exclusivamente a nenhuma delas.

Uma Skill, portanto, não é simplesmente um agente menor ou um conjunto de ferramentas agrupadas. Ela não precisa possuir identidade própria, estado independente ou autonomia para tomar decisões. Seu papel é fornecer ao agente a especialização necessária para conduzir determinada atividade. Essa distinção é importante porque permite reaproveitar capacidades sem replicar estruturas de execução e coordenação.

Outro aspecto relevante da proposta da Anthropic é o carregamento progressivo, conhecido como progressive disclosure. Em vez de disponibilizar antecipadamente todo o conteúdo de todas as Skills, o agente recebe inicialmente informações básicas para identificar capacidades potencialmente relevantes. As instruções completas e os recursos auxiliares são carregados somente quando necessários. Isso reduz a quantidade de informações presentes no contexto e permite trabalhar com catálogos maiores sem transformar cada chamada ao modelo em uma apresentação de todas as capacidades disponíveis.

Entretanto, o carregamento progressivo resolve apenas parte do problema. Quando saímos de algumas dezenas de Skills e pensamos em centenas ou milhares, precisamos estabelecer uma estrutura que permita classificá-las, descobrir suas relações e compor conjuntos adequados para cada solicitação. É nesse ponto que a organização do catálogo passa a ser uma decisão arquitetural.

## Domínios como estrutura de organização

Minha proposta é organizar as Skills a partir dos domínios de negócio, utilizando conceitos do Domain-Driven Design (DDD). A intenção é preservar o contexto ao qual cada capacidade pertence, evitando que conhecimentos e procedimentos de diferentes partes da organização sejam agrupados em estruturas genéricas, sem uma delimitação clara de responsabilidades.

Em uma aplicação de e-commerce, poderíamos ter domínios como Operações, Logística, Financeiro e Relacionamento com Clientes. Dentro de Operações, por exemplo, existiria o subdomínio de Gestão de Pedidos, que reuniria capacidades relacionadas à análise, validação e processamento de pedidos. Essa estrutura poderia avançar por quantos níveis fossem necessários para representar adequadamente a organização do negócio.

É importante, entretanto, não confundir essa hierarquia com os limites de contexto definidos pelo DDD. Uma árvore de diretórios pode representar uma classificação funcional, mas não necessariamente corresponde aos Bounded Contexts da aplicação. Os limites de contexto determinam onde um modelo de domínio possui significado e responsabilidade próprios. A organização das Skills deve respeitar esses limites, sem impedir que capacidades sejam consumidas por outros contextos.

Uma Skill de cálculo de frete, por exemplo, pertence ao contexto de Logística, mas pode ser utilizada durante o processamento de um pedido em Operações. Isso não significa que os dois contextos devam compartilhar seus modelos de domínio ou que a capacidade de cálculo precise ser replicada. Significa apenas que existe uma relação entre responsabilidades distintas, que precisa ser representada sem introduzir acoplamento desnecessário.

A hierarquia organiza o catálogo, mas não deve determinar como as capacidades se relacionam durante a execução. Para representar essas conexões, proponho combinar a estrutura hierárquica com um grafo de relacionamentos, em uma abordagem semelhante à utilizada pelo Obsidian para conectar documentos por meio de referências.

## Relacionamentos e composição de capacidades

Cada Skill pode declarar em seus metadados as relações que mantém com outras capacidades. Essas relações precisam distinguir dependências necessárias à execução de associações que apenas ampliam as possibilidades de descoberta.

As dependências representam capacidades que precisam participar de determinada execução para que a tarefa seja concluída adequadamente. As Skills associadas, por outro lado, representam capacidades relacionadas funcional ou semanticamente, que podem ser relevantes conforme o contexto, mas não precisam ser carregadas automaticamente.

Considere uma Skill de análise de pedidos. Para realizar determinadas verificações, ela pode depender de validação de estoque e cálculo de frete. Ao mesmo tempo, pode estar relacionada a análise de custos e detecção de pedidos suspeitos. As primeiras representam dependências de execução; as demais ampliam o conjunto de possibilidades que o runtime pode considerar durante a descoberta.

Essa distinção evita que toda relação entre capacidades seja interpretada como uma obrigação de carregamento. Uma Skill relacionada não precisa participar de todas as execuções, assim como uma dependência não precisa ser recíproca. O grafo representa relações direcionadas e pode atravessar diferentes domínios, sem exigir que a hierarquia organizacional seja alterada.

Os relacionamentos podem ser declarados diretamente nos metadados da Skill:

```
---
name: order-analysis
description: Order analysis and processing.
domain: operations.order-management

dependencies:
  - operations.inventory.inventory-validation
  - operations.logistics.shipping-cost-calculation

related_skills:
  - finance.cost-management.cost-analysis
  - operations.risk-management.suspicious-order-detection
---
```

A aplicação pode interpretar essas referências e construir o grafo em memória, sem exigir inicialmente um banco de dados especializado. As próprias Skills funcionam como unidades de documentação e declaração de relacionamentos, permitindo que o catálogo seja versionado e administrado em conjunto com o restante do código, por exemplo, utilizando Git.

À medida que o modelo evolui, pode ser interessante distinguir outros tipos de relação. Uma referência a uma base documental, por exemplo, não representa necessariamente uma dependência de execução. Uma Skill pode precisar consultar informações de outra área sem precisar invocar uma segunda Skill. Da mesma forma, uma dependência pode ser obrigatória em determinado fluxo e condicional em outro.

Essa diferenciação evita que o grafo se transforme em uma representação genérica de qualquer tipo de relacionamento. Quanto mais claras forem as semânticas declaradas nos metadados, mais previsível será a composição realizada pelo runtime.

Também é necessário considerar dependências transitivas. Se uma Skill depende de outra que, por sua vez, depende de uma terceira, o runtime precisa resolver toda a cadeia antes de disponibilizar os recursos necessários à execução. Esse processo exige validação de referências, identificação de ciclos, compatibilidade entre versões e tratamento de dependências indisponíveis. A composição não pode depender apenas da leitura das relações imediatamente declaradas.

A combinação entre hierarquia e grafo oferece, assim, duas perspectivas complementares. A primeira preserva a organização por domínios e a responsabilidade de cada capacidade. A segunda permite que as Skills sejam combinadas conforme as necessidades da tarefa, mesmo quando pertencem a contextos diferentes.

## Descoberta e gerenciamento de contexto

Organizar o catálogo não resolve automaticamente o problema de selecionar as capacidades adequadas. A aplicação ainda precisa identificar um ponto de entrada para a descoberta, seja por navegação entre domínios, busca textual, classificação da solicitação ou seleção assistida pelo próprio modelo.

Considero importante separar esse processo em três etapas. A descoberta identifica as Skills potencialmente relevantes para a solicitação. A resolução determina quais capacidades precisam participar da execução, considerando suas dependências e restrições. O carregamento disponibiliza ao modelo somente as instruções, referências e recursos necessários para realizar a tarefa.

Essa separação é relevante porque encontrar uma Skill semanticamente relacionada não significa necessariamente encontrar todas as capacidades necessárias à execução. Uma busca pode identificar corretamente uma Skill de análise de pedidos, mas deixar de recuperar a capacidade de validação de estoque da qual ela depende. O problema não está na relevância do resultado inicial, mas na ausência de resolução estrutural das dependências.

Por isso, não considero adequado tratar a busca vetorial como requisito inicial da arquitetura. Metadados, referências explícitas e relacionamentos estruturados já permitem implementar um mecanismo de descoberta relativamente simples. Dependendo do catálogo, uma combinação de navegação hierárquica, filtros e busca textual pode ser suficiente. Mecanismos de recuperação semântica podem ser incorporados quando a ambiguidade das solicitações ou a diversidade das descrições justificar sua utilização.

Essas estratégias não são excludentes. A busca semântica pode identificar as capacidades candidatas, enquanto o grafo resolve suas dependências e amplia o conjunto de recursos necessários à execução. O importante é não confundir recuperação por similaridade com composição de capacidades.

Existe ainda uma questão fundamental sobre gerenciamento de contexto. Pedir ao modelo, por meio de um prompt, que ignore informações anteriores não significa removê-las do contexto. Se o histórico continua sendo enviado à API, ele continua fazendo parte da entrada do modelo e pode consumir tokens.

O controle efetivo depende da aplicação decidir quais mensagens, instruções e configurações serão encaminhadas a cada chamada. Isso inclui a montagem do system prompt, das mensagens de interação e das ferramentas disponibilizadas. O modelo não precisa conhecer antecipadamente todo o catálogo. A aplicação identifica as capacidades relevantes, resolve suas relações e prepara o contexto necessário para cada execução.

Essa responsabilidade é especialmente importante em ambientes corporativos, nos quais diferentes solicitações podem exigir conhecimentos, ferramentas e permissões completamente distintos. O contexto deve ser construído de acordo com a tarefa, e não acumulado indiscriminadamente ao longo das interações.

## O runtime como componente arquitetural

O runtime é o componente responsável por transformar o catálogo em capacidades efetivamente utilizáveis. Ele não deve ser tratado apenas como um mecanismo de montagem de prompts, mas como uma camada de orquestração que realiza descoberta, resolução de dependências, carregamento de recursos e controle de execução.

É nele que a estrutura hierárquica e o grafo passam a produzir valor operacional. A partir de uma solicitação, o runtime identifica as capacidades candidatas, verifica suas relações, resolve as dependências necessárias e disponibiliza ao agente as instruções e ferramentas pertinentes. Durante esse processo, também precisa lidar com versões incompatíveis, referências inexistentes e falhas na disponibilidade de recursos.

Em ambientes corporativos, essa responsabilidade envolve também governança. A seleção de uma Skill não deve conceder automaticamente acesso às ferramentas ou aos dados que ela menciona. As permissões precisam ser verificadas independentemente, considerando a identidade do usuário, a aplicação, a finalidade da operação e as políticas de acesso estabelecidas pela organização.

Essa separação é fundamental porque uma Skill também representa uma superfície de ataque. Suas instruções podem orientar o agente a consultar informações internas, utilizar ferramentas ou executar scripts. O fato de uma capacidade estar disponível no catálogo não significa que ela seja confiável ou que qualquer usuário possa utilizá-la.

O ciclo de vida das Skills precisa contemplar proveniência, versionamento, revisão, validação e publicação. Recursos executáveis devem operar em ambientes controlados, com limites de acesso e execução. Alterações precisam ser rastreáveis, e a organização deve conseguir identificar qual versão de uma Skill participou de determinada operação.

Também considero importante estabelecer níveis de confiança. Capacidades homologadas pela organização, mantidas por equipes responsáveis pelos domínios, não deveriam necessariamente receber o mesmo tratamento de Skills experimentais ou provenientes de fontes externas. Essa classificação permite aplicar políticas de publicação e utilização compatíveis com o risco de cada capacidade.

Em uma implementação com AWS Bedrock, por exemplo, seria possível desenvolver esse mecanismo utilizando diretamente a API Converse, por meio de chamadas como ConverseAsync ou ConverseStreamAsync, sem necessariamente adotar o serviço Bedrock Agents. A aplicação manteria o catálogo, executaria a descoberta, resolveria as dependências e montaria dinamicamente as mensagens e ferramentas disponibilizadas ao modelo.

Nesse cenário, o Bedrock forneceria a infraestrutura de interação com o modelo, enquanto a aplicação manteria o controle sobre a arquitetura de capacidades. A descoberta, a composição, o gerenciamento de contexto e a governança continuariam sendo responsabilidades do runtime desenvolvido pela organização.

Essa abordagem não está limitada ao Bedrock. O mesmo princípio pode ser implementado com outros provedores de modelos e diferentes mecanismos de armazenamento. A escolha entre utilizar serviços gerenciados ou desenvolver o runtime internamente dependerá dos requisitos de governança, integração, segurança, observabilidade e controle operacional.

O ponto central é reconhecer que a complexidade não desaparece ao reduzir o número de agentes. Ela passa a se concentrar em uma infraestrutura responsável por descobrir, compor e executar capacidades sob demanda. O runtime precisa, portanto, ser tratado como um componente crítico da arquitetura, com responsabilidades e critérios de qualidade claramente definidos.

## O que as pesquisas recentes começam a indicar

A discussão sobre substituir agentes especializados por Skills já aparece em trabalhos de pesquisa que investigam problemas relacionados à seleção, organização e composição de capacidades em larga escala. Embora apresentem abordagens e objetivos diferentes, esses estudos ajudam a compreender os limites da proposta e oferecem elementos para fundamentar a arquitetura.

O trabalho "[When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail](https://arxiv.org/abs/2601.04748)", de Xiaoxiao Li, investiga justamente quando um único agente equipado com Skills pode substituir um sistema multiagente. A pesquisa explora a possibilidade de representar comportamentos de agentes especializados como capacidades selecionáveis por um agente central.

Os experimentos indicam reduções de consumo de tokens e latência, mantendo precisão competitiva em determinados benchmarks. Entretanto, também apontam uma limitação importante: a seleção de Skills pode perder precisão quando o catálogo cresce e quando existem capacidades semanticamente semelhantes. Isso demonstra que o problema não está apenas na quantidade de capacidades disponíveis, mas também na dificuldade de distingui-las corretamente. A organização hierárquica aparece como uma possível estratégia para mitigar essa limitação.

Outro trabalho relevante é "[AgentSkillOS: Organizing, Orchestrating, and Benchmarking Agent Skills at Ecosystem Scale](https://arxiv.org/abs/2603.02176)", de Hao Li e colaboradores. A proposta organiza Skills em uma árvore de capacidades e utiliza pipelines baseados em grafos direcionados acíclicos para orquestrar sua execução. Os experimentos exploram catálogos que variam de 200 a 200 mil Skills, investigando os benefícios de uma organização estruturada em comparação com a invocação plana.

A relação com a arquitetura apresentada aqui é direta. A organização hierárquica facilita a navegação e a descoberta, enquanto as dependências estruturadas permitem compor capacidades sem exigir que todas estejam previamente disponíveis no contexto. Existe, entretanto, uma diferença de ênfase: minha proposta utiliza os domínios de negócio como referência para a classificação das Skills, procurando preservar os limites de responsabilidade definidos pela arquitetura corporativa.

Já o artigo "[Graph-of-Skills: Dependency-Aware Structural Retrieval for Massive Agent Skills](https://aclanthology.org/2026.emnlp-main.2614/)", publicado no EMNLP 2026, aborda um problema complementar: encontrar não apenas as Skills semanticamente relacionadas à tarefa, mas também suas dependências necessárias. A proposta constrói um grafo de capacidades e recupera um conjunto limitado de Skills, considerando relações estruturais e orçamento de contexto.

Esse trabalho é particularmente relevante porque demonstra a importância de separar recuperação semântica de resolução de dependências. Encontrar uma capacidade pertinente não garante que o conjunto necessário à execução tenha sido recuperado. O grafo passa a ser parte do mecanismo de descoberta, e não apenas uma estrutura de documentação.

Por fim, "[Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG](https://aclanthology.org/2026.findings-emnlp.172/)", publicado no Findings of EMNLP 2026, explora a transformação de bases de conhecimento corporativas em diretórios hierárquicos de Skills. O agente navega progressivamente pela estrutura, partindo de visões gerais até chegar aos documentos específicos. O trabalho também ressalta que essa estratégia não é universalmente superior: seu desempenho depende da estrutura e das características do conjunto de dados.

É importante distinguir o escopo e o estágio de validação dessas pesquisas. Graph-of-Skills foi publicado nos anais principais do EMNLP 2026, enquanto Corpus2Skill foi publicado no Findings da mesma conferência. Os trabalhos de Xiaoxiao Li e AgentSkillOS estão disponíveis como preprints no arXiv. Além disso, os resultados são obtidos em benchmarks e condições experimentais específicas. Eles ajudam a fundamentar a investigação, mas não comprovam que a mesma arquitetura terá desempenho superior em qualquer ambiente corporativo.

O que considero particularmente relevante é a convergência entre essas investigações. Organização hierárquica, descoberta estruturada, resolução de dependências e controle do contexto começam a aparecer como problemas centrais para arquiteturas baseadas em Skills. São justamente as dimensões que precisam ser consideradas quando saímos de demonstrações com poucas capacidades e pensamos em aplicações corporativas de maior escala.

## Quando ainda precisamos de múltiplos agentes?

A proposta não é eliminar agentes especializados em todos os cenários. Existem situações em que a separação continua sendo uma decisão arquitetural adequada, especialmente quando precisamos de identidades independentes, diferentes níveis de autonomia, isolamento de contexto, permissões distintas, ciclos de vida próprios ou execução paralela.

A distinção mais importante é entre especialização de capacidade e independência de execução. Se a diferença entre dois componentes está essencialmente no conhecimento ou nos procedimentos utilizados, uma Skill pode ser suficiente. Se existe uma necessidade real de autonomia, estado independente, isolamento ou coordenação de atividades simultâneas, um agente separado continua fazendo sentido.

Também existem situações em que a separação é necessária por razões de segurança e governança. Um agente responsável por uma operação financeira, por exemplo, pode exigir um contexto isolado, identidade operacional própria e políticas de autorização diferentes das utilizadas por um agente de atendimento. Nesse caso, a separação não decorre apenas da especialidade, mas de requisitos concretos de arquitetura e controle.

Portanto, a decisão de criar outro agente deve decorrer das características da execução, e não simplesmente da existência de uma nova especialidade. Skills e agentes não são alternativas mutuamente excludentes. Uma arquitetura pode utilizar agentes com diferentes níveis de autonomia, compartilhando um catálogo comum de capacidades.

## Como validar essa hipótese

Apesar dos indícios apresentados pelas pesquisas, considero essa arquitetura uma hipótese em exploração. Antes de adotá-la como padrão, seria necessário construir uma prova de conceito e comparar diferentes estratégias de descoberta e execução.

Uma avaliação poderia considerar quatro abordagens: disponibilizar todas as Skills ao agente, utilizar recuperação semântica para selecionar as capacidades relevantes, organizar as Skills por domínios e relacionamentos explícitos e, por fim, utilizar uma arquitetura multiagente especializada.

A comparação deveria considerar mais do que consumo de tokens ou latência. É necessário avaliar a precisão na seleção das capacidades, a taxa de conclusão das tarefas, a frequência de invocações desnecessárias, a resolução de dependências e a capacidade de executar solicitações que atravessam diferentes domínios.

Também seria importante avaliar o comportamento com catálogos crescentes e Skills com responsabilidades semanticamente próximas. Uma arquitetura que funciona bem com algumas dezenas de capacidades pode apresentar problemas completamente diferentes quando precisa lidar com milhares. O crescimento do catálogo deve ser acompanhado por testes que permitam identificar não apenas o custo de recuperação, mas também a qualidade da composição e a previsibilidade da execução.

Em ambientes corporativos, a avaliação precisa considerar ainda versionamento, rastreabilidade, observabilidade, controle de acesso e complexidade de manutenção. Uma arquitetura que reduz o consumo de tokens, mas exige um runtime excessivamente complexo e difícil de governar, pode representar uma troca pouco vantajosa.

A hipótese precisa demonstrar não apenas que é possível executar tarefas com menos agentes, mas que a organização por capacidades produz uma arquitetura mais simples de evoluir, integrar e manter. Essa é uma avaliação que precisa considerar o ciclo de vida completo da solução, desde a criação de uma Skill até sua utilização, monitoramento e eventual descontinuação.

## Uma arquitetura de capacidades em construção

A ideia de substituir parte dos micro-agentes por Skills muda a forma como podemos pensar a especialização em sistemas corporativos de IA. Em vez de criar um agente para cada domínio, podemos investigar uma arquitetura em que agentes utilizam capacidades modulares, organizadas de acordo com os domínios de negócio e conectadas por relacionamentos explícitos.

Nessa visão, os domínios preservam a organização e as responsabilidades do negócio; as Skills representam capacidades especializadas; o grafo estabelece suas relações e dependências; as Tools fornecem operações e integrações; e o runtime controla descoberta, composição, contexto, autorização e execução.

Os trabalhos recentes oferecem evidências interessantes para essa direção, mas também mostram que a seleção de capacidades, a organização de grandes catálogos e a composição de dependências continuam sendo problemas relevantes. Não existe motivo para assumir que uma arquitetura baseada em Skills será automaticamente mais eficiente em qualquer cenário. Sua adoção precisa ser orientada por requisitos concretos e validada em condições próximas às de sua utilização real.

Talvez o próximo avanço nas arquiteturas de agentes não esteja em criar agentes cada vez mais especializados, mas em construir infraestruturas capazes de distribuir especialização sob demanda.

Não precisamos necessariamente de um agente para cada especialidade. Precisamos de uma arquitetura capaz de encontrar, compor e executar a especialidade certa, no contexto certo e sob as permissões corretas.

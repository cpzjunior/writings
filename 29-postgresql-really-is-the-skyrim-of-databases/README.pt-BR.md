| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# PostgreSQL realmente é o Skyrim dos bancos de dados

_Um produto completo por si só, mas com uma comunidade capaz de transformá-lo em algo que seus próprios criadores talvez jamais conseguissem construir sozinhos._

**Resumo:** Eu vejo o PostgreSQL como o Skyrim dos bancos de dados não pela quantidade de extensões, mas porque é um produto completo que também funciona como uma plataforma aberta à comunidade. Sua arquitetura permite que terceiros adicionem novos modelos de dados, workloads e formas de execução sem abandonar a fundação original, levando o PostgreSQL a territórios que seus criadores jamais poderiam cobrir sozinhos. Essa extensibilidade, porém, também traz complexidade operacional quando as extensões se acumulam. No fim, a grandeza do PostgreSQL está justamente em não precisar fazer tudo para permitir que outras pessoas descubram até onde ele pode chegar.

------------------------------------------------------------------------

Há algum tempo, assisti a um vídeo do canal The Coding Gopher, no YouTube, em que apareceu uma piada que, a princípio, não deveria merecer tanta atenção: PostgreSQL é o Skyrim dos bancos de dados. A comparação me fez rir, mas também fiquei pensando nela por tempo demais. Quanto mais eu tentava encontrar os motivos pelos quais ela não fazia sentido, mais percebia que, de uma maneira estranhamente precisa, fazia.

À primeira vista, a comparação parece ser apenas uma brincadeira sobre a quantidade de coisas que existem ao redor dos dois. Skyrim tem uma comunidade que criou mods para alterar, expandir e reinventar praticamente todos os aspectos do jogo. PostgreSQL possui um ecossistema igualmente amplo de extensões. Até aí, a analogia funciona como uma boa piada de programador. Mas, quanto mais penso nela, mais percebo que a semelhança está em outro lugar.

Skyrim não precisa de mods para ser Skyrim. O jogo original é completo, enorme e perfeitamente capaz de sustentar centenas de horas de jogo por conta própria. Existem bugs, alguns bastante conhecidos, mas eles não impedem que você jogue, termine a história principal e explore o conteúdo das expansões. Eu mesmo terminei o jogo base e suas expansões sem instalar mods. Os mods não são o que torna Skyrim um jogo completo. Eles são interessantes porque permitem que outras pessoas alterem e expandam o jogo de maneiras que seus criadores não planejaram.

PostgreSQL parece seguir uma lógica parecida. Ele já é um produto completo por conta própria. Ainda assim, existe uma quantidade enorme de coisas construídas sobre ele, algumas tão grandes que chegam a mudar a categoria de problemas que o banco consegue resolver.

E é aí que a comparação começa a ficar interessante. O que faz PostgreSQL ser tão extensível? O que a comunidade conseguiu construir sobre essa fundação? E até onde é possível levar um banco de dados quando o produto original deixa espaço suficiente para que outras pessoas construam em cima dele?

## O produto vanilla já é grande

Uma das características mais curiosas do PostgreSQL é a quantidade de coisas que já estão dentro de um produto que muita gente ainda descreve simplesmente como “um banco relacional”. JSONB é um bom exemplo. PostgreSQL não se limita a armazenar uma string contendo JSON: possui um tipo de dados próprio, operadores específicos, funções para manipulação da estrutura e mecanismos de indexação como GIN. É possível combinar o modelo relacional tradicional com documentos sem precisar abandonar o banco ou introduzir outro datastore. Full Text Search segue uma lógica parecida, com tipos, operadores, configurações linguísticas e mecanismos de ranking suficientes para construir funcionalidades de busca textual diretamente no banco.

Mas a abrangência do produto vai muito além de JSON e busca textual. PostgreSQL possui um sistema de tipos bastante rico, que inclui arrays, ranges, enums, tipos compostos e tipos definidos pelo usuário. Esses tipos podem participar de expressões SQL, possuir operadores próprios e ser utilizados em índices. Isso faz com que o modelo de dados não fique limitado à combinação tradicional de strings, números e datas. O próprio usuário consegue representar conceitos específicos do domínio dentro do banco e fazer com que esses conceitos participem das operações que o sistema já sabe executar.

O mesmo acontece com a linguagem de consulta. PostgreSQL não oferece apenas SELECT, INSERT, UPDATE e DELETE com algumas variações. Window functions permitem realizar cálculos sobre conjuntos relacionados de linhas sem abandonar o contexto da consulta. CTEs permitem estruturar consultas complexas em etapas, enquanto recursive queries permitem percorrer estruturas hierárquicas e relacionamentos recursivos. Materialized views permitem persistir resultados de consultas para determinados padrões de acesso. Constraints permitem expressar regras de integridade diretamente no modelo, enquanto triggers e funções permitem colocar lógica adicional próxima aos dados.

Também existe uma quantidade significativa de mecanismos voltados para desempenho e operação em escala. PostgreSQL possui diferentes métodos de indexação, como B-tree, Hash, GiST, SP-GiST, GIN e BRIN, cada um adequado a diferentes estruturas de dados e padrões de consulta. Particionamento permite distribuir uma tabela lógica entre múltiplas partições, enquanto recursos de paralelismo permitem executar determinadas operações utilizando múltiplos processos. O sistema de planejamento e execução de consultas também possui uma variedade de estratégias para decidir como acessar e combinar os dados, em vez de simplesmente executar a consulta da maneira como ela foi escrita.

Quando chegamos à replicação e à operação do sistema, a lista continua. PostgreSQL possui streaming replication, logical replication, mecanismos de recuperação point-in-time e ferramentas para backup e restauração. Logical replication, em particular, permite selecionar quais dados serão replicados e construir arquiteturas que vão muito além do tradicional primary e read replica. Existem também recursos para monitoramento e diagnóstico, além de extensões oficiais e mecanismos internos que permitem observar o comportamento do próprio banco.

E existe ainda uma característica que talvez seja mais importante para a nossa discussão: PostgreSQL é programável. Funções podem ser escritas em SQL e PL/pgSQL, enquanto o sistema também suporta outras linguagens procedurais por meio de extensões. É possível criar funções, operadores, aggregates, casts e tipos próprios. Triggers podem reagir a eventos sobre os dados, e Foreign Data Wrappers permitem que o banco acesse fontes externas como foreign tables. A fronteira entre “dados armazenados” e “lógica executada pelo banco” é muito mais flexível do que a descrição de PostgreSQL como simplesmente um banco relacional costuma sugerir.

E essa lista ainda está longe de ser exaustiva. O ponto não é transformar este texto em um catálogo de funcionalidades, mas estabelecer o tamanho da fundação sobre a qual o restante da discussão será construído. PostgreSQL reúne dentro do mesmo produto armazenamento relacional, diferentes modelos de dados, mecanismos sofisticados de consulta, programação, indexação, particionamento, replicação, busca textual e integração com sistemas externos. Em outros contextos, partes desse conjunto poderiam aparecer distribuídas entre diferentes produtos.

Isso também muda a maneira como devemos interpretar o que vem depois. Quando uma extensão adiciona uma nova capacidade ao PostgreSQL, ela não está necessariamente compensando uma deficiência básica do banco. Ela está partindo de um sistema que já possui uma quantidade enorme de abstrações prontas e utilizando essas abstrações para resolver um problema ainda mais específico. O ponto de partida já é sofisticado.

Você pode instalar o PostgreSQL, começar a construir uma aplicação e passar anos explorando suas capacidades sem jamais precisar procurar um “mod” para torná-lo interessante. É possível construir sistemas transacionais, aplicações que trabalham com documentos, workloads analíticos, mecanismos de busca textual, sistemas com estruturas hierárquicas e aplicações que exigem modelos de dados bastante específicos utilizando apenas aquilo que já faz parte do produto.

E é justamente isso que torna a analogia com Skyrim interessante. Os mods não são necessários para transformar o jogo original em algo completo. Eles existem porque, depois que existe um jogo suficientemente grande e flexível, surge espaço para que outras pessoas adicionem sistemas que não precisavam fazer parte da experiência original. No PostgreSQL, a lógica é semelhante.

A diferença é que, no caso do banco, esse espaço não surgiu apenas porque havia muitas funcionalidades. Ele foi criado por uma arquitetura que permite que terceiros participem de partes importantes do próprio sistema. E é isso que nos leva à próxima pergunta: PostgreSQL é apenas um produto extremamente completo ou, na prática, também funciona como uma plataforma?

## Quando um produto se torna uma plataforma

Essa pergunta parece simples até olharmos para tudo o que existe ao redor do PostgreSQL. PostGIS, TimescaleDB, pgvector e Citus são projetos diferentes, com comunidades, objetivos e modelos de desenvolvimento próprios, mas todos encontram no PostgreSQL uma fundação sobre a qual podem construir capacidades que não fazem parte do produto oficial. É aqui que a palavra plataforma começa a fazer sentido.

Um produto pode ser avaliado principalmente pelo que seus criadores entregam e mantêm como parte de sua experiência oficial. Uma plataforma também precisa ser avaliada pelo que outras pessoas conseguem construir sobre ela. O produto continua sendo o ponto de partida, mas a arquitetura que ele oferece passa a ter valor próprio porque cria um espaço de possibilidades para terceiros.

Isso é diferente de simplesmente possuir um ecossistema grande de plugins. Um software pode ter milhares de extensões que adicionam pequenas funcionalidades sem que isso altere significativamente aquilo que pode ser construído sobre ele. No caso do PostgreSQL, a extensibilidade alcança partes importantes do próprio sistema: novos tipos podem participar de consultas, operadores podem ser integrados à expressão SQL, métodos de indexação podem ser adicionados, fontes externas podem aparecer como foreign tables e extensões podem combinar diferentes mecanismos para criar abstrações que se comportam como partes naturais do banco.

O que torna PostgreSQL uma plataforma não é a quantidade de extensões disponíveis, mas a profundidade com que terceiros conseguem participar do modelo do sistema. Uma extensão pode introduzir novos tipos de dados, novas operações, novos mecanismos de acesso ou novas formas de integrar o PostgreSQL com sistemas externos. Em vez de simplesmente adicionar uma funcionalidade ao lado do banco, ela pode participar de mecanismos que fazem parte da própria forma como o PostgreSQL representa, consulta e manipula dados.

Isso também resolve um problema de escopo. Não faria sentido esperar que o projeto oficial desenvolvesse e mantivesse, dentro do próprio core, uma solução geoespacial de primeira linha, uma plataforma especializada em séries temporais, mecanismos de busca vetorial, uma arquitetura distribuída, suporte a grafos e dezenas de outras especializações. Cada domínio possui requisitos, trade offs, workloads e comunidades próprias. Incorporar todos eles ao mesmo produto significaria fazer com que o core carregasse decisões e complexidades que apenas uma parte dos usuários precisa, além de obrigar o projeto principal a assumir a manutenção de tecnologias que poderiam evoluir de maneira independente.

A plataforma permite uma divisão de responsabilidades diferente: o PostgreSQL fornece a fundação, enquanto projetos independentes assumem a especialização de seus respectivos domínios. O projeto principal não precisa prever todas as formas possíveis de utilizar o banco. Precisa fornecer mecanismos suficientemente gerais para que outras pessoas possam explorar possibilidades que não estavam no escopo original.

É justamente nesse ponto que a comparação com Skyrim deixa de ser apenas uma brincadeira sobre mods. O jogo não se tornou uma plataforma de modding apenas porque havia muito conteúdo para modificar. Ele oferecia uma base sobre a qual outras pessoas conseguiam construir experiências que nenhum estúdio, por maior que fosse, teria condições de produzir sozinho na mesma escala e diversidade. Os desenvolvedores criaram o jogo, mas não precisaram antecipar todas as maneiras pelas quais a comunidade poderia querer expandi-lo.

No PostgreSQL, a relação é semelhante. O projeto oficial não precisa prever todas as categorias de problemas que surgirão no futuro para que o ecossistema consiga explorá-las quando aparecerem. O valor da plataforma está justamente em permitir que a comunidade encontre usos que não precisavam fazer parte do plano original.

E agora a comparação deixa de ser apenas uma ideia abstrata. Se PostgreSQL realmente funciona como uma plataforma, precisamos olhar para o que foi construído sobre ela. E talvez não exista maneira melhor de começar do que ensinando PostgreSQL a entender o mundo físico.

## PostgreSQL ganha um modelo espacial

Talvez não exista exemplo melhor para começar a falar dos mods do PostgreSQL do que PostGIS. Se o PostgreSQL vanilla já é um banco relacional completo, PostGIS mostra o que acontece quando alguém decide que ele também deveria entender o mundo físico. A extensão adiciona ao banco tipos de dados como geometry e geography, suporte a diferentes sistemas de referência espacial, operadores e funções para trabalhar com geometria, relações topológicas e índices especializados para consultas espaciais. O resultado não é simplesmente uma função que calcula a distância entre dois pontos. O banco passa a compreender uma nova categoria de dados e a executar operações sobre ela como parte de seu próprio modelo de consulta.

A diferença fica mais clara quando pensamos em exemplos concretos. Uma coluna pode representar um ponto, uma linha ou um polígono. Podemos armazenar a localização de clientes, representar ruas, desenhar áreas de cobertura, calcular distâncias, descobrir quais estabelecimentos estão dentro de determinado raio, verificar se duas regiões se sobrepõem ou determinar quais objetos geográficos estão mais próximos uns dos outros. Tudo isso pode ser combinado com as capacidades relacionais que já existiam no PostgreSQL. Uma consulta pode cruzar dados cadastrais, financeiros ou transacionais com informações espaciais e utilizar índices apropriados para tornar essas operações viáveis em grandes volumes.

O ponto mais interessante é que PostGIS não precisou transformar PostgreSQL em outro banco para fazer isso. Ele conseguiu adicionar um domínio inteiro ao sistema utilizando justamente os mecanismos de extensibilidade que o PostgreSQL oferece. Novos tipos de dados passam a representar conceitos que não existiam no modelo original, operadores permitem expressar relações entre esses objetos, funções implementam operações geométricas e índices especializados tornam possível consultar esses dados de maneira eficiente. O resultado se integra ao SQL e ao restante do banco em vez de existir como um sistema completamente separado.

Isso muda a forma de enxergar o que significa uma extensão. Se alguém dissesse que PostgreSQL possui suporte a geolocalização, poderíamos imaginar algumas funções para calcular latitude e longitude. PostGIS está em outra categoria. Ele permite construir aplicações baseadas em um modelo espacial completo sem abandonar o PostgreSQL como camada de dados. Sistemas de mapas, logística, mobilidade, planejamento urbano e análise territorial podem combinar dados espaciais com dados relacionais, transações, permissões e todo o restante do ecossistema no mesmo sistema.

E esse é um excelente primeiro exemplo porque PostGIS não é uma curiosidade criada apenas para demonstrar que PostgreSQL é extensível. É um projeto maduro, com uma comunidade própria e um domínio de aplicação extremamente amplo. A comunidade não apenas adicionou uma funcionalidade ao PostgreSQL. Ela encontrou uma nova dimensão na qual o banco poderia operar e construiu uma infraestrutura inteira para explorá-la.

É exatamente o tipo de transformação que torna a analogia com Skyrim interessante. Você começa com o jogo original e instala um mod que adiciona um novo sistema de gameplay. A fundação continua reconhecível, mas as possibilidades disponíveis ao jogador mudam de maneira significativa. No PostgreSQL, você começa com um banco relacional e instala PostGIS. De repente, aquele banco sabe trabalhar com pontos, linhas, polígonos, distâncias, interseções, coordenadas e relações espaciais. Não é apenas mais uma função no inventário. É um novo domínio inteiro dentro do mesmo universo.

E PostGIS é apenas o primeiro exemplo. Se uma extensão consegue levar um banco relacional para o domínio geoespacial, podemos começar a fazer uma pergunta mais interessante: o que mais é possível construir sobre a mesma fundação?

## Um banco de séries temporais dentro do banco

Se PostGIS mostra que PostgreSQL pode aprender a entender o espaço, TimescaleDB mostra que ele também pode ser especializado para entender o tempo. Séries temporais têm características bastante particulares: os dados normalmente chegam continuamente, são organizados cronologicamente, crescem de maneira quase incessante e são consultados com frequência por intervalos de tempo, agregações, janelas e diferentes níveis de granularidade. Métricas de infraestrutura, telemetria de aplicações, sensores, mercados financeiros e dados de observabilidade são exemplos de workloads em que essas propriedades fazem diferença. Armazenar timestamps em uma tabela resolve apenas a representação básica dos dados. Não significa que o banco esteja necessariamente organizado para explorar as características desse tipo de workload.

É nesse contexto que TimescaleDB se torna um exemplo particularmente interessante do ecossistema PostgreSQL. A tecnologia adiciona uma camada especializada para trabalhar com séries temporais, introduzindo abstrações e mecanismos próprios para organizar, particionar e consultar grandes volumes de dados temporais. O conceito de hypertable é um bom exemplo dessa abordagem: para a aplicação, continuamos trabalhando com uma tabela e com SQL, mas, por baixo dessa abstração, o sistema consegue organizar os dados em uma estrutura mais adequada ao padrão de crescimento e acesso típico de séries temporais. Recursos como continuous aggregates e políticas de retenção também permitem tratar operações recorrentes desse tipo de workload como parte da própria plataforma.

O mais interessante, porém, é aquilo que não precisou ser abandonado. PostgreSQL continua sendo a fundação. SQL continua sendo a linguagem central. As transações, os tipos de dados, as funções, os índices e todo o ecossistema construído ao redor do PostgreSQL continuam fazendo parte da história. Uma aplicação não precisa necessariamente adotar um modelo de programação completamente diferente apenas porque seu principal workload passou a ser temporal. A especialização acontece dentro de uma plataforma que o desenvolvedor já conhece.

Isso é diferente de simplesmente adicionar uma feature. TimescaleDB pega uma classe específica de problema e leva o PostgreSQL para um território no qual existem bancos especializados. O ponto não é que PostgreSQL tenha deixado de ser relacional para se tornar um banco de séries temporais. É justamente o contrário: uma comunidade encontrou uma maneira de especializá-lo para esse domínio sem abandonar as características que já tornavam o produto atraente.

E é aqui que a analogia com Skyrim ganha uma nova dimensão. O jogo original não precisava ser transformado em outra coisa para ser completo, mas isso não impedia alguém de criar uma experiência especializada em cima dele. TimescaleDB segue a mesma lógica: PostgreSQL já funciona perfeitamente como banco relacional, mas pode receber uma camada especializada quando o problema exige outra forma de organizar e explorar os dados.

O padrão começa a aparecer. Primeiro alguém adiciona geoespacial. Depois alguém especializa para séries temporais. E, quando você percebe, o PostgreSQL já não está apenas armazenando os dados da aplicação. Ele começa a ocupar territórios que normalmente associaríamos a categorias inteiras de bancos especializados.

## E então PostgreSQL ganha vetores

Se, há alguns anos, alguém dissesse que PostgreSQL seria uma peça importante na infraestrutura de aplicações modernas de inteligência artificial, a afirmação provavelmente pareceria estranha. PostgreSQL nasceu em outra época, para uma categoria de problemas bastante diferente. Seu modelo fundamental é relacional, baseado em tabelas, linhas, colunas, chaves e consultas SQL. Nada disso parece particularmente relacionado a embeddings, modelos de linguagem ou busca semântica. E, no entanto, a popularização das aplicações de IA encontrou no ecossistema PostgreSQL uma extensão particularmente importante: pgvector.

A ideia fundamental é simples, mas suas consequências são grandes. pgvector adiciona ao PostgreSQL tipos de dados para representar vetores e mecanismos para realizar buscas por similaridade. Embeddings produzidos por modelos de machine learning podem ser armazenados diretamente no banco e consultados usando diferentes métricas de distância. Para workloads maiores, a extensão também oferece métodos de indexação como HNSW e IVFFlat, permitindo construir mecanismos de busca vetorial sem necessariamente introduzir um banco especializado exclusivamente nessa função.

Isso muda o papel que PostgreSQL pode desempenhar dentro de uma aplicação. Uma arquitetura que possui usuários, documentos, permissões, pedidos ou outros dados estruturados no banco relacional e embeddings em uma infraestrutura separada pode, em determinados cenários, manter essas informações no mesmo sistema. O documento continua sendo um registro relacional. Seus metadados continuam no PostgreSQL. Suas permissões continuam no PostgreSQL. O embedding também pode estar no PostgreSQL. E uma consulta pode combinar filtros relacionais com busca por similaridade, em vez de obrigar a aplicação a coordenar necessariamente dois sistemas diferentes.

Não significa que PostgreSQL tenha se transformado no melhor banco vetorial para qualquer workload, nem que bancos especializados tenham deixado de fazer sentido. Esse não é o ponto. O que importa é que uma tecnologia criada décadas antes da atual onda de IA conseguiu incorporar um novo modelo de dados e um novo padrão de consulta sem precisar abandonar sua identidade ou transformar o core em outra coisa.

Esse talvez seja um dos exemplos mais fortes da tese porque o domínio não existia da maneira como o conhecemos hoje quando PostgreSQL foi concebido. A comunidade não estava simplesmente adicionando uma funcionalidade que faltava em uma lista de requisitos antiga. Estava respondendo a uma necessidade que surgiu muito depois, utilizando uma plataforma que já existia. O produto não precisou prever o futuro para continuar sendo relevante no futuro.

E isso é exatamente o que torna plataformas extensíveis tão interessantes. Ninguém precisou prever que embeddings se tornariam uma peça central de determinadas arquiteturas de software. Quando essa necessidade apareceu, havia espaço suficiente no PostgreSQL para que alguém construísse uma solução sobre ele.

No Skyrim, um mod pode surgir anos depois do lançamento para adicionar uma mecânica que ninguém tinha imaginado quando o jogo foi criado. No PostgreSQL, alguém pode fazer algo parecido décadas depois e ensinar o banco a trabalhar com vetores.

Depois de geoespacial, séries temporais e vetores, a pergunta começa a ficar cada vez mais complexa: e se PostgreSQL também pudesse ser um banco de grafos?

## Quando PostgreSQL aprende a trabalhar com grafos

Depois de geoespacial, séries temporais e vetores, a pergunta começa a ficar cada vez mais estranha: e se PostgreSQL também pudesse trabalhar com grafos? À primeira vista, parece uma contradição. PostgreSQL é um banco relacional, enquanto bancos de grafos partem de um modelo diferente, no qual os relacionamentos entre entidades são elementos centrais da representação dos dados. Em vez de pensar apenas em tabelas relacionadas por chaves, o modelo de grafos trabalha diretamente com vértices, arestas e propriedades, permitindo representar e percorrer redes de relacionamentos de maneira natural.

Ainda assim, projetos como Apache AGE adicionam capacidades de graph database ao PostgreSQL. A extensão permite trabalhar com grafos utilizando conceitos como vértices e arestas e introduz suporte à linguagem Cypher para consultas sobre essas estruturas. O resultado é uma camada que permite ao PostgreSQL representar e consultar grafos sem abandonar a infraestrutura relacional que continua existindo por baixo dela.

Isso não significa que PostgreSQL tenha se transformado em um substituto universal para bancos de grafos especializados. Workloads de grafos possuem requisitos próprios, e existem sistemas dedicados justamente porque determinadas aplicações se beneficiam de arquiteturas construídas especificamente para esse modelo. O ponto aqui é outro: a mesma fundação que já suporta relações, documentos, dados espaciais, séries temporais e vetores também pode servir de base para uma abstração de grafos.

Isso começa a revelar um padrão. PostGIS adiciona um modelo espacial. TimescaleDB especializa o banco para séries temporais. pgvector adiciona vetores e busca por similaridade. Apache AGE adiciona conceitos de grafos e uma linguagem de consulta específica para eles. São problemas que pertencem a categorias diferentes, com modelos de dados e padrões de acesso diferentes, mas todos podem encontrar espaço dentro do mesmo ecossistema.

E, a cada novo exemplo, a pergunta muda. Deixamos de perguntar “o que PostgreSQL consegue fazer?” e começamos a perguntar “o que alguém ainda não tentou fazer com PostgreSQL?”. Essa é a mentalidade de modding: olhar para uma plataforma existente, encontrar uma necessidade que não estava necessariamente no escopo original e perguntar simplesmente: “E se fizéssemos isso aqui também?”.

## 

## Quando PostgreSQL vira distribuído

Citus leva a extensibilidade do PostgreSQL para uma direção diferente. PostGIS adiciona um domínio de dados. TimescaleDB especializa um workload. pgvector introduz vetores e busca por similaridade. Citus mexe na própria arquitetura de execução: permite distribuir dados e processamento entre múltiplos nós, mantendo PostgreSQL e SQL como parte central da experiência da aplicação. Isso é uma mudança de categoria. O problema deixa de ser apenas “o que o banco consegue representar ou consultar?” e passa a ser “onde os dados estão e onde a consulta é executada?”.

Em uma arquitetura distribuída, é preciso decidir como particionar os dados, direcionar consultas, executar operações que envolvem múltiplos nós e coordenar esse processamento. Citus utiliza PostgreSQL como fundação para lidar com esses problemas, permitindo que uma aplicação trabalhe com uma arquitetura distribuída sem abandonar completamente o modelo e as ferramentas que já utiliza com PostgreSQL.

É talvez o exemplo mais forte, até aqui, de que extensibilidade não significa apenas adicionar funcionalidades ao banco. A mesma fundação pode ser levada para uma arquitetura de execução completamente diferente.

E isso aproxima a analogia de Skyrim de um conceito conhecido no modding: a total conversion. Em vez de adicionar apenas conteúdo ao jogo original, ela utiliza sua fundação para criar uma experiência que pode ter regras, sistemas e identidade próprios. No ecossistema PostgreSQL, alguns projetos chegam perto desse ponto. Continuam construídos sobre PostgreSQL, mas já não são facilmente descritos como “PostgreSQL com uma extensão”. São tecnologias que utilizam o banco como fundação para resolver um problema maior.

Mas os grandes projetos são apenas uma parte do ecossistema. Existem extensões que resolvem problemas muito mais específicos. pg_stat_statements adiciona estatísticas detalhadas sobre a execução de consultas e é amplamente utilizado em observabilidade e tuning. pg_cron permite executar tarefas agendadas diretamente no PostgreSQL. HypoPG permite testar índices hipotéticos e avaliar seu possível impacto no planejamento de consultas sem criá-los fisicamente. pg_repack auxilia na reorganização de tabelas e índices com menor impacto operacional em determinados cenários. pg_partman automatiza o gerenciamento de tabelas particionadas, especialmente em workloads com criação contínua de partições. postgres_fdw permite consultar dados armazenados em outros servidores PostgreSQL.

E a lista continua em direções bastante diferentes: há extensões para auditoria, autenticação, filas, criptografia, geração de identificadores, manipulação de strings, integração com sistemas externos e uma série de necessidades muito específicas.

Nem todas essas extensões transformam PostgreSQL em uma nova categoria de banco. Algumas resolvem um problema operacional. Outras automatizam uma tarefa. Outras adicionam uma função ou abstração que alguém precisava. Algumas são tão específicas que praticamente desaparecem na infraestrutura depois de instaladas.

Isso também faz parte da analogia com Skyrim. Nem todo mod precisa adicionar uma região inteira ou transformar o sistema de combate. Alguns adicionam uma arma, corrigem uma interface, automatizam uma tarefa ou permitem que dois outros mods funcionem juntos. O tamanho e a importância podem variar enormemente, mas todos ocupam o mesmo espaço fundamental: aquilo que a comunidade decidiu construir sobre o produto original.

E talvez seja justamente essa variedade que torne o ecossistema PostgreSQL tão difícil de resumir. Os grandes projetos são os mais fáceis de enxergar, mas existe uma camada enorme de extensões menores resolvendo problemas que talvez nunca justificassem uma alteração no core.

## Quando Skyrim deixa de parecer Skyrim

A analogia também tem um lado menos conveniente. Skyrim permite instalar mods quase indefinidamente, mas isso não significa que instalar mais mods torne necessariamente a experiência melhor. A partir de determinado ponto, o problema deixa de ser encontrar novos mods e passa a ser fazer todos eles funcionarem juntos.

O mesmo acontece com extensões PostgreSQL. Uma extensão pode ser excelente isoladamente e ainda assim aumentar a complexidade operacional do sistema. É preciso considerar compatibilidade com a versão do PostgreSQL, dependências, estratégia de atualização, backup e restore, observabilidade, suporte e documentação. Mais importante: alguém precisa conhecer aquela extensão o suficiente para diagnosticar um problema quando ela estiver envolvida.

Isso significa que a extensão tem um custo que não aparece no comando de instalação. Ela adiciona uma nova superfície de operação ao sistema. O problema se torna mais evidente quando várias extensões são combinadas. Uma aplicação pode depender de PostGIS, pgvector, uma extensão de particionamento, ferramentas de observabilidade e outras integrações. Cada componente pode funcionar perfeitamente sozinho, mas a arquitetura agora possui mais versões para controlar, mais dependências para acompanhar e mais possibilidades de interação entre seus componentes.

É o equivalente ao modpack de Skyrim. Um mod isolado pode ser simples de instalar. Centenas deles transformam a instalação em um sistema que precisa ser administrado. Isso não é um argumento contra extensões. É justamente o outro lado da mesma característica que torna o ecossistema PostgreSQL tão poderoso. A extensibilidade permite construir soluções que o core não precisaria implementar, mas cada nova camada também precisa ser operada, atualizada e compreendida.

Por isso, a existência de milhares de extensões não significa que uma arquitetura deva usar milhares delas. O valor está na possibilidade de escolher as que resolvem um problema real. Um PostgreSQL com algumas extensões bem selecionadas pode ser uma arquitetura extremamente elegante. Um PostgreSQL que acumulou componentes ao longo dos anos sem que ninguém saiba exatamente por que eles estão ali pode se tornar um modpack corporativo.

## Então PostgreSQL realmente é o Skyrim dos bancos de dados?

Depois de levar a piada a sério, a comparação parece menos absurda do que parecia no começo. PostgreSQL vanilla é completo. Você pode utilizá-lo durante anos sem instalar uma extensão sequer e ainda assim explorar apenas uma parte de suas capacidades. Não existe uma dependência estrutural de uma comunidade de extensões para que o produto seja útil, sofisticado ou adequado a sistemas de produção.

Mas existe uma segunda camada. Ao longo deste artigo, vimos PostgreSQL assumir papéis que vão muito além do banco relacional tradicional: geoespacial, séries temporais, busca vetorial, grafos, integração com fontes externas e arquiteturas distribuídas. E esses exemplos estão longe de representar tudo o que existe no ecossistema.

Também existe o lado menos conveniente da analogia. Você pode instalar extensões demais, acumular dependências, aumentar a complexidade operacional e acabar administrando um modpack que poucas pessoas da equipe realmente entendem. A existência de mil mods não significa que Skyrim ficou melhor. Significa que Skyrim permitiu que alguém chegasse a mil mods.

Essa é, no fim, a razão pela qual a comparação funciona. Não porque PostgreSQL tenha muitas extensões. Não porque Skyrim tenha muitos mods. E certamente não porque extensões sejam simplesmente “mods para bancos de dados”.

A semelhança está em algo mais específico: ambos são produtos completos que também se tornaram plataformas para uma comunidade construir coisas que seus criadores originais jamais conseguiriam construir sozinhos na mesma escala e diversidade.

Skyrim não precisa de mods para ser um grande jogo. PostgreSQL não precisa de extensões para ser um grande banco de dados. Os mods são interessantes justamente porque não estão necessariamente consertando um produto quebrado. Eles exploram o espaço que um produto completo deixou aberto para que outras pessoas façam aquilo que seus criadores não fizeram.

PostgreSQL realmente é o Skyrim dos bancos de dados. Não porque tenha sido construído para fazer tudo, mas porque foi construído de uma maneira que permite que outras pessoas descubram até onde ele pode chegar.

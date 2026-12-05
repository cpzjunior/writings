| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# A Engenharia da Comunicação Organizacional

_Como controlar o fluxo de informação, reduzir assimetrias de conhecimento e aproximar decisões da realidade operacional_

**Resumo:** Eu defendo que comunicação organizacional não é transmitir mais informação, mas projetar melhores caminhos entre realidade, conhecimento e decisão. À medida que a organização cresce, hierarquia, excesso de informação e concentração de conhecimento criam latência, ruído e dependências que afastam decisões da operação. Por isso, é preciso tratar a comunicação como uma arquitetura: definir fluxos, filtros, níveis de abstração, memória e feedback que aproximem decisões do contexto necessário sem perder governança. A tecnologia e a IA podem ampliar essa arquitetura ao preservar, contextualizar e distribuir conhecimento, fazendo da comunicação uma infraestrutura de aprendizado organizacional.

------------------------------------------------------------------------

Há algum tempo comecei a pensar em como a distância muda a nossa percepção do ambiente em que estamos. Quando morava em um andar mais baixo, qualquer barulho da rua parecia chegar até mim. Carros passando, pessoas conversando, portas abrindo e fechando, movimentação na calçada. O som estava constantemente presente e, em alguns momentos, era difícil simplesmente ignorá-lo. Havia informação demais chegando, boa parte dela completamente irrelevante para mim.

Hoje, morando no último andar, a experiência é bastante diferente. O silêncio é muito maior. A distância da rua funciona quase como um filtro natural. Quase tudo aquilo que antes chamava minha atenção desapareceu. É mais confortável, mas também existe um efeito colateral interessante: perdi parte da percepção sobre o que acontece ao meu redor. Se uma loja fechou, uma obra começou, houve alguma movimentação diferente na rua ou alguma mudança na rotina do bairro, provavelmente só vou perceber quando descer do prédio e sair para caminhar.

Essa diferença me fez pensar na comunicação dentro das organizações. Quanto mais alto subimos na hierarquia, maior tende a ser a distância em relação à operação. Essa distância é necessária. Um diretor não pode acompanhar cada chamado de suporte, cada deploy, cada negociação com fornecedor ou cada incidente operacional. Seu papel exige abstração, síntese e capacidade de observar a organização em uma escala diferente.

Mas existe um efeito colateral semelhante ao de morar no último andar. A distância reduz o ruído, mas também pode reduzir o sinal. Quanto mais informação é filtrada antes de chegar à liderança, maior a possibilidade de que aspectos importantes da realidade operacional deixem de aparecer. O problema não é necessariamente que alguém esteja escondendo informações. Cada camada da organização naturalmente resume, seleciona e interpreta aquilo que recebe. Quando a informação atravessa sucessivas camadas, ela pode chegar muito mais limpa do que a realidade que a originou.

Por outro lado, simplesmente aproximar a liderança da operação também não resolve o problema. Se o diretor passar a receber todas as informações diretamente, o resultado será apenas uma outra forma de excesso de comunicação. O objetivo não deveria ser eliminar o filtro, mas construir filtros melhores.

A comunicação organizacional, portanto, não é simplesmente uma questão de transmitir informação. É um problema de engenharia. É preciso determinar quais informações devem circular, por quais caminhos, com que nível de detalhe, em que momento e para quem. É preciso reduzir tanto o silêncio quanto o ruído, preservando a capacidade de perceber aquilo que realmente importa. O problema, no fundo, é encontrar a distância adequada entre quem toma decisões e aquilo sobre o que essas decisões são tomadas.

## Quando o excesso de comunicação é pior do que o silêncio

Comunicação costuma ser tratada como uma variável monotônica. Se existe pouca comunicação, devemos aumentar a comunicação. Se as pessoas não estão informadas, criamos novos canais, enviamos mais mensagens, marcamos reuniões, produzimos relatórios e adicionamos dashboards. O pressuposto implícito é que mais informação necessariamente produz melhores decisões.

Não produz. O ser humano possui uma capacidade extraordinária de filtrar estímulos. Isso é necessário para que possamos funcionar. Em uma cidade, não prestamos atenção conscientemente a cada carro que passa, a cada conversa na calçada, a cada porta que se fecha ou a cada ruído produzido ao nosso redor. Nosso cérebro aprende rapidamente a classificar boa parte desses estímulos como irrelevantes e os transforma em uma espécie de ruído de fundo. Podemos pensar nisso como um ruído cinza: informação que existe, que chega até nós, mas que progressivamente deixa de receber nossa atenção.

O mesmo mecanismo aparece nas organizações. Um profissional que recebe dezenas de mensagens todos os dias começa a desenvolver heurísticas para decidir o que merece atenção. Determinados remetentes passam a ter prioridade. Certos assuntos são automaticamente associados a baixa relevância. Reuniões recorrentes deixam de ser analisadas individualmente. Dashboards passam a ser consultados apenas quando algum número parece excepcional. Documentações extensas são utilizadas somente quando existe um problema concreto.

Isso é uma adaptação racional a um ambiente de excesso. O problema é que o filtro não conhece necessariamente a importância real da informação. Ele aprende padrões.

Quando tudo parece urgente, nada é urgente. Quando todos os canais são importantes, nenhum canal é realmente importante. Quando todas as mensagens precisam ser lidas, a solução humana tende a ser não ler algumas delas.

É nesse ponto que o excesso de comunicação pode se tornar pior do que o silêncio. O silêncio é perceptível. Quando não recebemos informação, sabemos que existe uma lacuna e podemos procurar deliberadamente aquilo que está faltando. O excesso é mais perigoso porque cria a sensação de que estamos informados. Existe uma enorme quantidade de informação disponível, mas a capacidade de distinguir sinal de ruído foi degradada. Uma organização pode, portanto, estar extremamente bem comunicada do ponto de vista quantitativo e extremamente mal comunicada do ponto de vista operacional.

Existe um ponto em que o aumento do volume de informação começa a reduzir a capacidade de absorção da própria informação. O indivíduo passa a receber mais estímulos do que consegue processar e precisa estabelecer mecanismos de simplificação. Mensagens são ignoradas, reuniões deixam de receber atenção, documentos deixam de ser lidos e indicadores passam a ser observados apenas superficialmente. A organização continua produzindo informação, mas a capacidade humana de transformá-la em conhecimento não cresce na mesma proporção.

Esse é um dos paradoxos mais importantes da comunicação organizacional. Comunicação insuficiente produz assimetria de informação. Comunicação excessiva produz ruído. Nos dois casos, a consequência pode ser a mesma: decisões tomadas com uma representação incompleta da realidade.

Por isso, talvez o problema da comunicação organizacional seja melhor descrito como um problema de otimização. Não queremos maximizar a quantidade de informação transmitida. Queremos maximizar a quantidade de informação relevante que chega à pessoa certa, no momento adequado, em uma forma que possa ser compreendida e utilizada. A questão não é quanto a organização comunica. É quanto daquilo que ela comunica continua sendo percebido quando realmente importa.

## Informação não é conhecimento

Uma organização pode possuir uma quantidade enorme de informação e, ainda assim, ter pouca capacidade de compreender o que realmente está acontecendo. Ter registros não significa ter conhecimento. Ter conhecimento, por sua vez, não significa necessariamente ter uma visão compartilhada da realidade.

Essa distinção é importante porque organizações não precisam apenas armazenar informações. Elas precisam estabelecer uma base comum sobre os fatos. Antes de discutir interpretações, responsabilidades ou decisões, é necessário saber o que efetivamente aconteceu, quais evidências existem e quais conclusões ainda são apenas hipóteses.

Uma documentação pode existir sem ser utilizada. Um dashboard pode conter todos os indicadores necessários sem que ninguém saiba quais realmente importam. Um canal pode registrar milhares de mensagens e, ainda assim, não permitir que alguém que acabou de entrar na equipe compreenda como determinado sistema funciona. Da mesma forma, diferentes áreas podem possuir informações corretas sobre o mesmo evento e chegar a interpretações completamente diferentes porque cada uma enxerga apenas uma parte do contexto.

Saber que determinado serviço apresentou uma indisponibilidade às 14h é informação. Saber que a indisponibilidade ocorreu por causa de uma determinada dependência, que existiam sinais anteriores que poderiam ter antecipado o problema e que existe um procedimento conhecido para tratar a situação é conhecimento. Saber, além disso, que o incidente realmente está relacionado àquela causa, e não apenas repetir a hipótese mais conveniente, é uma questão de evidência.

Essa última distinção é especialmente importante. Uma organização precisa ser capaz de separar fato, interpretação e hipótese. “O serviço ficou indisponível” é uma observação. “A indisponibilidade foi causada pelo componente X” é uma interpretação que precisa de evidências. “Se alterarmos X, o problema não voltará a ocorrer” já é uma hipótese sobre o futuro.

Quando esses níveis se misturam, a comunicação passa a propagar não apenas informação, mas também interpretações não verificadas. Com o tempo, essas interpretações podem adquirir aparência de verdade simplesmente porque foram repetidas muitas vezes. Uma hipótese registrada como hipótese pode ser investigada. Uma hipótese registrada como fato tende a ser reproduzida.

Por isso, uma organização madura precisa desenvolver algo próximo de uma ciência dos fatos. Não no sentido de transformar toda decisão em um processo acadêmico ou burocrático, mas de preservar a capacidade de distinguir aquilo que foi observado daquilo que foi inferido e aquilo que é conhecido daquilo que ainda precisa ser validado. Logs, métricas, evidências, registros de incidentes, documentação técnica e histórico de decisões são importantes justamente porque permitem reconstruir a realidade quando diferentes pessoas possuem percepções diferentes sobre ela. Conhecimento exige contexto, mas contexto também precisa estar ancorado em evidências.

É justamente esse conhecimento contextual que tende a se concentrar em indivíduos. O profissional que participou de uma decisão lembra por que determinada escolha foi feita. Quem acompanhou um incidente sabe quais hipóteses foram descartadas. Quem conversou com determinado cliente conhece nuances que não aparecem no sistema. Quem esteve presente durante a implantação de uma arquitetura sabe quais restrições existiam naquele momento. Esse conhecimento é valioso, mas quando permanece exclusivamente na memória de quem esteve presente, ele não pertence efetivamente à organização. Pertence ao indivíduo.

Uma organização começa a transformar experiência individual em capacidade organizacional quando consegue registrar não apenas o que foi decidido, mas também os fatos e evidências que levaram à decisão, o contexto em que ela ocorreu, as alternativas consideradas e aquilo que foi aprendido posteriormente.

A comunicação, nesse sentido, não deveria apenas transportar informação entre pessoas. Ela deveria permitir que a organização construa, questione e preserve uma representação compartilhada da realidade.

## A organização como uma rede de comunicação

Hierarquia e comunicação são coisas diferentes. A hierarquia determina autoridade, responsabilidade e accountability. Ela não precisa determinar todos os caminhos pelos quais a informação pode circular. Uma organização pode manter uma estrutura hierárquica perfeitamente definida e, ao mesmo tempo, permitir que a informação atravesse suas fronteiras de maneira muito mais flexível.

Em uma organização saudável, a comunicação vertical é necessária para coordenação e governança, mas a comunicação horizontal é igualmente importante para a execução. Equipes precisam conversar entre si. Especialistas precisam acessar especialistas. Operações precisam conseguir transmitir problemas para desenvolvimento. Desenvolvimento precisa compreender as consequências operacionais de suas decisões. E a liderança precisa conseguir acessar a realidade operacional sem depender exclusivamente de uma cadeia de resumos.

Essa distinção é importante porque cada camada hierárquica funciona também como um mecanismo de compressão da informação. Uma liderança não precisa conhecer todos os detalhes de uma operação, mas precisa receber os detalhes certos para tomar suas decisões. Da mesma forma, uma equipe operacional não precisa conhecer todas as decisões estratégicas da organização, mas precisa compreender aquelas que alteram suas responsabilidades e seu contexto de execução.

Compressão, portanto, não é necessariamente um problema. Ela é uma condição para que uma organização consiga funcionar em escala. O problema surge quando a informação removida durante esse processo era justamente aquela necessária para compreender o contexto ou tomar uma decisão.

O problema surge também quando a hierarquia deixa de organizar autoridade e passa a controlar excessivamente o fluxo de informação. Nesse cenário, a informação precisa atravessar vários níveis antes de chegar a quem pode agir sobre ela. Cada passagem adiciona latência, interpretação e possibilidade de perda de contexto.

A estrutura hierárquica pode permanecer intacta enquanto a topologia da comunicação é muito mais flexível. Essa distinção se torna especialmente importante durante crises. Em uma situação normal, existem processos, responsabilidades e canais definidos. Em uma situação crítica, entretanto, a latência introduzida por uma cadeia de comunicação pode ser mais prejudicial do que a quebra temporária dessa cadeia.

Um diretor não precisa falar diretamente com todos os profissionais da organização todos os dias. Mas, diante de uma crise relevante, pode ser necessário conversar diretamente com as pessoas que estão trabalhando sobre o problema. Não para substituir quem gerencia a operação, mas para reduzir a distância entre a informação e a decisão.

A questão, portanto, não é eliminar a hierarquia nem transformar toda comunicação em comunicação direta. É permitir que a informação encontre o caminho adequado dentro da estrutura existente. A pergunta correta não deveria ser necessariamente “quem deveria falar com quem?”, mas “qual é o caminho mais curto entre a informação necessária e a pessoa capaz de tomar a decisão?”.

## O diretor não precisa ficar no último andar para sempre

A metáfora do apartamento volta aqui. O último andar é confortável. Ele permite silêncio, perspectiva e distância. Mas ninguém deveria confundir silêncio com ausência de problemas. A distância reduz o ruído, mas também reduz a percepção sobre aquilo que acontece no entorno.

Um diretor não precisa estar permanentemente imerso na operação. Isso seria microgerenciamento e impediria que ele exercesse adequadamente suas próprias responsabilidades. Mas também não deveria depender exclusivamente das informações filtradas pelas sucessivas camadas hierárquicas. Assim como morar no último andar não significa deixar de sair do prédio, ocupar uma posição executiva não deveria significar perder contato com a operação.

De tempos em tempos, é importante descer. Conversar com operações. Ouvir suporte. Identificar quais problemas estão se repetindo. Perguntar por que determinada atividade ainda é manual. Descobrir quais sistemas estão produzindo mais trabalho do que deveriam. Entender quais clientes estão escalando problemas repetidamente. Observar quais processos parecem funcionar apenas porque determinadas pessoas possuem conhecimento tácito que não está documentado.

Essas conversas podem revelar informações que dificilmente apareceriam em um relatório executivo. Um processo pode estar formalmente dentro dos indicadores esperados e, ainda assim, consumir uma quantidade desproporcional de esforço humano. Um sistema pode estar disponível e, ao mesmo tempo, ser extremamente difícil de operar. Uma reclamação pode parecer isolada em um dashboard e ser reconhecida imediatamente por quem trabalha diariamente com aquele cliente. Isso não significa fiscalizar pessoas. Significa observar o sistema.

Operações e suporte são, nesse sentido, sensores da organização. São frequentemente os primeiros lugares onde aparecem sinais de que uma decisão arquitetural não produziu o resultado esperado, que um processo possui uma exceção não prevista, que determinada automação não está funcionando como deveria ou que um cliente está experimentando um problema que ainda não apareceu nos indicadores executivos.

Essa observação direta também ajuda a calibrar os próprios mecanismos de comunicação. O diretor pode descobrir que determinado relatório está trazendo informações que ninguém utiliza, enquanto uma informação importante está circulando informalmente entre poucas pessoas. Pode perceber que existem reuniões demais para resolver problemas que poderiam ser resolvidos com documentação adequada, ou que determinada decisão está demorando porque precisa atravessar uma cadeia hierárquica maior do que o necessário.

Um diretor deveria possuir a capacidade de fazer drill down. Pode começar com um indicador agregado, identificar uma anomalia, entrar em uma área, observar um processo, chegar a um incidente e, eventualmente, conversar com o profissional que possui o contexto necessário. Depois, deve ser capaz de voltar ao nível executivo e transformar aquela observação local em uma decisão ou mudança sistêmica.

Esse movimento é importante. A função da liderança não é permanecer na operação, mas alternar entre diferentes níveis de abstração sem perder a capacidade de transitar entre eles quando necessário. A perspectiva executiva permite enxergar padrões que não são visíveis localmente. O contato com a operação permite verificar se esses padrões correspondem à realidade.

Em termos de arquitetura, é uma forma de observabilidade. O diretor não precisa conhecer o estado de cada componente da organização, assim como um sistema distribuído não precisa expor todos os seus estados internos para quem o opera. Mas precisa conseguir fazer drill down quando um sinal agregado indicar que algo merece investigação. A distância hierárquica não deveria significar distância informacional.

## O profissional indispensável como ponto único de falha

É comum encontrar organizações em que determinado profissional se tornou a pessoa que “sabe tudo” sobre um sistema, um processo ou uma integração. Em uma primeira análise, isso parece representar um profissional extremamente valioso. Em uma análise mais cuidadosa, pode representar uma falha de arquitetura organizacional.

Quando apenas uma pessoa sabe executar determinada atividade, interpretar determinado comportamento de um sistema ou resolver determinado incidente, essa pessoa se transforma em um single point of failure. A organização criou uma dependência cuja disponibilidade está vinculada à disponibilidade de um indivíduo.

Isso costuma acontecer de forma gradual. O profissional resolve um problema, depois outro. Torna-se referência em determinado sistema. Participa de decisões importantes. Acumula contexto. Como conhece o histórico, passa a ser consultado novamente. Com o tempo, aquilo que começou como especialização transforma-se em concentração de conhecimento.

Existe ainda um mecanismo de retroalimentação. Quanto mais uma pessoa é consultada, mais conhecimento ela acumula. Quanto mais conhecimento acumula, mais a organização depende dela. E quanto mais depende dela, mais oportunidades existem para que ela continue sendo consultada. O que começou como uma consequência natural da experiência pode acabar se tornando uma arquitetura de dependência.

O problema não é apenas organizacional. Ele também prejudica o próprio profissional. Quanto mais conhecimento fica concentrado nele, mais difícil se torna sua ausência. Férias passam a exigir planejamento especial. Afastamentos se transformam em risco. Incidentes continuam chegando até ele. Delegar responsabilidades torna-se difícil. E, paradoxalmente, o que inicialmente parecia uma demonstração de indispensabilidade pode limitar sua capacidade de assumir responsabilidades novas. A organização passa a depender da pessoa, e a pessoa passa a ficar presa à organização pela própria dependência que criou.

Uma organização madura deveria produzir o efeito contrário. Quanto mais uma pessoa domina um conhecimento crítico, maior deveria ser o incentivo para que esse conhecimento fosse compartilhado, documentado e transformado em conhecimento organizacional. Isso não significa eliminar a especialização. Organizações precisam de especialistas. O objetivo é evitar que especialização se transforme em monopólio de conhecimento.

O especialista deveria continuar sendo a principal referência, mas não deveria ser a única pessoa capaz de operar, explicar ou recuperar determinado componente da organização. Idealmente, sua experiência deveria aumentar a capacidade da equipe, e não apenas a dependência da equipe em relação a ele. O objetivo não é tornar o profissional menos importante. É fazer com que seu conhecimento produza valor além da sua presença física.

## Organizações também são sistemas distribuídos

Existe uma conexão particularmente interessante entre comunicação organizacional e arquitetura de sistemas distribuídos. Sistemas distribuídos precisam lidar com uma realidade em que nenhum componente possui necessariamente uma visão completa do estado do sistema. A informação está espalhada entre diferentes componentes, existe latência na comunicação, estados podem divergir e decisões precisam frequentemente ser tomadas localmente. Um componente precisa agir com base no conhecimento que possui, mesmo sabendo que existe informação relevante em outras partes do sistema.

Organizações apresentam propriedades semelhantes. Conforme uma empresa cresce, torna-se impossível para uma única pessoa possuir todo o contexto necessário para tomar todas as decisões. O conhecimento passa a estar distribuído entre áreas, equipes e indivíduos. Um profissional de operações conhece determinados aspectos do sistema que um diretor não conhece. Um desenvolvedor conhece determinadas limitações técnicas que não aparecem em um relatório executivo. Um profissional de suporte possui uma percepção de determinados clientes que dificilmente aparece em um indicador agregado. Um profissional que participou de uma decisão anos atrás pode conhecer uma restrição que desapareceu dos documentos, mas continua sendo relevante para compreender por que determinada arquitetura existe. Essa distribuição de conhecimento não é um problema que possa ser eliminado. Ela é uma consequência natural da escala e da especialização.

Nesse sentido, a descentralização de decisões pode ser entendida não apenas como uma escolha cultural, mas como uma resposta arquitetural ao problema da informação distribuída. Quando o conhecimento necessário para uma decisão está localizado em determinada parte da organização, faz sentido que parte da autoridade necessária para agir também esteja próxima daquele conhecimento.

Quanto maior a organização, maior tende a ser a quantidade de conhecimento localizado. Se toda decisão precisar retornar ao centro para ser tomada, a organização introduzirá latência justamente onde deveria possuir velocidade. Uma equipe que precisa esperar sucessivas aprovações para resolver um problema que possui conhecimento suficiente para solucionar localmente transforma uma assimetria de informação em uma fila de decisões.

A solução é aproximar determinadas decisões da fonte de conhecimento. Isso não significa que toda decisão deva ser descentralizada. Existem decisões que precisam permanecer centralizadas porque envolvem riscos sistêmicos, alocação de capital, estratégia, compliance ou consequências que ultrapassam a capacidade de uma unidade local. O ponto é reconhecer que centralização e descentralização não são propriedades binárias de uma organização. Diferentes decisões podem possuir diferentes níveis de autonomia.

O desafio passa a ser determinar quais decisões precisam de contexto global e quais precisam apenas de contexto local. Autoridade distribuída não deve significar autoridade arbitrária. A autonomia de cada unidade precisa ser proporcional ao contexto que ela possui, aos riscos que pode assumir e aos contratos que mantém com as demais partes da organização.

Essa é uma questão bastante semelhante à definição de fronteiras em sistemas distribuídos. Nem tudo precisa ser compartilhado globalmente. Compartilhar tudo pode ser caro e desnecessário. O que importa é estabelecer quais informações precisam atravessar as fronteiras entre componentes e quais podem permanecer locais. Cada unidade pode possuir seu próprio contexto operacional, desde que existam interfaces suficientemente claras para que as demais unidades saibam como interagir com ela.

Mas distribuição não significa ausência de governança. Sistemas distribuídos não funcionam simplesmente porque cada componente faz o que quiser. Eles dependem de protocolos, contratos, observabilidade, mecanismos de coordenação, tratamento de falhas e interfaces bem definidas. Organizações também precisam deles.

Políticas estabelecem limites. Padrões arquiteturais estabelecem convenções. Processos estabelecem formas de coordenação. Ownership define responsabilidades. Documentação preserva conhecimento. Métricas fornecem observabilidade. Mecanismos de escalonamento permitem que problemas ultrapassem as fronteiras locais quando necessário.

Esses mecanismos permitem que a organização tenha autonomia local sem perder coerência global. Uma organização distribuída sem mecanismos de comunicação e coordenação pode sofrer problemas semelhantes aos de um sistema distribuído mal projetado: estados divergentes, decisões inconsistentes, dependências ocultas, conhecimento fragmentado e dificuldade para diagnosticar falhas.

Da mesma forma, uma organização excessivamente centralizada pode enfrentar o problema oposto. Existe um componente central que teoricamente possui autoridade para decidir tudo, mas que não possui capacidade cognitiva ou informação suficiente para acompanhar todos os detalhes. O resultado é um gargalo arquitetural humano: decisões se acumulam em um ponto que possui autoridade, mas não necessariamente possui o contexto necessário para tomá-las com velocidade e qualidade.

A comunicação é o mecanismo que conecta essas duas realidades. Ela permite que a organização preserve autonomia local sem perder a capacidade de coordenar o sistema como um todo. Talvez essa seja uma das principais razões pelas quais comunicação deixa de ser apenas uma habilidade interpessoal à medida que uma organização cresce. Ela passa a ser parte da própria arquitetura do sistema.

## Quando a hierarquia vira latência

Um exemplo recente do Xbox ajuda a ilustrar como a estrutura organizacional pode se transformar em um problema de comunicação. Em julho de 2026, Asha Sharma, CEO do Xbox, anunciou uma grande reestruturação da divisão. Ao explicar as mudanças, afirmou que, em algumas partes da empresa, o trabalho passava por até 14 camadas de gestão. Segundo Sharma, essa complexidade estava tornando as decisões mais lentas, reduzindo a clareza sobre accountability e dificultando a entrega para os jogadores. A proposta anunciada foi reduzir as camadas de gestão para no máximo cinco e, quando possível, três.

O número 14 chama atenção, mas o aspecto mais importante não é o número em si. É o que acontece com a informação quando ela precisa atravessar tantas fronteiras organizacionais. Uma ideia que nasce próxima do produto, um problema identificado por uma equipe operacional ou uma decisão técnica tomada por quem conhece profundamente determinado sistema não deveria necessariamente precisar atravessar uma longa cadeia hierárquica para produzir algum efeito. Cada camada adicional pode exercer uma função legítima de coordenação, mas também introduz uma nova oportunidade para perda de contexto, interpretação, atraso e mudança de prioridade.

Imagine uma informação atravessando quatorze camadas. A primeira pessoa conhece o problema original. A segunda recebe uma explicação resumida. A terceira recebe a interpretação daquela explicação. A quarta recebe uma versão ainda mais condensada. Depois de sucessivas transformações, aquilo que chega ao topo pode continuar sendo formalmente correto, mas já não representar com precisão a situação que existia na origem.

O mesmo acontece no caminho inverso. Uma decisão tomada no topo precisa ser traduzida por diferentes níveis antes de chegar a quem efetivamente executará o trabalho. Cada tradução pode acrescentar contexto, mas também pode introduzir ambiguidades. O resultado é uma organização em que a informação percorre uma distância muito maior do que a decisão realmente exige.

É possível pensar nisso como latência organizacional. Em sistemas distribuídos, uma operação que depende de muitas chamadas entre componentes pode ficar limitada pelo tempo necessário para que a informação atravesse o sistema. Em uma organização, uma decisão que depende de muitos níveis hierárquicos pode sofrer uma limitação semelhante. O problema não é simplesmente que existem muitos gestores. O problema aparece quando a arquitetura de comunicação exige que muitos deles participem da transmissão, interpretação ou validação de uma informação que poderia chegar diretamente ao seu destino.

A própria solução proposta por Sharma segue essa lógica. O Xbox pretende adotar uma estrutura mais plana, baseada em makers, player-coaches e diretamente responsáveis por decisões e resultados. A intenção declarada é reduzir a complexidade, aproximar responsabilidade e decisão e simplificar a forma como o trabalho é realizado.

Isso não significa que uma organização deva eliminar a hierarquia. Significa que hierarquia não deveria ser confundida com uma cadeia obrigatória para cada decisão. Uma estrutura hierárquica pode continuar definindo quem responde por uma área, quem possui orçamento, quem assume determinado risco e quem responde pelo resultado. Mas isso não significa que todas as informações precisem passar por todos esses níveis, nem que toda decisão precise ser aprovada por cada camada existente.

Esse é um dos pontos em que a arquitetura organizacional se aproxima novamente da arquitetura de sistemas distribuídos. Um sistema não é mais robusto simplesmente porque possui mais componentes intermediários. Da mesma forma, uma organização não se torna necessariamente mais controlada porque possui mais níveis de gestão. Componentes intermediários existem para resolver problemas específicos. Quando passam a existir apenas porque a estrutura cresceu ao longo do tempo, podem se transformar em latência.

O caso do Xbox é interessante justamente porque a própria liderança identificou uma relação entre complexidade estrutural e velocidade de decisão. A questão deixa de ser “quantos níveis hierárquicos uma empresa deve ter?” e passa a ser “quantos níveis são realmente necessários para que a informação circule e as decisões sejam tomadas com qualidade?”. Essa é uma pergunta de arquitetura.

Uma organização eficiente não deveria obrigar uma informação a atravessar toda a hierarquia simplesmente porque a hierarquia existe. Ela deveria permitir que a informação percorra o caminho necessário para chegar a quem pode compreendê-la, validá-la ou agir sobre ela. Quando a hierarquia deixa de organizar responsabilidades e passa a funcionar como uma sequência obrigatória de filtros, ela deixa de ser apenas uma estrutura de governança e passa a ser parte do problema de comunicação.

## Comunicação como sistema de feedback

Comunicação organizacional não deveria ser entendida apenas como um fluxo de informação em uma direção. Ela também é um sistema de feedback. Uma decisão é tomada, produz um efeito, esse efeito é observado, a informação retorna para quem precisa avaliá-la e, a partir dela, uma nova decisão pode ser tomada. Esse ciclo permite que uma organização não apenas execute planos, mas aprenda com aquilo que acontece depois que os planos são executados.

Podemos representar esse ciclo de forma simples: realidade, observação, comunicação, decisão, execução, nova realidade e nova observação. O ciclo não termina quando uma decisão é executada. É justamente a partir dos seus efeitos que começa a próxima iteração.

O valor da comunicação está também na capacidade de fechar esse ciclo. Se uma decisão é tomada no topo da organização, mas seus efeitos não conseguem retornar de maneira confiável para quem tomou a decisão, a organização perde capacidade de aprendizado. Da mesma forma, se os sinais da operação chegam tarde demais, a organização pode continuar corrigindo sintomas quando a causa já mudou.

É por isso que a comunicação precisa ser projetada não apenas para transmitir decisões, mas também para trazer de volta os efeitos dessas decisões. Informação que circula, mas não consegue alterar decisões, é apenas tráfego. Feedback exige que exista um caminho entre a observação de um efeito e a capacidade de modificar o comportamento do sistema.

Esse mecanismo aparece continuamente na operação. Uma mudança arquitetural é implementada, os sistemas passam a se comportar de determinada maneira, operações identifica novos padrões, suporte percebe efeitos nos clientes e esses sinais precisam retornar para desenvolvimento e liderança. Se esse fluxo funciona, a organização consegue ajustar seus sistemas e processos. Se não funciona, cada área passa a operar com uma visão parcial da realidade.

A engenharia da comunicação, portanto, é também uma engenharia de feedback. Quanto menor a latência entre um evento e o retorno da informação sobre seus efeitos, mais rapidamente a organização consegue corrigir sua trajetória. Quanto maior a latência, maior a chance de decisões continuarem sendo tomadas com base em uma realidade que já não existe.

Isso também explica por que operações e suporte são tão importantes. Eles não são apenas executores de processos. São pontos de observação do sistema. Quando seus sinais são tratados como ruído ou ficam presos em determinadas camadas hierárquicas, a organização perde parte de sua capacidade de perceber o próprio funcionamento.

O feedback também retroalimenta a própria engenharia da comunicação. Se determinada informação nunca produz uma decisão, talvez não precise continuar sendo distribuída da mesma maneira. Se uma decisão frequentemente produz problemas que só aparecem meses depois, talvez exista uma deficiência no mecanismo de observação. Se determinados incidentes continuam ocorrendo porque o conhecimento não chega às equipes certas, talvez o problema esteja menos na execução e mais na arquitetura de comunicação.

Assim, a organização pode aprender não apenas sobre seus produtos, sistemas e clientes, mas também sobre a própria forma como se comunica. É nesse ponto que comunicação deixa de ser apenas um canal e passa a ser um sistema adaptativo. A organização observa os efeitos de suas decisões, identifica falhas nos próprios fluxos de informação e modifica esses fluxos para melhorar as decisões futuras.

Quando esse aprendizado é preservado, ele deixa de depender apenas da memória das pessoas e passa a fazer parte da memória da organização.

## Memória organizacional

Se conhecimento precisa ser distribuído, a organização precisa de algum lugar onde esse conhecimento possa existir independentemente das pessoas que o possuem. É necessário criar uma memória externa à mente dos indivíduos.

É aqui que documentação, wikis e bases de conhecimento deixam de ser ferramentas administrativas e passam a ser infraestrutura organizacional. Uma organização que depende exclusivamente da memória de seus profissionais está constantemente sujeita à perda de contexto. Pessoas mudam de equipe, entram em férias, deixam a empresa, esquecem detalhes ou simplesmente deixam de estar disponíveis quando aquele conhecimento é necessário. O problema do profissional indispensável começa justamente quando aquilo que deveria pertencer à organização passa a existir apenas na memória de uma pessoa.

Uma Wiki bem estruturada permite transformar conhecimento tácito em conhecimento acessível. Uma Wiki as Code acrescenta algo ainda mais importante: versionamento, revisão, automação e integração com o ciclo de desenvolvimento. A documentação deixa de ser um conjunto de páginas estáticas e passa a possuir propriedades semelhantes às do próprio software que descreve.

A documentação pode passar a ser tratada como software. Alterações podem gerar revisões. Mudanças em código podem sinalizar documentação potencialmente desatualizada. Incidentes podem produzir novos artigos. Mudanças arquiteturais podem gerar automaticamente tarefas para atualização da base de conhecimento. Decisões importantes podem preservar não apenas o resultado final, mas também o contexto, os fatos e as evidências que levaram àquela decisão.

Mas uma memória organizacional não precisa apenas armazenar conhecimento. Ela precisa preservar a capacidade de avaliar esse conhecimento. Uma informação armazenada sem proveniência perde parte de seu valor. É importante saber de onde ela veio, quando foi produzida, qual evidência a sustenta, quem a registrou e em que contexto ela era válida. Uma decisão arquitetural documentada há cinco anos pode continuar sendo relevante, mas também pode ter sido substituída por outra decisão. Um procedimento pode ter sido correto quando foi criado e estar completamente inadequado depois de uma mudança de arquitetura. Uma afirmação pode representar a observação de uma equipe, enquanto outra pode representar uma política formal da organização.

A memória organizacional deveria, portanto, preservar não apenas o conteúdo, mas também sua proveniência, validade e autoridade. Proveniência responde à pergunta “de onde veio essa informação?”. Validade responde “ela ainda é verdadeira ou aplicável?”. Autoridade responde “quem possui legitimidade para estabelecer ou alterar esse conhecimento?”. Essas propriedades são diferentes. Um log pode possuir alta autoridade como registro do que aconteceu em determinado sistema, mas nenhuma autoridade para definir como o sistema deveria funcionar. Uma documentação arquitetural pode possuir autoridade para estabelecer um padrão, mas não necessariamente para afirmar que determinado incidente foi causado por uma falha específica. Um relato de um profissional pode conter contexto extremamente valioso sem representar, por si só, uma conclusão validada pela organização.

Essa distinção é particularmente importante quando diferentes fontes apresentam informações conflitantes. A organização não deveria simplesmente escolher a informação mais recente, mais repetida ou mais bem escrita. Deveria ser capaz de identificar qual fonte possui autoridade sobre determinado assunto, qual evidência sustenta cada afirmação e se o conhecimento ainda é válido no contexto atual.

A inteligência artificial pode atuar como uma camada adicional nesse processo. Uma alteração em um repositório pode disparar um processo que identifica o que mudou, procura documentos relacionados, consolida informações e propõe atualizações. Essas informações podem então ser estruturadas em uma base de conhecimento preparada para ser consumida por ferramentas internas ou por agentes.

Nesse cenário, um MCP server pode funcionar como uma interface entre essa memória organizacional e sistemas capazes de utilizá-la. Um agente poderia, por exemplo, consultar padrões arquiteturais, procedimentos operacionais, decisões anteriores ou documentação de determinado serviço sem depender de alguém que conheça pessoalmente aquela informação. Mais importante, poderia receber junto com a informação seu contexto: a fonte, a data, o status de validade e, quando aplicável, a autoridade que estabeleceu aquele conhecimento.

Isso muda a natureza da consulta. Em vez de simplesmente perguntar “como funciona este sistema?”, um profissional ou agente poderia obter algo mais próximo de “como este sistema funciona atualmente, qual documento estabelece esse comportamento, quando ele foi atualizado e quais decisões anteriores explicam sua arquitetura?”. A memória deixa de ser apenas um depósito de respostas e passa a fornecer elementos para avaliar as próprias respostas.

Existe ainda uma aplicação particularmente interessante para a comunicação: a capacidade de contextualizar e traduzir conhecimento entre diferentes domínios da organização. A mesma informação pode precisar ser apresentada de maneiras completamente diferentes dependendo de quem a recebe. Uma alteração em um mecanismo de mensageria pode ser descrita para um arquiteto em termos de contratos, garantias de entrega e acoplamento. Para operações, pode ser mais relevante explicar seus impactos em observabilidade, procedimentos de recuperação e capacidade operacional. Para uma área de negócio, a mesma mudança pode precisar ser traduzida em termos de disponibilidade, impacto sobre clientes, risco e prazo. Para a liderança, talvez seja necessário apresentar apenas o efeito sobre risco, custo, capacidade ou resultado. O conteúdo fundamental é o mesmo, mas o contexto necessário para compreendê-lo não é.

Essa capacidade de tradução é especialmente importante em organizações grandes porque diferentes áreas desenvolvem vocabulários próprios. Termos técnicos possuem significados específicos para engenharia. Operações utiliza conceitos diferentes para descrever os mesmos eventos. Finanças, risco, jurídico, produto e negócio possuem seus próprios modelos mentais e critérios de relevância. A existência de uma informação em um domínio não significa que ela seja imediatamente compreensível em outro.

A IA pode funcionar como uma camada semântica entre esses domínios. Em vez de apenas resumir uma informação, pode reinterpretá-la dentro do contexto do destinatário, explicando seus impactos, relacionando-a aos conceitos que aquela área utiliza e preservando o vínculo com a informação original. O objetivo não é alterar o fato para torná-lo mais conveniente, mas alterar a forma de representação para reduzir a distância cognitiva entre a informação e quem precisa utilizá-la.

Isso exige uma distinção importante entre tradução e transformação. A tradução deve preservar o significado essencial da informação, enquanto a transformação pode produzir uma interpretação diferente. Uma IA que apresenta um incidente técnico para um executivo não deveria inventar uma conclusão executiva; deveria traduzir os fatos técnicos relevantes para o modelo de decisão daquele executivo, mantendo acesso às evidências e ao contexto original.

A memória organizacional pode, assim, funcionar em diferentes níveis de abstração. A informação original permanece disponível, mas diferentes consumidores podem acessar representações adequadas ao seu contexto. Um mesmo evento pode possuir uma representação técnica, operacional, financeira e executiva, todas vinculadas à mesma fonte.

Isso permite atacar simultaneamente os dois problemas apresentados no início deste artigo: a falta de informação e o excesso de informação. O objetivo não é transformar toda a organização em consumidora de uma base de conhecimento cada vez maior, mas fazer com que cada pessoa consiga acessar o conhecimento relevante, no nível de abstração adequado, quando precisar dele.

O ponto importante não é simplesmente colocar uma IA para “ler a Wiki”. É transformar conhecimento organizacional em uma infraestrutura viva, versionada, revisável, contextualizada e consumível por humanos e máquinas.

O fluxo poderia ser descrito de maneira bastante simples: humanos produzem conhecimento, sistemas registram sua proveniência, versionam e relacionam esse conhecimento, mecanismos de governança estabelecem sua validade e autoridade, IA ajuda a organizar e contextualizar as informações, humanos validam aquilo que é crítico e agentes e profissionais consomem o conhecimento na forma adequada ao seu contexto.

A comunicação deixa, assim, de ser exclusivamente um processo entre pessoas. Ela passa a incluir também os mecanismos pelos quais uma organização registra, preserva, valida, contextualiza, traduz, atualiza, filtra e redistribui aquilo que aprendeu.

## O onboarding como mecanismo de distribuição de conhecimento

Se a organização já possui conhecimento estruturado, o onboarding é uma das primeiras oportunidades para distribuí-lo. Um profissional contratado por sua competência técnica não precisa passar por um concurso disfarçado para provar novamente que sabe programar. O objetivo do onboarding técnico deveria ser diferente: permitir que ele desenvolva rapidamente um modelo mental de como aquela organização constrói sistemas.

Uma abordagem interessante é partir de conhecimento já existente. Imagine uma arquitetura produtiva de pagamentos. As regras de negócio, integrações externas e complexidades acidentais podem ser simplificadas ou removidas, mantendo-se os aspectos arquiteturais relevantes. O novo colaborador recebe então um problema artificial baseado naquela arquitetura e precisa implementar uma solução utilizando os padrões adotados pela empresa.

O exercício não mede se ele sabe desenvolver. A contratação já respondeu a essa pergunta. O exercício ensina como aquela organização desenvolve. Ele permite que o profissional descubra, na prática, como a empresa estrutura serviços, trata dependências, implementa observabilidade, utiliza mensageria, organiza configurações, lida com erros, define contratos e estabelece padrões de integração. Em vez de apenas ouvir sobre os padrões da empresa, o profissional precisa utilizá-los para resolver um problema.

Isso é mais eficiente do que uma sequência de apresentações sobre “como fazemos as coisas aqui”, porque transforma conhecimento organizacional em experiência prática. A pessoa não precisa apenas memorizar uma arquitetura ou um conjunto de padrões. Ela precisa construir algo dentro das restrições que representam a forma como a organização trabalha.

Existe ainda um benefício adicional. Se o exercício de onboarding é derivado da arquitetura produtiva, ele pode evoluir junto com ela. Quando os padrões arquiteturais mudam, o material de onboarding pode mudar também. Quando uma nova abordagem passa a ser adotada em produção, ela pode eventualmente aparecer no próximo exercício.

A própria arquitetura da empresa passa a ser fonte de material educacional. Isso cria um ciclo interessante: sistemas produtivos geram conhecimento, esse conhecimento é documentado e estruturado, a documentação gera exercícios de onboarding e os novos profissionais aprendem os padrões através da prática. Conforme a arquitetura evolui, o conhecimento e os exercícios podem evoluir junto.

O onboarding deixa então de ser apenas um processo de integração de pessoas. Ele passa a ser um mecanismo de propagação da arquitetura organizacional. Mais importante, passa a existir uma conexão direta entre aquilo que a organização aprendeu e aquilo que os próximos profissionais aprenderão. A memória organizacional deixa de ser apenas um arquivo do passado e passa a funcionar como mecanismo de transmissão de conhecimento para o futuro.

## O objetivo não é comunicar mais, mas comunicar melhor

Existe uma tentação permanente de resolver problemas de comunicação criando mais comunicação: mais reuniões, mais canais, mais relatórios, mais dashboards, mais e-mails, mais notificações. Mas uma organização não precisa necessariamente de mais informação. Precisa de melhores caminhos para que a informação relevante alcance quem precisa dela.

O objetivo da comunicação organizacional não é maximizar o volume de informação transmitida, mas reduzir a distância entre realidade, conhecimento e decisão. Isso significa saber quando comunicar, para quem comunicar, com qual nível de detalhe e por qual canal.

A inteligência artificial pode ajudar nesse processo como uma camada de filtragem contextual. Em vez de distribuir toda informação para todos, agentes podem analisar mudanças, incidentes e eventos e apresentar a cada stakeholder aquilo que é relevante para seu contexto, preservando o acesso à informação original quando necessário. A IA, nesse caso, não substitui a comunicação. Ela ajuda a reduzir o ruído e a aproximar a informação de quem possui condições de utilizá-la.

Uma organização eficiente não é aquela em que todos sabem tudo. É aquela em que cada pessoa recebe o contexto necessário para tomar boas decisões, em que informações importantes conseguem atravessar fronteiras organizacionais, em que decisões podem ser tomadas próximas da realidade e em que o conhecimento crítico não depende de uma única pessoa. O objetivo, portanto, não é comunicar mais. É comunicar melhor.

A engenharia da comunicação organizacional começa na arquitetura que determina como a informação circula, é filtrada, contextualizada, transformada em conhecimento e utilizada para tomar decisões. E, quando os efeitos dessas decisões retornam à organização, o próprio sistema de comunicação pode ser ajustado. É assim que comunicação deixa de ser apenas transmissão de informação e passa a funcionar como infraestrutura de aprendizado organizacional.

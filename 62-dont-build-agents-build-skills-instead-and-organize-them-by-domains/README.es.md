| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# No crees agentes, crea Skills. Y organízalas por dominios.

_Una propuesta de arquitectura para organizar, descubrir y componer Agent Skills en entornos corporativos._

**Resumen**: Mi propuesta es cambiar la forma en que pensamos la especialización en arquitecturas basadas en agentes: en lugar de crear un agente para cada especialidad, debemos tratar las Skills como unidades de conocimiento procedimental que pueden descubrirse, combinarse y utilizarse por los agentes según sea necesario. Para que esto funcione en entornos corporativos, defiendo organizar las Skills por dominios de negocio y establecer relaciones explícitas de dependencia y asociación entre ellas. Esta estructura debe estar acompañada de un mecanismo de descubrimiento y resolución capaz de seleccionar las capacidades relevantes y cargarlas bajo demanda, sin sobrecargar el contexto del modelo. También necesitamos un runtime responsable de coordinar esta composición, ejecutar herramientas y aplicar gobernanza, permisos y controles operativos. El objetivo no es eliminar los agentes, sino construir una arquitectura en la que la especialización resida en las Skills y la inteligencia de orquestación permita encontrar y componer la capacidad adecuada, en el contexto adecuado y bajo los permisos correctos.

---

En diciembre de 2025, Barry Zhang y Mahesh Murag, de Anthropic, presentaron la charla "[Don't Build Agents, Build Skills Instead](https://www.youtube.com/watch?v=CEvIs9y1uog)". La discusión volvió a circular recientemente en las redes sociales y llamó mi atención por plantear una cuestión que considero cada vez más relevante para la arquitectura de sistemas basados en IA: ¿estamos creando agentes especializados para resolver problemas que podrían abordarse mediante mecanismos más simples y reutilizables?

Mi primera reacción a la propuesta fue de escepticismo. Poner cientos o miles de Skills a disposición de un agente parecía introducir un problema evidente. ¿Cómo evitar que tantas capacidades dificulten el descubrimiento de la habilidad correcta, aumenten el consumo de tokens y hagan que el contexto sea cada vez más complejo? Al fin y al cabo, sustituir decenas de agentes por un catálogo extenso de instrucciones no significa necesariamente simplificar una arquitectura. La complejidad puede simplemente cambiar de lugar.

Aun así, decidí examinar la propuesta con más atención. Hasta entonces, mi razonamiento seguía otra dirección. En un artículo anterior, "[Más allá de los agentes generalistas: una arquitectura basada en microagentes](https://cpzjunior.substack.com/p/alem-dos-agentes-generalistas-uma)", exploré cómo distribuir responsabilidades entre agentes especializados, cada uno con sus propios conocimientos, instrucciones y herramientas. Ya conocía el concepto de Skills, pero la perspectiva presentada por los ingenieros de Anthropic me llevó a reconsiderar cómo podrían organizarse y utilizarse estas capacidades en una arquitectura de este tipo. La cuestión pasó a ser otra: ¿realmente necesitamos agentes diferentes para cada especialidad o podemos mantener agentes más generalistas y delegar la especialización en las Skills, incorporadas según lo requiera la tarea?

Esto no significa que las arquitecturas multiagente hayan perdido su relevancia. Significa que necesitamos distinguir entre especialización del conocimiento e independencia de ejecución. La existencia de una especialidad, por sí sola, no justifica la creación de otro agente. Esta distinción cambia la forma de pensar la modularización y abre espacio para una arquitectura en la que las capacidades sean independientes, reutilizables y estén organizadas según los dominios de negocio.

## Skills como unidad de especialización

Una Skill representa una capacidad reutilizable que reúne instrucciones, conocimientos, procedimientos y recursos auxiliares necesarios para realizar una actividad determinada. Describe cómo debe llevarse a cabo una tarea, qué información debe tenerse en cuenta, qué herramientas pueden utilizarse y qué condiciones deben observarse durante la ejecución.

En un entorno de comercio electrónico, por ejemplo, podríamos tener Skills para el análisis de pedidos, la validación de inventario, el cálculo de costes de envío, la conciliación de pagos y la detección de pedidos sospechosos. Cada capacidad podría desarrollarse, versionarse y evolucionar de forma independiente, sin exigir la creación de un agente específico.

Esta separación permite distinguir tres elementos que con frecuencia terminan mezclándose en las arquitecturas de agentes. El agente es responsable del razonamiento, la interacción y la coordinación de la tarea. La Skill concentra el conocimiento procedimental necesario para realizar una actividad especializada. Las Tools proporcionan operaciones ejecutables e integraciones con sistemas externos. Una herramienta de consulta de inventario, por ejemplo, puede ser utilizada por diferentes Skills, sin pertenecer exclusivamente a ninguna de ellas.

Una Skill, por lo tanto, no es simplemente un agente más pequeño ni un conjunto de herramientas agrupadas. No necesita tener identidad propia, estado independiente ni autonomía para tomar decisiones. Su función es proporcionar al agente la especialización necesaria para llevar a cabo una actividad determinada. Esta distinción es importante porque permite reutilizar capacidades sin replicar estructuras de ejecución y coordinación.

Otro aspecto relevante de la propuesta de Anthropic es la carga progresiva, conocida como progressive disclosure. En lugar de poner anticipadamente a disposición todo el contenido de todas las Skills, el agente recibe inicialmente información básica para identificar las capacidades potencialmente relevantes. Las instrucciones completas y los recursos auxiliares se cargan únicamente cuando son necesarios. Esto reduce la cantidad de información presente en el contexto y permite trabajar con catálogos más grandes sin convertir cada llamada al modelo en una presentación de todas las capacidades disponibles.

Sin embargo, la carga progresiva solo resuelve una parte del problema. Cuando pasamos de unas pocas decenas de Skills a cientos o miles, necesitamos establecer una estructura que permita clasificarlas, descubrir sus relaciones y componer conjuntos adecuados para cada solicitud. Es en este punto cuando la organización del catálogo se convierte en una decisión arquitectónica.

## Los dominios como estructura de organización

Mi propuesta es organizar las Skills a partir de los dominios de negocio, utilizando conceptos del Domain-Driven Design (DDD). La intención es preservar el contexto al que pertenece cada capacidad, evitando que conocimientos y procedimientos de diferentes partes de la organización se agrupen en estructuras genéricas, sin una delimitación clara de responsabilidades.

En una aplicación de comercio electrónico, podríamos tener dominios como Operaciones, Logística, Finanzas y Relación con Clientes. Dentro de Operaciones, por ejemplo, existiría el subdominio de Gestión de Pedidos, que reuniría capacidades relacionadas con el análisis, la validación y el procesamiento de pedidos. Esta estructura podría avanzar tantos niveles como fueran necesarios para representar adecuadamente la organización del negocio.

Es importante, sin embargo, no confundir esta jerarquía con los límites de contexto definidos por DDD. Un árbol de directorios puede representar una clasificación funcional, pero no necesariamente corresponde a los Bounded Contexts de la aplicación. Los límites de contexto determinan dónde un modelo de dominio tiene significado y responsabilidad propios. La organización de las Skills debe respetar estos límites, sin impedir que las capacidades sean consumidas por otros contextos.

Una Skill de cálculo de costes de envío, por ejemplo, pertenece al contexto de Logística, pero puede utilizarse durante el procesamiento de un pedido en Operaciones. Esto no significa que ambos contextos deban compartir sus modelos de dominio ni que sea necesario replicar la capacidad de cálculo. Significa simplemente que existe una relación entre responsabilidades distintas, que debe representarse sin introducir un acoplamiento innecesario.

La jerarquía organiza el catálogo, pero no debe determinar cómo se relacionan las capacidades durante la ejecución. Para representar estas conexiones, propongo combinar la estructura jerárquica con un grafo de relaciones, mediante un enfoque similar al que utiliza Obsidian para conectar documentos a través de referencias.

## Relaciones y composición de capacidades

Cada Skill puede declarar en sus metadatos las relaciones que mantiene con otras capacidades. Estas relaciones deben distinguir las dependencias necesarias para la ejecución de las asociaciones que simplemente amplían las posibilidades de descubrimiento.

Las dependencias representan capacidades que deben participar en una ejecución determinada para que la tarea se complete adecuadamente. Las Skills asociadas, por otro lado, representan capacidades relacionadas funcional o semánticamente, que pueden ser relevantes según el contexto, pero no necesitan cargarse automáticamente.

Consideremos una Skill de análisis de pedidos. Para realizar determinadas comprobaciones, puede depender de la validación de inventario y del cálculo de costes de envío. Al mismo tiempo, puede estar relacionada con el análisis de costes y la detección de pedidos sospechosos. Las primeras representan dependencias de ejecución; las demás amplían el conjunto de posibilidades que el runtime puede considerar durante el descubrimiento.

Esta distinción evita que toda relación entre capacidades se interprete como una obligación de carga. Una Skill relacionada no necesita participar en todas las ejecuciones, del mismo modo que una dependencia no necesita ser recíproca. El grafo representa relaciones dirigidas y puede atravesar diferentes dominios, sin exigir que se modifique la jerarquía organizativa.

Las relaciones pueden declararse directamente en los metadatos de la Skill:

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

La aplicación puede interpretar estas referencias y construir el grafo en memoria, sin necesidad de utilizar inicialmente una base de datos especializada. Las propias Skills funcionan como unidades de documentación y declaración de relaciones, lo que permite versionar y administrar el catálogo junto con el resto del código, por ejemplo, utilizando Git.

A medida que el modelo evoluciona, puede resultar interesante distinguir otros tipos de relación. Una referencia a una base documental, por ejemplo, no representa necesariamente una dependencia de ejecución. Una Skill puede necesitar consultar información de otra área sin tener que invocar una segunda Skill. Del mismo modo, una dependencia puede ser obligatoria en un flujo determinado y condicional en otro.

Esta diferenciación evita que el grafo se convierta en una representación genérica de cualquier tipo de relación. Cuanto más claras sean las semánticas declaradas en los metadatos, más predecible será la composición realizada por el runtime.

También es necesario considerar las dependencias transitivas. Si una Skill depende de otra que, a su vez, depende de una tercera, el runtime debe resolver toda la cadena antes de poner a disposición los recursos necesarios para la ejecución. Este proceso exige validar referencias, identificar ciclos, comprobar la compatibilidad entre versiones y gestionar dependencias no disponibles. La composición no puede depender únicamente de la lectura de las relaciones declaradas de forma inmediata.

La combinación de jerarquía y grafo ofrece, por tanto, dos perspectivas complementarias. La primera preserva la organización por dominios y la responsabilidad de cada capacidad. La segunda permite combinar las Skills según las necesidades de la tarea, incluso cuando pertenecen a contextos diferentes.

## Descubrimiento y gestión del contexto

Organizar el catálogo no resuelve automáticamente el problema de seleccionar las capacidades adecuadas. La aplicación todavía necesita identificar un punto de entrada para el descubrimiento, ya sea mediante la navegación entre dominios, la búsqueda textual, la clasificación de la solicitud o la selección asistida por el propio modelo.

Considero importante separar este proceso en tres etapas. El descubrimiento identifica las Skills potencialmente relevantes para la solicitud. La resolución determina qué capacidades deben participar en la ejecución, teniendo en cuenta sus dependencias y restricciones. La carga pone a disposición del modelo únicamente las instrucciones, referencias y recursos necesarios para realizar la tarea.

Esta separación es relevante porque encontrar una Skill semánticamente relacionada no significa necesariamente encontrar todas las capacidades necesarias para la ejecución. Una búsqueda puede identificar correctamente una Skill de análisis de pedidos, pero no recuperar la capacidad de validación de inventario de la que depende. El problema no está en la relevancia del resultado inicial, sino en la ausencia de una resolución estructural de las dependencias.

Por eso, no considero adecuado tratar la búsqueda vectorial como un requisito inicial de la arquitectura. Los metadatos, las referencias explícitas y las relaciones estructuradas ya permiten implementar un mecanismo de descubrimiento relativamente sencillo. Dependiendo del catálogo, una combinación de navegación jerárquica, filtros y búsqueda textual puede ser suficiente. Los mecanismos de recuperación semántica pueden incorporarse cuando la ambigüedad de las solicitudes o la diversidad de las descripciones justifiquen su utilización.

Estas estrategias no son excluyentes. La búsqueda semántica puede identificar las capacidades candidatas, mientras que el grafo resuelve sus dependencias y amplía el conjunto de recursos necesarios para la ejecución. Lo importante es no confundir la recuperación por similitud con la composición de capacidades.

También existe una cuestión fundamental sobre la gestión del contexto. Pedirle al modelo, mediante un prompt, que ignore la información anterior no significa eliminarla del contexto. Si el historial sigue enviándose a la API, continúa formando parte de la entrada del modelo y puede consumir tokens.

El control efectivo depende de que la aplicación decida qué mensajes, instrucciones y configuraciones se enviarán en cada llamada. Esto incluye la construcción del system prompt, los mensajes de interacción y las herramientas disponibles. El modelo no necesita conocer anticipadamente todo el catálogo. La aplicación identifica las capacidades relevantes, resuelve sus relaciones y prepara el contexto necesario para cada ejecución.

Esta responsabilidad es especialmente importante en entornos corporativos, en los que diferentes solicitudes pueden exigir conocimientos, herramientas y permisos completamente distintos. El contexto debe construirse de acuerdo con la tarea y no acumularse indiscriminadamente a lo largo de las interacciones.

## El runtime como componente arquitectónico

El runtime es el componente responsable de transformar el catálogo en capacidades efectivamente utilizables. No debe tratarse únicamente como un mecanismo de construcción de prompts, sino como una capa de orquestación que realiza el descubrimiento, la resolución de dependencias, la carga de recursos y el control de ejecución.

Es en él donde la estructura jerárquica y el grafo empiezan a generar valor operativo. A partir de una solicitud, el runtime identifica las capacidades candidatas, verifica sus relaciones, resuelve las dependencias necesarias y pone a disposición del agente las instrucciones y herramientas pertinentes. Durante este proceso, también debe gestionar versiones incompatibles, referencias inexistentes y fallos en la disponibilidad de recursos.

En entornos corporativos, esta responsabilidad también implica gobernanza. La selección de una Skill no debe conceder automáticamente acceso a las herramientas o los datos que menciona. Los permisos deben verificarse de forma independiente, teniendo en cuenta la identidad del usuario, la aplicación, la finalidad de la operación y las políticas de acceso establecidas por la organización.

Esta separación es fundamental porque una Skill también representa una superficie de ataque. Sus instrucciones pueden orientar al agente para consultar información interna, utilizar herramientas o ejecutar scripts. El hecho de que una capacidad esté disponible en el catálogo no significa que sea confiable ni que cualquier usuario pueda utilizarla.

El ciclo de vida de las Skills debe contemplar procedencia, versionado, revisión, validación y publicación. Los recursos ejecutables deben operar en entornos controlados, con límites de acceso y ejecución. Los cambios deben ser trazables y la organización debe poder identificar qué versión de una Skill participó en una operación determinada.

También considero importante establecer niveles de confianza. Las capacidades homologadas por la organización y mantenidas por los equipos responsables de los dominios no deberían recibir necesariamente el mismo tratamiento que las Skills experimentales o procedentes de fuentes externas. Esta clasificación permite aplicar políticas de publicación y utilización compatibles con el riesgo de cada capacidad.

En una implementación con AWS Bedrock, por ejemplo, sería posible desarrollar este mecanismo utilizando directamente la API Converse, mediante llamadas como ConverseAsync o ConverseStreamAsync, sin necesidad de adoptar el servicio Bedrock Agents. La aplicación mantendría el catálogo, ejecutaría el descubrimiento, resolvería las dependencias y construiría dinámicamente los mensajes y las herramientas disponibles para el modelo.

En este escenario, Bedrock proporcionaría la infraestructura de interacción con el modelo, mientras que la aplicación mantendría el control sobre la arquitectura de capacidades. El descubrimiento, la composición, la gestión del contexto y la gobernanza seguirían siendo responsabilidades del runtime desarrollado por la organización.

Este enfoque no se limita a Bedrock. El mismo principio puede implementarse con otros proveedores de modelos y diferentes mecanismos de almacenamiento. La elección entre utilizar servicios gestionados o desarrollar el runtime internamente dependerá de los requisitos de gobernanza, integración, seguridad, observabilidad y control operativo.

El punto central es reconocer que la complejidad no desaparece al reducir el número de agentes. Pasa a concentrarse en una infraestructura responsable de descubrir, componer y ejecutar capacidades bajo demanda. Por lo tanto, el runtime debe tratarse como un componente crítico de la arquitectura, con responsabilidades y criterios de calidad claramente definidos.

## Lo que las investigaciones recientes empiezan a indicar

El debate sobre sustituir agentes especializados por Skills ya aparece en trabajos de investigación que estudian problemas relacionados con la selección, organización y composición de capacidades a gran escala. Aunque presentan enfoques y objetivos diferentes, estos estudios ayudan a comprender los límites de la propuesta y ofrecen elementos para fundamentar la arquitectura.

El trabajo "[When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail](https://arxiv.org/abs/2601.04748)", de Xiaoxiao Li, investiga precisamente cuándo un único agente equipado con Skills puede sustituir a un sistema multiagente. La investigación explora la posibilidad de representar los comportamientos de agentes especializados como capacidades seleccionables por un agente central.

Los experimentos indican reducciones en el consumo de tokens y la latencia, manteniendo una precisión competitiva en determinados benchmarks. Sin embargo, también señalan una limitación importante: la selección de Skills puede perder precisión cuando el catálogo crece y cuando existen capacidades semánticamente similares. Esto demuestra que el problema no está únicamente en la cantidad de capacidades disponibles, sino también en la dificultad para distinguirlas correctamente. La organización jerárquica aparece como una posible estrategia para mitigar esta limitación.

Otro trabajo relevante es "[AgentSkillOS: Organizing, Orchestrating, and Benchmarking Agent Skills at Ecosystem Scale](https://arxiv.org/abs/2603.02176)", de Hao Li y colaboradores. La propuesta organiza las Skills en un árbol de capacidades y utiliza pipelines basados en grafos dirigidos acíclicos para orquestar su ejecución. Los experimentos exploran catálogos que varían entre 200 y 200 mil Skills, investigando los beneficios de una organización estructurada en comparación con la invocación plana.

La relación con la arquitectura presentada aquí es directa. La organización jerárquica facilita la navegación y el descubrimiento, mientras que las dependencias estructuradas permiten componer capacidades sin exigir que todas estén previamente disponibles en el contexto. Existe, sin embargo, una diferencia de énfasis: mi propuesta utiliza los dominios de negocio como referencia para la clasificación de las Skills, procurando preservar los límites de responsabilidad definidos por la arquitectura corporativa.

Por su parte, el artículo "[Graph-of-Skills: Dependency-Aware Structural Retrieval for Massive Agent Skills](https://aclanthology.org/2026.emnlp-main.2614/)", publicado en EMNLP 2026, aborda un problema complementario: encontrar no solo las Skills semánticamente relacionadas con la tarea, sino también sus dependencias necesarias. La propuesta construye un grafo de capacidades y recupera un conjunto limitado de Skills, teniendo en cuenta las relaciones estructurales y el presupuesto de contexto.

Este trabajo es particularmente relevante porque demuestra la importancia de separar la recuperación semántica de la resolución de dependencias. Encontrar una capacidad pertinente no garantiza que se haya recuperado el conjunto necesario para la ejecución. El grafo pasa a formar parte del mecanismo de descubrimiento y deja de ser únicamente una estructura de documentación.

Por último, "[Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG](https://aclanthology.org/2026.findings-emnlp.172/)", publicado en Findings of EMNLP 2026, explora la transformación de bases de conocimiento corporativas en directorios jerárquicos de Skills. El agente navega progresivamente por la estructura, partiendo de visiones generales hasta llegar a los documentos específicos. El trabajo también destaca que esta estrategia no es universalmente superior: su rendimiento depende de la estructura y las características del conjunto de datos.

Es importante distinguir el alcance y la etapa de validación de estas investigaciones. Graph-of-Skills fue publicado en las actas principales de EMNLP 2026, mientras que Corpus2Skill fue publicado en Findings de la misma conferencia. Los trabajos de Xiaoxiao Li y AgentSkillOS están disponibles como preprints en arXiv. Además, los resultados se obtienen en benchmarks y condiciones experimentales específicas. Ayudan a fundamentar la investigación, pero no demuestran que la misma arquitectura vaya a ofrecer un rendimiento superior en cualquier entorno corporativo.

Lo que considero particularmente relevante es la convergencia entre estas investigaciones. La organización jerárquica, el descubrimiento estructurado, la resolución de dependencias y el control del contexto empiezan a aparecer como problemas centrales para las arquitecturas basadas en Skills. Son precisamente las dimensiones que deben tenerse en cuenta cuando pasamos de demostraciones con pocas capacidades a pensar en aplicaciones corporativas de mayor escala.

## ¿Cuándo seguimos necesitando múltiples agentes?

La propuesta no consiste en eliminar los agentes especializados en todos los escenarios. Existen situaciones en las que la separación sigue siendo una decisión arquitectónica adecuada, especialmente cuando necesitamos identidades independientes, diferentes niveles de autonomía, aislamiento del contexto, permisos distintos, ciclos de vida propios o ejecución en paralelo.

La distinción más importante es entre especialización de capacidades e independencia de ejecución. Si la diferencia entre dos componentes reside esencialmente en los conocimientos o procedimientos utilizados, una Skill puede ser suficiente. Si existe una necesidad real de autonomía, estado independiente, aislamiento o coordinación de actividades simultáneas, un agente separado sigue teniendo sentido.

También existen situaciones en las que la separación es necesaria por razones de seguridad y gobernanza. Un agente responsable de una operación financiera, por ejemplo, puede requerir un contexto aislado, una identidad operativa propia y políticas de autorización diferentes de las utilizadas por un agente de atención al cliente. En este caso, la separación no se debe únicamente a la especialidad, sino a requisitos concretos de arquitectura y control.

Por lo tanto, la decisión de crear otro agente debe derivarse de las características de la ejecución y no simplemente de la existencia de una nueva especialidad. Skills y agentes no son alternativas mutuamente excluyentes. Una arquitectura puede utilizar agentes con diferentes niveles de autonomía y compartir un catálogo común de capacidades.

## Cómo validar esta hipótesis

A pesar de los indicios presentados por las investigaciones, considero esta arquitectura una hipótesis en exploración. Antes de adoptarla como estándar, sería necesario construir una prueba de concepto y comparar diferentes estrategias de descubrimiento y ejecución.

Una evaluación podría considerar cuatro enfoques: poner todas las Skills a disposición del agente, utilizar recuperación semántica para seleccionar las capacidades relevantes, organizar las Skills por dominios y relaciones explícitas y, por último, utilizar una arquitectura multiagente especializada.

La comparación debería considerar algo más que el consumo de tokens o la latencia. Es necesario evaluar la precisión en la selección de capacidades, la tasa de finalización de las tareas, la frecuencia de invocaciones innecesarias, la resolución de dependencias y la capacidad de ejecutar solicitudes que atraviesan diferentes dominios.

También sería importante evaluar el comportamiento con catálogos crecientes y Skills con responsabilidades semánticamente próximas. Una arquitectura que funciona bien con unas pocas decenas de capacidades puede presentar problemas completamente diferentes cuando necesita gestionar miles. El crecimiento del catálogo debe ir acompañado de pruebas que permitan identificar no solo el coste de recuperación, sino también la calidad de la composición y la previsibilidad de la ejecución.

En entornos corporativos, la evaluación también debe considerar el versionado, la trazabilidad, la observabilidad, el control de acceso y la complejidad del mantenimiento. Una arquitectura que reduce el consumo de tokens, pero exige un runtime excesivamente complejo y difícil de gobernar, puede representar un intercambio poco ventajoso.

La hipótesis debe demostrar no solo que es posible ejecutar tareas con menos agentes, sino que la organización por capacidades produce una arquitectura más sencilla de evolucionar, integrar y mantener. Esta es una evaluación que debe considerar el ciclo de vida completo de la solución, desde la creación de una Skill hasta su utilización, monitorización y eventual retirada.

## Una arquitectura de capacidades en construcción

La idea de sustituir parte de los microagentes por Skills cambia la forma en que podemos pensar la especialización en los sistemas corporativos de IA. En lugar de crear un agente para cada dominio, podemos investigar una arquitectura en la que los agentes utilicen capacidades modulares, organizadas de acuerdo con los dominios de negocio y conectadas mediante relaciones explícitas.

Desde esta perspectiva, los dominios preservan la organización y las responsabilidades del negocio; las Skills representan capacidades especializadas; el grafo establece sus relaciones y dependencias; las Tools proporcionan operaciones e integraciones; y el runtime controla el descubrimiento, la composición, el contexto, la autorización y la ejecución.

Los trabajos recientes ofrecen evidencias interesantes en esta dirección, pero también muestran que la selección de capacidades, la organización de grandes catálogos y la composición de dependencias siguen siendo problemas relevantes. No hay motivos para asumir que una arquitectura basada en Skills será automáticamente más eficiente en cualquier escenario. Su adopción debe estar orientada por requisitos concretos y validarse en condiciones próximas a las de su utilización real.

Quizás el próximo avance en las arquitecturas de agentes no esté en crear agentes cada vez más especializados, sino en construir infraestructuras capaces de distribuir la especialización bajo demanda.

No necesitamos necesariamente un agente para cada especialidad. Necesitamos una arquitectura capaz de encontrar, componer y ejecutar la especialidad adecuada, en el contexto adecuado y bajo los permisos correctos.

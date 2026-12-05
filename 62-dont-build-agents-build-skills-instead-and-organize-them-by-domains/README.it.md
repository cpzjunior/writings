| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# Non creare agenti, crea Skills. E organizzale per domini.

_Una proposta di architettura per organizzare, scoprire e comporre Agent Skills in ambienti aziendali._

**Sintesi**: La mia proposta è cambiare il modo in cui pensiamo alla specializzazione nelle architetture basate su agenti: invece di creare un agente per ogni specializzazione, dovremmo trattare le Skills come unità di conoscenza procedurale che possono essere individuate, combinate e utilizzate dagli agenti in base alle necessità. Affinché questo funzioni negli ambienti aziendali, sostengo che le Skills debbano essere organizzate per domini di business e che vengano stabilite relazioni esplicite di dipendenza e associazione tra di esse. Questa struttura deve essere accompagnata da un meccanismo di discovery e risoluzione in grado di selezionare le capacità rilevanti e caricarle on demand, senza sovraccaricare il contesto del modello. Abbiamo inoltre bisogno di un runtime responsabile del coordinamento di questa composizione, dell'esecuzione degli strumenti e dell'applicazione di governance, autorizzazioni e controlli operativi. L'obiettivo non è eliminare gli agenti, ma costruire un'architettura in cui la specializzazione risieda nelle Skills e l'intelligenza di orchestrazione consenta di individuare e comporre la capacità giusta, nel contesto giusto e con le autorizzazioni corrette.

---

Nel dicembre 2025, Barry Zhang e Mahesh Murag, di Anthropic, hanno presentato il talk "[Don't Build Agents, Build Skills Instead](https://www.youtube.com/watch?v=CEvIs9y1uog)". La discussione ha ripreso a circolare recentemente sui social network e ha attirato la mia attenzione perché solleva una questione che considero sempre più rilevante per l'architettura dei sistemi basati sull'IA: stiamo creando agenti specializzati per risolvere problemi che potrebbero essere gestiti da meccanismi più semplici e riutilizzabili?

La mia prima reazione alla proposta è stata di scetticismo. Mettere a disposizione di un agente centinaia o migliaia di Skills sembrava introdurre un problema evidente. Come evitare che un numero così elevato di capacità renda più difficile individuare quella corretta, aumenti il consumo di token e renda il contesto sempre più complesso? Dopotutto, sostituire decine di agenti con un ampio catalogo di istruzioni non significa necessariamente semplificare un'architettura. La complessità potrebbe semplicemente spostarsi altrove.

Ho comunque deciso di esaminare la proposta più attentamente. Fino a quel momento, il mio ragionamento seguiva un'altra direzione. In un precedente articolo, "[Oltre gli agenti generalisti: un'architettura basata su micro-agenti](https://cpzjunior.substack.com/p/alem-dos-agentes-generalistas-uma)", avevo esplorato come distribuire le responsabilità tra agenti specializzati, ciascuno con conoscenze, istruzioni e strumenti propri. Conoscevo già il concetto di Skills, ma la prospettiva presentata dagli ingegneri di Anthropic mi ha portato a riconsiderare come queste capacità potessero essere organizzate e utilizzate in un'architettura di questo tipo. La questione è diventata un'altra: abbiamo davvero bisogno di agenti diversi per ogni specializzazione oppure possiamo mantenere agenti più generalisti e delegare la specializzazione alle Skills, incorporate in base alle esigenze del task?

Questo non significa che le architetture multi-agente abbiano perso la loro rilevanza. Significa che dobbiamo distinguere la specializzazione della conoscenza dall'indipendenza dell'esecuzione. L'esistenza di una specializzazione, di per sé, non giustifica la creazione di un altro agente. Questa distinzione cambia il modo di concepire la modularizzazione e apre la strada a un'architettura in cui le capacità siano indipendenti, riutilizzabili e organizzate secondo i domini di business.

## Skills come unità di specializzazione

Una Skill rappresenta una capacità riutilizzabile che riunisce istruzioni, conoscenze, procedure e risorse ausiliarie necessarie per svolgere una determinata attività. Descrive come deve essere condotto un task, quali informazioni devono essere considerate, quali strumenti possono essere utilizzati e quali condizioni devono essere rispettate durante l'esecuzione.

In un ambiente e-commerce, ad esempio, potremmo avere Skills per l'analisi degli ordini, la validazione delle scorte, il calcolo delle spese di spedizione, la riconciliazione dei pagamenti e il rilevamento di ordini sospetti. Ogni capacità potrebbe essere sviluppata, versionata ed evoluta indipendentemente, senza richiedere la creazione di un agente specifico.

Questa separazione consente di distinguere tre elementi che spesso finiscono per essere confusi nelle architetture basate su agenti. L'agente è responsabile del ragionamento, dell'interazione e del coordinamento del task. La Skill concentra la conoscenza procedurale necessaria per svolgere un'attività specializzata. Le Tools mettono a disposizione operazioni eseguibili e integrazioni con sistemi esterni. Uno strumento per consultare le scorte, ad esempio, può essere utilizzato da diverse Skills, senza appartenere esclusivamente a nessuna di esse.

Una Skill, quindi, non è semplicemente un agente più piccolo o un insieme di strumenti raggruppati. Non ha bisogno di possedere un'identità propria, uno stato indipendente o autonomia decisionale. Il suo ruolo è fornire all'agente la specializzazione necessaria per svolgere una determinata attività. Questa distinzione è importante perché consente di riutilizzare le capacità senza replicare le strutture di esecuzione e coordinamento.

Un altro aspetto rilevante della proposta di Anthropic è il caricamento progressivo, noto come progressive disclosure. Invece di mettere anticipatamente a disposizione tutto il contenuto di tutte le Skills, l'agente riceve inizialmente informazioni di base per identificare le capacità potenzialmente rilevanti. Le istruzioni complete e le risorse ausiliarie vengono caricate soltanto quando necessario. Questo riduce la quantità di informazioni presenti nel contesto e consente di lavorare con cataloghi più ampi senza trasformare ogni chiamata al modello in una presentazione di tutte le capacità disponibili.

Il caricamento progressivo, tuttavia, risolve soltanto una parte del problema. Quando passiamo da qualche decina di Skills a centinaia o migliaia, dobbiamo stabilire una struttura che permetta di classificarle, individuare le loro relazioni e comporre insiemi adeguati a ogni richiesta. È a questo punto che l'organizzazione del catalogo diventa una decisione architetturale.

## I domini come struttura organizzativa

La mia proposta è organizzare le Skills a partire dai domini di business, utilizzando i concetti del Domain-Driven Design (DDD). L'intento è preservare il contesto a cui appartiene ogni capacità, evitando che conoscenze e procedure provenienti da diverse parti dell'organizzazione vengano raggruppate in strutture generiche, prive di una chiara delimitazione delle responsabilità.

In un'applicazione e-commerce, potremmo avere domini come Operations, Logistica, Finance e Relazioni con i Clienti. All'interno di Operations, ad esempio, esisterebbe il sottodominio di Gestione degli Ordini, che riunirebbe capacità legate all'analisi, alla validazione e all'elaborazione degli ordini. Questa struttura potrebbe articolarsi su tutti i livelli necessari per rappresentare adeguatamente l'organizzazione del business.

È importante, tuttavia, non confondere questa gerarchia con i bounded context definiti dal DDD. Un albero di directory può rappresentare una classificazione funzionale, ma non corrisponde necessariamente ai Bounded Context dell'applicazione. I confini dei contesti determinano dove un modello di dominio possiede un significato e responsabilità propri. L'organizzazione delle Skills deve rispettare questi confini, senza impedire che le capacità vengano utilizzate da altri contesti.

Una Skill per il calcolo delle spese di spedizione, ad esempio, appartiene al contesto della Logistica, ma può essere utilizzata durante l'elaborazione di un ordine in Operations. Questo non significa che i due contesti debbano condividere i propri modelli di dominio o che la capacità di calcolo debba essere replicata. Significa semplicemente che esiste una relazione tra responsabilità distinte, che deve essere rappresentata senza introdurre un accoppiamento non necessario.

La gerarchia organizza il catalogo, ma non deve determinare il modo in cui le capacità si relazionano durante l'esecuzione. Per rappresentare queste connessioni, propongo di combinare la struttura gerarchica con un grafo di relazioni, secondo un approccio simile a quello utilizzato da Obsidian per collegare documenti attraverso riferimenti.

## Relazioni e composizione delle capacità

Ogni Skill può dichiarare nei propri metadati le relazioni che intrattiene con altre capacità. Queste relazioni devono distinguere le dipendenze necessarie all'esecuzione dalle associazioni che ampliano soltanto le possibilità di discovery.

Le dipendenze rappresentano capacità che devono partecipare a una determinata esecuzione affinché il task possa essere completato correttamente. Le Skills associate, invece, rappresentano capacità correlate dal punto di vista funzionale o semantico, che possono essere rilevanti in base al contesto, ma non devono necessariamente essere caricate automaticamente.

Consideriamo una Skill per l'analisi degli ordini. Per eseguire determinate verifiche, potrebbe dipendere dalla validazione delle scorte e dal calcolo delle spese di spedizione. Allo stesso tempo, potrebbe essere correlata all'analisi dei costi e al rilevamento di ordini sospetti. Le prime rappresentano dipendenze di esecuzione; le altre ampliano l'insieme delle possibilità che il runtime può prendere in considerazione durante la discovery.

Questa distinzione evita che ogni relazione tra capacità venga interpretata come un obbligo di caricamento. Una Skill correlata non deve partecipare a tutte le esecuzioni, così come una dipendenza non deve necessariamente essere reciproca. Il grafo rappresenta relazioni direzionali e può attraversare domini diversi, senza richiedere modifiche alla gerarchia organizzativa.

Le relazioni possono essere dichiarate direttamente nei metadati della Skill:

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

L'applicazione può interpretare questi riferimenti e costruire il grafo in memoria, senza richiedere inizialmente un database specializzato. Le stesse Skills fungono da unità di documentazione e dichiarazione delle relazioni, consentendo di versionare e amministrare il catalogo insieme al resto del codice, ad esempio utilizzando Git.

Con l'evoluzione del modello, potrebbe essere interessante distinguere altri tipi di relazione. Un riferimento a una base documentale, ad esempio, non rappresenta necessariamente una dipendenza di esecuzione. Una Skill potrebbe aver bisogno di consultare informazioni di un'altra area senza dover invocare una seconda Skill. Allo stesso modo, una dipendenza potrebbe essere obbligatoria in un determinato flusso e condizionale in un altro.

Questa differenziazione evita che il grafo si trasformi in una rappresentazione generica di qualsiasi tipo di relazione. Più chiare saranno le semantiche dichiarate nei metadati, più prevedibile sarà la composizione realizzata dal runtime.

È inoltre necessario considerare le dipendenze transitive. Se una Skill dipende da un'altra che, a sua volta, dipende da una terza, il runtime deve risolvere l'intera catena prima di rendere disponibili le risorse necessarie all'esecuzione. Questo processo richiede la validazione dei riferimenti, l'identificazione dei cicli, la compatibilità tra versioni e la gestione delle dipendenze non disponibili. La composizione non può basarsi soltanto sulla lettura delle relazioni dichiarate direttamente.

La combinazione tra gerarchia e grafo offre quindi due prospettive complementari. La prima preserva l'organizzazione per domini e le responsabilità di ogni capacità. La seconda consente di combinare le Skills in base alle esigenze del task, anche quando appartengono a contesti diversi.

## Discovery e gestione del contesto

Organizzare il catalogo non risolve automaticamente il problema della selezione delle capacità adeguate. L'applicazione deve comunque identificare un punto di ingresso per la discovery, attraverso la navigazione tra domini, la ricerca testuale, la classificazione della richiesta o la selezione assistita dal modello stesso.

Ritengo importante separare questo processo in tre fasi. La discovery identifica le Skills potenzialmente rilevanti per la richiesta. La risoluzione determina quali capacità devono partecipare all'esecuzione, considerando le relative dipendenze e restrizioni. Il caricamento mette a disposizione del modello soltanto le istruzioni, i riferimenti e le risorse necessari per svolgere il task.

Questa separazione è rilevante perché individuare una Skill semanticamente correlata non significa necessariamente individuare tutte le capacità necessarie all'esecuzione. Una ricerca può identificare correttamente una Skill per l'analisi degli ordini, ma non recuperare la capacità di validazione delle scorte da cui essa dipende. Il problema non risiede nella rilevanza del risultato iniziale, ma nell'assenza di una risoluzione strutturale delle dipendenze.

Per questo motivo, non considero adeguato trattare la ricerca vettoriale come un requisito iniziale dell'architettura. I metadati, i riferimenti espliciti e le relazioni strutturate consentono già di implementare un meccanismo di discovery relativamente semplice. A seconda del catalogo, una combinazione di navigazione gerarchica, filtri e ricerca testuale può essere sufficiente. I meccanismi di recupero semantico possono essere introdotti quando l'ambiguità delle richieste o la diversità delle descrizioni ne giustificano l'utilizzo.

Queste strategie non si escludono a vicenda. La ricerca semantica può identificare le capacità candidate, mentre il grafo ne risolve le dipendenze e amplia l'insieme delle risorse necessarie all'esecuzione. L'importante è non confondere il recupero per similarità con la composizione delle capacità.

Esiste inoltre una questione fondamentale relativa alla gestione del contesto. Chiedere al modello, tramite un prompt, di ignorare le informazioni precedenti non significa rimuoverle dal contesto. Se la cronologia continua a essere inviata all'API, continua a far parte dell'input del modello e può consumare token.

Il controllo effettivo dipende dalla capacità dell'applicazione di decidere quali messaggi, istruzioni e configurazioni verranno inoltrati a ogni chiamata. Questo include la composizione del system prompt, dei messaggi di interazione e degli strumenti messi a disposizione. Il modello non deve necessariamente conoscere in anticipo l'intero catalogo. È l'applicazione a identificare le capacità rilevanti, risolverne le relazioni e preparare il contesto necessario per ogni esecuzione.

Questa responsabilità è particolarmente importante negli ambienti aziendali, nei quali richieste diverse possono richiedere conoscenze, strumenti e autorizzazioni completamente differenti. Il contesto deve essere costruito in funzione del task, e non accumulato indiscriminatamente nel corso delle interazioni.

## Il runtime come componente architetturale

Il runtime è il componente responsabile della trasformazione del catalogo in capacità effettivamente utilizzabili. Non deve essere considerato soltanto un meccanismo per comporre prompt, ma un livello di orchestrazione che gestisce la discovery, la risoluzione delle dipendenze, il caricamento delle risorse e il controllo dell'esecuzione.

È in questo componente che la struttura gerarchica e il grafo iniziano a produrre valore operativo. A partire da una richiesta, il runtime identifica le capacità candidate, ne verifica le relazioni, risolve le dipendenze necessarie e mette a disposizione dell'agente le istruzioni e gli strumenti pertinenti. Durante questo processo, deve anche gestire versioni incompatibili, riferimenti inesistenti e indisponibilità delle risorse.

Negli ambienti aziendali, questa responsabilità comprende anche la governance. La selezione di una Skill non deve concedere automaticamente l'accesso agli strumenti o ai dati che essa menziona. Le autorizzazioni devono essere verificate in modo indipendente, considerando l'identità dell'utente, l'applicazione, la finalità dell'operazione e le policy di accesso stabilite dall'organizzazione.

Questa separazione è fondamentale perché anche una Skill rappresenta una superficie di attacco. Le sue istruzioni possono guidare l'agente nella consultazione di informazioni interne, nell'utilizzo di strumenti o nell'esecuzione di script. Il fatto che una capacità sia disponibile nel catalogo non significa che sia affidabile o che qualsiasi utente possa utilizzarla.

Il ciclo di vita delle Skills deve contemplare provenienza, versionamento, revisione, validazione e pubblicazione. Le risorse eseguibili devono operare in ambienti controllati, con limiti di accesso ed esecuzione. Le modifiche devono essere tracciabili e l'organizzazione deve poter identificare quale versione di una Skill ha partecipato a una determinata operazione.

Ritengo inoltre importante stabilire livelli di affidabilità. Le capacità approvate dall'organizzazione e mantenute dai team responsabili dei domini non dovrebbero necessariamente ricevere lo stesso trattamento delle Skills sperimentali o provenienti da fonti esterne. Questa classificazione consente di applicare policy di pubblicazione e utilizzo adeguate al rischio di ciascuna capacità.

In un'implementazione con AWS Bedrock, ad esempio, sarebbe possibile sviluppare questo meccanismo utilizzando direttamente l'API Converse, attraverso chiamate come ConverseAsync o ConverseStreamAsync, senza necessariamente adottare il servizio Bedrock Agents. L'applicazione manterrebbe il catalogo, eseguirebbe la discovery, risolverebbe le dipendenze e comporrebbe dinamicamente i messaggi e gli strumenti messi a disposizione del modello.

In questo scenario, Bedrock fornirebbe l'infrastruttura di interazione con il modello, mentre l'applicazione manterrebbe il controllo sull'architettura delle capacità. La discovery, la composizione, la gestione del contesto e la governance continuerebbero a essere responsabilità del runtime sviluppato dall'organizzazione.

Questo approccio non è limitato a Bedrock. Lo stesso principio può essere implementato con altri provider di modelli e diversi meccanismi di archiviazione. La scelta tra l'utilizzo di servizi gestiti e lo sviluppo interno del runtime dipenderà dai requisiti di governance, integrazione, sicurezza, osservabilità e controllo operativo.

Il punto centrale è riconoscere che la complessità non scompare riducendo il numero di agenti. Si concentra invece in un'infrastruttura responsabile di individuare, comporre ed eseguire capacità on demand. Il runtime deve quindi essere trattato come un componente critico dell'architettura, con responsabilità e criteri di qualità chiaramente definiti.

## Cosa iniziano a indicare le ricerche recenti

La discussione sulla sostituzione degli agenti specializzati con le Skills è già presente in lavori di ricerca che analizzano problemi legati alla selezione, all'organizzazione e alla composizione delle capacità su larga scala. Sebbene presentino approcci e obiettivi differenti, questi studi aiutano a comprendere i limiti della proposta e offrono elementi per fondare l'architettura.

Il lavoro "[When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail](https://arxiv.org/abs/2601.04748)", di Xiaoxiao Li, indaga proprio quando un singolo agente dotato di Skills può sostituire un sistema multi-agente. La ricerca esplora la possibilità di rappresentare i comportamenti degli agenti specializzati come capacità selezionabili da un agente centrale.

Gli esperimenti indicano riduzioni nel consumo di token e nella latenza, mantenendo una precisione competitiva in determinati benchmark. Tuttavia, evidenziano anche una limitazione importante: la selezione delle Skills può perdere precisione quando il catalogo cresce e quando esistono capacità semanticamente simili. Questo dimostra che il problema non riguarda soltanto il numero di capacità disponibili, ma anche la difficoltà di distinguerle correttamente. L'organizzazione gerarchica emerge come una possibile strategia per mitigare questa limitazione.

Un altro lavoro rilevante è "[AgentSkillOS: Organizing, Orchestrating, and Benchmarking Agent Skills at Ecosystem Scale](https://arxiv.org/abs/2603.02176)", di Hao Li e collaboratori. La proposta organizza le Skills in un albero di capacità e utilizza pipeline basate su grafi aciclici diretti per orchestrare la loro esecuzione. Gli esperimenti analizzano cataloghi che variano da 200 a 200.000 Skills, indagando i vantaggi di un'organizzazione strutturata rispetto all'invocazione piatta.

La relazione con l'architettura presentata qui è diretta. L'organizzazione gerarchica facilita la navigazione e la discovery, mentre le dipendenze strutturate consentono di comporre capacità senza richiedere che siano tutte preventivamente disponibili nel contesto. Esiste, tuttavia, una differenza di enfasi: la mia proposta utilizza i domini di business come riferimento per la classificazione delle Skills, cercando di preservare i confini di responsabilità definiti dall'architettura aziendale.

L'articolo "[Graph-of-Skills: Dependency-Aware Structural Retrieval for Massive Agent Skills](https://aclanthology.org/2026.emnlp-main.2614/)", pubblicato a EMNLP 2026, affronta invece un problema complementare: individuare non soltanto le Skills semanticamente correlate al task, ma anche le relative dipendenze necessarie. La proposta costruisce un grafo di capacità e recupera un insieme limitato di Skills, considerando le relazioni strutturali e il budget di contesto.

Questo lavoro è particolarmente rilevante perché dimostra l'importanza di separare il recupero semantico dalla risoluzione delle dipendenze. Individuare una capacità pertinente non garantisce che sia stato recuperato l'insieme necessario all'esecuzione. Il grafo diventa così parte del meccanismo di discovery, e non soltanto una struttura di documentazione.

Infine, "[Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG](https://aclanthology.org/2026.findings-emnlp.172/)", pubblicato nei Findings di EMNLP 2026, esplora la trasformazione delle basi di conoscenza aziendali in directory gerarchiche di Skills. L'agente naviga progressivamente nella struttura, partendo da panoramiche generali fino ad arrivare ai documenti specifici. Il lavoro sottolinea inoltre che questa strategia non è universalmente superiore: le sue prestazioni dipendono dalla struttura e dalle caratteristiche del dataset.

È importante distinguere l'ambito e lo stadio di validazione di queste ricerche. Graph-of-Skills è stato pubblicato negli atti principali di EMNLP 2026, mentre Corpus2Skill è stato pubblicato nei Findings della stessa conferenza. I lavori di Xiaoxiao Li e AgentSkillOS sono disponibili come preprint su arXiv. Inoltre, i risultati sono ottenuti su benchmark e in specifiche condizioni sperimentali. Contribuiscono a fondare l'indagine, ma non dimostrano che la stessa architettura avrà prestazioni superiori in qualsiasi ambiente aziendale.

Ciò che considero particolarmente rilevante è la convergenza tra queste ricerche. Organizzazione gerarchica, discovery strutturata, risoluzione delle dipendenze e controllo del contesto iniziano a emergere come problemi centrali per le architetture basate su Skills. Sono proprio le dimensioni da considerare quando si passa da dimostrazioni con poche capacità ad applicazioni aziendali su scala più ampia.

## Quando abbiamo ancora bisogno di più agenti?

La proposta non consiste nell'eliminare gli agenti specializzati in tutti gli scenari. Esistono situazioni in cui la separazione continua a essere una decisione architetturale adeguata, soprattutto quando abbiamo bisogno di identità indipendenti, diversi livelli di autonomia, isolamento del contesto, autorizzazioni distinte, cicli di vita propri o esecuzione parallela.

La distinzione più importante riguarda la specializzazione della capacità e l'indipendenza dell'esecuzione. Se la differenza tra due componenti risiede essenzialmente nelle conoscenze o nelle procedure utilizzate, una Skill può essere sufficiente. Se esiste una reale necessità di autonomia, stato indipendente, isolamento o coordinamento di attività simultanee, un agente separato continua ad avere senso.

Esistono anche situazioni in cui la separazione è necessaria per ragioni di sicurezza e governance. Un agente responsabile di un'operazione finanziaria, ad esempio, può richiedere un contesto isolato, un'identità operativa propria e policy di autorizzazione differenti da quelle utilizzate da un agente di assistenza clienti. In questo caso, la separazione non deriva soltanto dalla specializzazione, ma da requisiti concreti di architettura e controllo.

Pertanto, la decisione di creare un altro agente dovrebbe derivare dalle caratteristiche dell'esecuzione, e non semplicemente dall'esistenza di una nuova specializzazione. Skills e agenti non sono alternative mutuamente esclusive. Un'architettura può utilizzare agenti con diversi livelli di autonomia, condividendo un catalogo comune di capacità.

## Come validare questa ipotesi

Nonostante gli indizi presentati dalle ricerche, considero questa architettura un'ipotesi ancora in fase di esplorazione. Prima di adottarla come standard, sarebbe necessario realizzare una proof of concept e confrontare diverse strategie di discovery ed esecuzione.

Una valutazione potrebbe prendere in considerazione quattro approcci: mettere a disposizione dell'agente tutte le Skills, utilizzare il recupero semantico per selezionare le capacità rilevanti, organizzare le Skills per domini e relazioni esplicite e, infine, utilizzare un'architettura multi-agente specializzata.

Il confronto dovrebbe considerare più del consumo di token o della latenza. È necessario valutare la precisione nella selezione delle capacità, il tasso di completamento dei task, la frequenza delle invocazioni non necessarie, la risoluzione delle dipendenze e la capacità di eseguire richieste che attraversano domini diversi.

Sarebbe inoltre importante valutare il comportamento con cataloghi in crescita e Skills con responsabilità semanticamente simili. Un'architettura che funziona bene con qualche decina di capacità può presentare problemi completamente diversi quando deve gestirne migliaia. La crescita del catalogo deve essere accompagnata da test che consentano di identificare non soltanto il costo del recupero, ma anche la qualità della composizione e la prevedibilità dell'esecuzione.

Negli ambienti aziendali, la valutazione deve inoltre considerare versionamento, tracciabilità, osservabilità, controllo degli accessi e complessità della manutenzione. Un'architettura che riduce il consumo di token, ma richiede un runtime eccessivamente complesso e difficile da governare, potrebbe rappresentare uno scambio poco vantaggioso.

L'ipotesi deve dimostrare non soltanto che è possibile eseguire task con meno agenti, ma che l'organizzazione per capacità produce un'architettura più semplice da evolvere, integrare e mantenere. Si tratta di una valutazione che deve considerare l'intero ciclo di vita della soluzione, dalla creazione di una Skill al suo utilizzo, monitoraggio ed eventuale dismissione.

## Un'architettura di capacità in costruzione

L'idea di sostituire parte dei micro-agenti con le Skills cambia il modo in cui possiamo concepire la specializzazione nei sistemi aziendali basati sull'IA. Invece di creare un agente per ogni dominio, possiamo esplorare un'architettura in cui gli agenti utilizzano capacità modulari, organizzate in base ai domini di business e collegate attraverso relazioni esplicite.

In questa prospettiva, i domini preservano l'organizzazione e le responsabilità del business; le Skills rappresentano capacità specializzate; il grafo ne stabilisce le relazioni e le dipendenze; le Tools forniscono operazioni e integrazioni; e il runtime controlla discovery, composizione, contesto, autorizzazione ed esecuzione.

I lavori recenti offrono evidenze interessanti a sostegno di questa direzione, ma mostrano anche che la selezione delle capacità, l'organizzazione di grandi cataloghi e la composizione delle dipendenze continuano a essere problemi rilevanti. Non esiste alcun motivo per presumere che un'architettura basata su Skills sarà automaticamente più efficiente in qualsiasi scenario. La sua adozione deve essere guidata da requisiti concreti e validata in condizioni vicine a quelle del suo utilizzo reale.

Forse il prossimo progresso nelle architetture basate su agenti non consisterà nel creare agenti sempre più specializzati, ma nel costruire infrastrutture capaci di distribuire la specializzazione on demand.

Non abbiamo necessariamente bisogno di un agente per ogni specializzazione. Abbiamo bisogno di un'architettura capace di individuare, comporre ed eseguire la specializzazione giusta, nel contesto giusto e con le autorizzazioni corrette.

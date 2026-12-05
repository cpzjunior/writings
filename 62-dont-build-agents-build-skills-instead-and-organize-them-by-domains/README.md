| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# Don't Build Agents, Build Skills Instead. And Organize Them by Domains.

_A proposed architecture for organizing, discovering, and composing Agent Skills in enterprise environments._

**Abstract**: My proposal is to change the way we think about specialization in agent-based architectures: instead of creating an agent for each specialty, we should treat Skills as units of procedural knowledge that can be discovered, combined, and used by agents as needed. For this to work in enterprise environments, I advocate organizing Skills by business domains and establishing explicit dependency and association relationships between them. This structure needs to be supported by a discovery and resolution mechanism capable of selecting relevant capabilities and loading them on demand, without overloading the model's context. We also need a runtime responsible for coordinating this composition, executing tools, and enforcing governance, permissions, and operational controls. The goal is not to eliminate agents, but to build an architecture in which specialization resides in Skills and orchestration intelligence makes it possible to find and compose the right capability, in the right context, under the correct permissions.

---

In December 2025, Barry Zhang and Mahesh Murag, from Anthropic, delivered the talk "[Don't Build Agents, Build Skills Instead](https://www.youtube.com/watch?v=CEvIs9y1uog)". The discussion has recently resurfaced on social media and caught my attention because it raises a question that I consider increasingly relevant to the architecture of AI-based systems: are we creating specialized agents to solve problems that could be addressed through simpler, reusable mechanisms?

My initial reaction to the proposal was skepticism. Making hundreds or thousands of Skills available to an agent seemed to introduce an obvious problem. How can we prevent so many capabilities from making it harder to discover the right skill, increasing token consumption, and making the context increasingly complex? After all, replacing dozens of agents with an extensive catalog of instructions does not necessarily simplify an architecture. Complexity may simply shift elsewhere.

Even so, I decided to examine the proposal more closely. Until then, my reasoning had followed a different direction. In a previous article, "[Beyond General-Purpose Agents: An Architecture Based on Micro-Agents](https://cpzjunior.substack.com/p/alem-dos-agentes-generalistas-uma)", I explored how to distribute responsibilities among specialized agents, each with its own knowledge, instructions, and tools. I was already familiar with the concept of Skills, but the perspective presented by Anthropic's engineers led me to reconsider how these capabilities could be organized and used within an architecture of this kind. The question became a different one: do we need different agents for each specialty, or can we maintain more general-purpose agents and delegate specialization to Skills, incorporated as the task requires?

This does not mean that multi-agent architectures have lost their relevance. It means that we need to distinguish knowledge specialization from execution independence. The existence of a specialty, by itself, does not justify creating another agent. This distinction changes how we think about modularization and opens the door to an architecture in which capabilities are independent, reusable, and organized according to business domains.

## Skills as a Unit of Specialization

A Skill represents a reusable capability that brings together the instructions, knowledge, procedures, and supporting resources required to perform a specific activity. It describes how a task should be carried out, what information needs to be considered, which tools can be used, and what conditions must be observed during execution.

In an e-commerce environment, for example, we could have Skills for order analysis, inventory validation, shipping cost calculation, payment reconciliation, and suspicious order detection. Each capability could be developed, versioned, and evolved independently, without requiring the creation of a dedicated agent.

This separation makes it possible to distinguish three elements that frequently end up mixed together in agent architectures. The agent is responsible for reasoning, interaction, and task coordination. The Skill concentrates the procedural knowledge required to perform a specialized activity. Tools provide executable operations and integrations with external systems. An inventory lookup tool, for example, can be used by different Skills without belonging exclusively to any of them.

A Skill, therefore, is not simply a smaller agent or a collection of grouped tools. It does not need to have its own identity, independent state, or autonomy to make decisions. Its role is to provide the agent with the specialization required to carry out a particular activity. This distinction is important because it allows capabilities to be reused without replicating execution and coordination structures.

Another relevant aspect of Anthropic's proposal is progressive loading, known as progressive disclosure. Instead of making all the content of every Skill available in advance, the agent initially receives basic information to identify potentially relevant capabilities. Full instructions and supporting resources are loaded only when needed. This reduces the amount of information present in the context and makes it possible to work with larger catalogs without turning every model call into a presentation of all available capabilities.

However, progressive loading solves only part of the problem. When we move beyond a few dozen Skills and start thinking in terms of hundreds or thousands, we need to establish a structure that allows us to classify them, discover their relationships, and compose suitable sets for each request. This is where catalog organization becomes an architectural decision.

## Domains as an Organizational Structure

My proposal is to organize Skills around business domains, using concepts from Domain-Driven Design (DDD). The intention is to preserve the context to which each capability belongs, preventing knowledge and procedures from different parts of the organization from being grouped into generic structures without clearly defined responsibilities.

In an e-commerce application, we could have domains such as Operations, Logistics, Finance, and Customer Relations. Within Operations, for example, there would be the Order Management subdomain, bringing together capabilities related to order analysis, validation, and processing. This structure could extend to as many levels as necessary to adequately represent the organization's business structure.

It is important, however, not to confuse this hierarchy with the context boundaries defined by DDD. A directory tree can represent a functional classification, but it does not necessarily correspond to the application's Bounded Contexts. Context boundaries determine where a domain model has its own meaning and responsibilities. Skill organization should respect these boundaries without preventing capabilities from being consumed by other contexts.

A shipping cost calculation Skill, for example, belongs to the Logistics context but can be used during order processing in Operations. This does not mean that the two contexts should share their domain models or that the calculation capability needs to be replicated. It simply means that there is a relationship between distinct responsibilities, which needs to be represented without introducing unnecessary coupling.

The hierarchy organizes the catalog, but it should not determine how capabilities relate to one another during execution. To represent these connections, I propose combining the hierarchical structure with a relationship graph, using an approach similar to the one Obsidian uses to connect documents through references.

## Relationships and Capability Composition

Each Skill can declare in its metadata the relationships it maintains with other capabilities. These relationships need to distinguish dependencies required for execution from associations that merely expand discovery possibilities.

Dependencies represent capabilities that must participate in a particular execution for the task to be completed properly. Associated Skills, on the other hand, represent functionally or semantically related capabilities that may be relevant depending on the context but do not need to be loaded automatically.

Consider an order analysis Skill. To perform certain checks, it may depend on inventory validation and shipping cost calculation. At the same time, it may be related to cost analysis and suspicious order detection. The former represent execution dependencies; the latter expand the set of possibilities that the runtime can consider during discovery.

This distinction prevents every relationship between capabilities from being interpreted as a loading requirement. A related Skill does not need to participate in every execution, just as a dependency does not need to be reciprocal. The graph represents directed relationships and can span different domains without requiring changes to the organizational hierarchy.

Relationships can be declared directly in the Skill metadata:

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

The application can interpret these references and build the graph in memory, without initially requiring a specialized database. The Skills themselves serve as units of documentation and relationship declarations, allowing the catalog to be versioned and managed alongside the rest of the code, for example, using Git.

As the model evolves, it may be useful to distinguish other types of relationships. A reference to a document repository, for example, does not necessarily represent an execution dependency. A Skill may need to consult information from another area without needing to invoke a second Skill. Similarly, a dependency may be mandatory in one workflow and conditional in another.

This differentiation prevents the graph from becoming a generic representation of every possible type of relationship. The clearer the semantics declared in the metadata, the more predictable the composition performed by the runtime will be.

Transitive dependencies must also be considered. If one Skill depends on another, which in turn depends on a third, the runtime needs to resolve the entire chain before making the resources required for execution available. This process requires reference validation, cycle detection, version compatibility checks, and handling of unavailable dependencies. Composition cannot rely solely on reading immediately declared relationships.

The combination of hierarchy and graph thus offers two complementary perspectives. The first preserves domain-based organization and the responsibility of each capability. The second allows Skills to be combined according to task requirements, even when they belong to different contexts.

## Discovery and Context Management

Organizing the catalog does not automatically solve the problem of selecting the appropriate capabilities. The application still needs to identify an entry point for discovery, whether through domain navigation, text search, request classification, or model-assisted selection.

I consider it important to separate this process into three stages. Discovery identifies the Skills potentially relevant to the request. Resolution determines which capabilities need to participate in execution, taking their dependencies and constraints into account. Loading makes available to the model only the instructions, references, and resources required to perform the task.

This separation matters because finding a semantically related Skill does not necessarily mean finding all the capabilities required for execution. A search may correctly identify an order analysis Skill but fail to retrieve the inventory validation capability on which it depends. The problem is not the relevance of the initial result, but the absence of structural dependency resolution.

For this reason, I do not consider vector search a suitable initial architectural requirement. Metadata, explicit references, and structured relationships already make it possible to implement a relatively simple discovery mechanism. Depending on the catalog, a combination of hierarchical navigation, filters, and text search may be sufficient. Semantic retrieval mechanisms can be incorporated when request ambiguity or the diversity of descriptions justifies their use.

These strategies are not mutually exclusive. Semantic search can identify candidate capabilities, while the graph resolves their dependencies and expands the set of resources required for execution. The important thing is not to confuse similarity-based retrieval with capability composition.

There is also a fundamental issue concerning context management. Asking the model, through a prompt, to ignore previous information does not mean removing that information from the context. If the history continues to be sent to the API, it remains part of the model's input and can consume tokens.

Effective control depends on the application deciding which messages, instructions, and configurations will be forwarded with each call. This includes assembling the system prompt, interaction messages, and available tools. The model does not need to know the entire catalog in advance. The application identifies the relevant capabilities, resolves their relationships, and prepares the context required for each execution.

This responsibility is particularly important in enterprise environments, where different requests may require completely different knowledge, tools, and permissions. Context should be constructed according to the task, rather than accumulated indiscriminately throughout interactions.

## The Runtime as an Architectural Component

The runtime is the component responsible for turning the catalog into capabilities that can actually be used. It should not be treated merely as a prompt assembly mechanism, but as an orchestration layer that performs discovery, dependency resolution, resource loading, and execution control.

This is where the hierarchical structure and graph begin to deliver operational value. Given a request, the runtime identifies candidate capabilities, checks their relationships, resolves the required dependencies, and makes the relevant instructions and tools available to the agent. During this process, it must also handle incompatible versions, nonexistent references, and failures in resource availability.

In enterprise environments, this responsibility also involves governance. Selecting a Skill should not automatically grant access to the tools or data it mentions. Permissions must be checked independently, taking into account the user's identity, the application, the purpose of the operation, and the access policies established by the organization.

This separation is fundamental because a Skill also represents an attack surface. Its instructions may guide the agent to query internal information, use tools, or execute scripts. The fact that a capability is available in the catalog does not mean it is trustworthy or that any user can use it.

The Skill lifecycle needs to include provenance, versioning, review, validation, and publication. Executable resources should operate in controlled environments, with access and execution limits. Changes must be traceable, and the organization must be able to identify which version of a Skill participated in a given operation.

I also consider it important to establish trust levels. Capabilities approved by the organization and maintained by teams responsible for their respective domains should not necessarily receive the same treatment as experimental Skills or those originating from external sources. This classification makes it possible to apply publication and usage policies appropriate to the risk associated with each capability.

In an implementation using AWS Bedrock, for example, it would be possible to develop this mechanism using the Converse API directly, through calls such as ConverseAsync or ConverseStreamAsync, without necessarily adopting the Bedrock Agents service. The application would maintain the catalog, perform discovery, resolve dependencies, and dynamically assemble the messages and tools made available to the model.

In this scenario, Bedrock would provide the infrastructure for interacting with the model, while the application would retain control over the capability architecture. Discovery, composition, context management, and governance would remain the responsibilities of the runtime developed by the organization.

This approach is not limited to Bedrock. The same principle can be implemented with other model providers and different storage mechanisms. The choice between using managed services or developing the runtime internally will depend on governance, integration, security, observability, and operational control requirements.

The central point is to recognize that complexity does not disappear when the number of agents is reduced. Instead, it becomes concentrated in infrastructure responsible for discovering, composing, and executing capabilities on demand. The runtime must therefore be treated as a critical architectural component, with clearly defined responsibilities and quality criteria.

## What Recent Research Is Beginning to Indicate

The discussion about replacing specialized agents with Skills is already appearing in research papers investigating problems related to the selection, organization, and composition of capabilities at scale. Although they present different approaches and objectives, these studies help us understand the limits of the proposal and provide elements to support the architecture.

The paper "[When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail](https://arxiv.org/abs/2601.04748)", by Xiaoxiao Li, investigates precisely when a single agent equipped with Skills can replace a multi-agent system. The research explores the possibility of representing the behaviors of specialized agents as capabilities selectable by a central agent.

The experiments indicate reductions in token consumption and latency while maintaining competitive accuracy on certain benchmarks. However, they also point to an important limitation: Skill selection may become less accurate as the catalog grows and when semantically similar capabilities exist. This demonstrates that the problem is not simply the number of available capabilities, but also the difficulty of distinguishing them correctly. Hierarchical organization emerges as a possible strategy for mitigating this limitation.

Another relevant paper is "[AgentSkillOS: Organizing, Orchestrating, and Benchmarking Agent Skills at Ecosystem Scale](https://arxiv.org/abs/2603.02176)", by Hao Li and collaborators. The proposal organizes Skills into a capability tree and uses pipelines based on directed acyclic graphs to orchestrate their execution. The experiments explore catalogs ranging from 200 to 200,000 Skills, investigating the benefits of structured organization compared with flat invocation.

The connection to the architecture presented here is direct. Hierarchical organization facilitates navigation and discovery, while structured dependencies make it possible to compose capabilities without requiring them all to be available in the context beforehand. There is, however, a difference in emphasis: my proposal uses business domains as the reference for Skill classification, seeking to preserve the responsibility boundaries defined by enterprise architecture.

The paper "[Graph-of-Skills: Dependency-Aware Structural Retrieval for Massive Agent Skills](https://aclanthology.org/2026.emnlp-main.2614/)", published at EMNLP 2026, addresses a complementary problem: finding not only the Skills semantically related to a task, but also their required dependencies. The proposal builds a capability graph and retrieves a limited set of Skills, taking structural relationships and context budgets into account.

This work is particularly relevant because it demonstrates the importance of separating semantic retrieval from dependency resolution. Finding a relevant capability does not guarantee that the set required for execution has been retrieved. The graph becomes part of the discovery mechanism, rather than merely a documentation structure.

Finally, "[Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG](https://aclanthology.org/2026.findings-emnlp.172/)", published in Findings of EMNLP 2026, explores the transformation of enterprise knowledge bases into hierarchical Skill directories. The agent progressively navigates the structure, moving from overviews to specific documents. The paper also points out that this strategy is not universally superior: its performance depends on the structure and characteristics of the dataset.

It is important to distinguish the scope and validation stage of these studies. Graph-of-Skills was published in the main proceedings of EMNLP 2026, while Corpus2Skill was published in the Findings of the same conference. The papers by Xiaoxiao Li and AgentSkillOS are available as preprints on arXiv. Furthermore, the results are obtained on specific benchmarks and under specific experimental conditions. They help support further investigation, but do not prove that the same architecture will deliver better performance in every enterprise environment.

What I find particularly relevant is the convergence among these investigations. Hierarchical organization, structured discovery, dependency resolution, and context control are beginning to emerge as central problems for Skills-based architectures. These are precisely the dimensions that need to be considered when moving beyond demonstrations with a few capabilities and thinking about larger-scale enterprise applications.

## When Do We Still Need Multiple Agents?

The proposal is not to eliminate specialized agents in every scenario. There are situations in which separation remains an appropriate architectural decision, especially when we need independent identities, different levels of autonomy, context isolation, distinct permissions, independent lifecycles, or parallel execution.

The most important distinction is between capability specialization and execution independence. If the difference between two components essentially lies in the knowledge or procedures they use, a Skill may be sufficient. If there is a genuine need for autonomy, independent state, isolation, or coordination of simultaneous activities, a separate agent still makes sense.

There are also situations in which separation is necessary for security and governance reasons. An agent responsible for a financial operation, for example, may require an isolated context, its own operational identity, and authorization policies different from those used by a customer service agent. In this case, separation does not stem solely from specialization, but from concrete architectural and control requirements.

Therefore, the decision to create another agent should stem from the characteristics of the execution, not simply from the existence of a new specialty. Skills and agents are not mutually exclusive alternatives. An architecture can use agents with different levels of autonomy while sharing a common capability catalog.

## How to Validate This Hypothesis

Despite the evidence presented by the research, I consider this architecture a hypothesis under exploration. Before adopting it as a standard, it would be necessary to build a proof of concept and compare different discovery and execution strategies.

An evaluation could consider four approaches: making all Skills available to the agent, using semantic retrieval to select relevant capabilities, organizing Skills by domains and explicit relationships, and finally using a specialized multi-agent architecture.

The comparison should consider more than token consumption or latency. It is necessary to evaluate capability selection accuracy, task completion rates, the frequency of unnecessary invocations, dependency resolution, and the ability to execute requests that span different domains.

It would also be important to evaluate behavior with growing catalogs and Skills with semantically similar responsibilities. An architecture that works well with a few dozen capabilities may present completely different problems when it needs to handle thousands. Catalog growth should be accompanied by tests that make it possible to identify not only retrieval costs, but also composition quality and execution predictability.

In enterprise environments, the evaluation must also consider versioning, traceability, observability, access control, and maintenance complexity. An architecture that reduces token consumption but requires an excessively complex runtime that is difficult to govern may represent an unfavorable trade-off.

The hypothesis needs to demonstrate not only that tasks can be executed with fewer agents, but also that organizing capabilities produces an architecture that is easier to evolve, integrate, and maintain. This evaluation needs to consider the solution's entire lifecycle, from the creation of a Skill to its use, monitoring, and eventual deprecation.

## A Capability Architecture Under Construction

The idea of replacing some micro-agents with Skills changes the way we can think about specialization in enterprise AI systems. Instead of creating an agent for each domain, we can explore an architecture in which agents use modular capabilities, organized according to business domains and connected through explicit relationships.

In this view, domains preserve the organization's structure and business responsibilities; Skills represent specialized capabilities; the graph establishes their relationships and dependencies; Tools provide operations and integrations; and the runtime controls discovery, composition, context, authorization, and execution.

Recent studies offer interesting evidence in support of this direction, but they also show that capability selection, the organization of large catalogs, and dependency composition remain relevant problems. There is no reason to assume that a Skills-based architecture will automatically be more efficient in every scenario. Its adoption needs to be driven by concrete requirements and validated under conditions close to those of its actual use.

Perhaps the next advancement in agent architectures will not come from creating increasingly specialized agents, but from building infrastructures capable of distributing specialization on demand.

We do not necessarily need an agent for every specialty. We need an architecture capable of finding, composing, and executing the right specialty, in the right context, under the correct permissions.

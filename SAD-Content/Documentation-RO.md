## Purpose and Scope of the SAD
The Software Architecture Document (SAD) for the Virtual ER application serves as the central resource for capturing and communicating the high-level design and architectural decisions of the system. Its purpose is to document the decisions that shape the overall structure, behavior, and operation of the Virtual ER. These decisions are considered architectural when they have a significant impact on the system’s ability to meet its functional and non-functional requirements, such as scalability, fault tolerance, and security. By documenting these critical aspects, the SAD ensures that the foundational design choices are well-understood and preserved for future reference.

The document also distinguishes between architectural and non-architectural decisions. Architectural decisions involve the system's fundamental structure, such as module definitions, component interactions, and resource allocation strategies. Non-architectural decisions, such as UI design or specific implementation details, are not included here but are documented separately. This separation ensures clarity and focus on the system’s architecture. Additionally, the SAD facilitates effective communication among team members and stakeholders, ensuring a shared understanding of the system’s design. It serves as a guide for developers, architects, and maintainers, providing a solid framework for decision-making throughout the system's lifecycle.


## How the SAD Is Organized
The SAD is structured into several major sections, each designed to address a specific aspect of the system’s architecture and provide a logical flow of information.

The first section, Documentation Roadmap and Overview, introduces the document’s purpose and scope, outlining its relevance to different stakeholders. This section acts as an entry point for readers seeking a high-level understanding or those looking to navigate specific parts of the document.

The second section, Architecture Background, provides context for the design by detailing the system’s goals, constraints, and quality attributes. It explains the motivations behind the chosen architectural approach and how it aligns with the Virtual ER’s requirements.

The Views section presents the system’s architecture from three perspectives:

- Module Views describe the static structure of the system, detailing core modules, their responsibilities, and relationships.
- Component and Connector (C&C) Views focus on runtime interactions, communication patterns, and dependencies between components.
- Allocation Views map software elements to physical resources like servers, databases, and networks, illustrating how the system operates within its infrastructure.
The Mapping Between Views section integrates these perspectives by demonstrating their interdependencies and how they collectively support the system’s overall design.

The Referenced Materials section lists additional resources, such as technical documents and diagrams, that were used to inform architectural decisions, allowing readers to explore supporting content in more depth.

Finally, the Glossary and Acronym section defines technical terms and abbreviations to ensure accessibility for all stakeholders, regardless of their technical expertise. This section is particularly helpful for readers unfamiliar with domain-specific terminology.

By organizing the SAD into these sections, the document ensures that all relevant information is easily accessible and comprehensible, supporting both quick navigation and in-depth exploration.
# Comprehensive Q&A: SDLC, Business Analysis, System Design & Software Architecture

---

## PART 1: SOFTWARE DEVELOPMENT LIFECYCLE (SDLC)

---

### 1. What are the common phases of the Software Development Lifecycle (SDLC)?

The SDLC typically consists of the following phases:

1. **Planning** – Define project scope, feasibility, resources, schedule, and budget.
2. **Requirements Analysis** – Gather, analyze, and document stakeholder and system requirements.
3. **System Design** – Translate requirements into system architecture, data models, interfaces, and component specifications.
4. **Implementation (Coding)** – Developers write source code according to the design.
5. **Testing & Integration** – Verify that the system meets requirements and that components work together correctly.
6. **Deployment** – Release the system to production or end users.
7. **Maintenance & Support** – Fix defects, optimize performance, and evolve the system over time.

Some models add sub-phases such as Feasibility Study (within Planning) or separate User Acceptance Testing from system testing. The exact number and naming of phases varies by methodology (Waterfall, Spiral, Agile, etc.).

---

### 2. Which activities in SDLC are referred to as umbrella activities, and what is their purpose?

**Umbrella activities** (also called framework activities or supporting activities) are tasks that span the entire software development process rather than belonging to a single phase. They provide continuous oversight, coordination, and quality assurance throughout all phases.

Common umbrella activities include:

- **Project Tracking & Control** – Monitoring progress, schedule, and budget against the plan.
- **Risk Management** – Identifying, assessing, and mitigating project risks continuously.
- **Software Quality Assurance (SQA)** – Defining and enforcing processes and standards to ensure product quality.
- **Configuration Management (SCM)** – Controlling changes to artifacts (code, documents, models) and managing versions.
- **Technical Reviews** – Formal or informal reviews of requirements, design, code, and tests to detect defects early.
- **Measurement & Metrics** – Collecting data on process and product to improve decision-making.
- **Documentation** – Creating and maintaining project and product documentation throughout all phases.
- **Reusability Management** – Identifying and managing reusable components, patterns, and knowledge.

**Purpose:** Umbrella activities ensure that work done in each phase is controlled, documented, and aligned with project goals. They prevent problems from accumulating undetected and provide the management infrastructure needed to deliver quality software on time and within budget.

---

### 3. What is a software development methodology, and how do common methodologies differ from each other?

A **software development methodology** is a structured framework that prescribes how to plan, manage, and execute the development of a software system. It defines the sequence of activities, the roles of participants, the artifacts (documents, models, code) to be produced, and the criteria for moving from one phase to the next.

**How common methodologies differ:**

| Dimension | Waterfall | Spiral | RAD | Agile |
|---|---|---|---|---|
| Structure | Strictly sequential | Iterative with risk focus | Rapid, parallel tracks | Iterative, incremental |
| Requirements | Fixed upfront | Evolve through iterations | Prototype-driven | Continuously refined |
| Flexibility | Very low | Moderate | Moderate | Very high |
| Customer involvement | Low (mostly at start/end) | Periodic | High | Continuous |
| Documentation | Extensive, formal | Formal | Lean | Minimal necessary |
| Risk handling | Reactive | Proactive (each spiral) | Time-boxing | Backlog refinement |
| Delivery | Single release at end | At each spiral cycle | Phased modules | Frequent short sprints |
| Best for | Stable, well-understood requirements | Large, high-risk projects | Business apps with clear scope | Uncertain, changing requirements |

---

### 4. How is SDLC defined, and what key problems in software development does it aim to address?

**Definition:** The SDLC is a structured process that guides the planning, creation, testing, and delivery of information systems and software products. It provides a systematic approach to producing high-quality software that meets customer expectations, is delivered on time, and remains within cost estimates.

**Key problems it aims to address:**

- **Scope creep** – Uncontrolled growth of project scope without adjustments to time or cost.
- **Poor quality** – Defects and errors that arise from lack of structured testing and reviews.
- **Missed deadlines** – Insufficient planning and progress monitoring.
- **Cost overruns** – Underestimation of effort or inefficient use of resources.
- **Communication failures** – Misalignment between stakeholders, analysts, developers, and testers.
- **Lack of documentation** – Inability to maintain or evolve a system whose development decisions were never recorded.
- **Inadequate requirement definition** – Building the wrong product because requirements were not properly elicited.
- **Integration problems** – Components that don't work together because no integration strategy was planned.

---

### 5. What are the main goals of SDLC from technical and business perspectives?

**Technical goals:**
- Deliver software that correctly implements specified requirements.
- Achieve maintainability, scalability, reliability, and performance.
- Ensure code quality through consistent standards, testing, and reviews.
- Enable traceability from requirements through design to implementation.
- Reduce technical debt through disciplined engineering practices.

**Business goals:**
- Deliver value to stakeholders and end users within agreed timelines.
- Control and predict project costs and resource usage.
- Align software capabilities with business strategy and objectives.
- Minimize risk of project failure or costly rework.
- Provide a basis for planning future enhancements and releases.
- Ensure regulatory compliance where applicable.

---

### 6. What is meant by gradual refinement in SDLC, and how can later phases influence earlier ones?

**Gradual refinement** means that software is developed and understood in increasing levels of detail as the project progresses. Early phases work with high-level, abstract representations (e.g., business goals, system concepts), while later phases produce detailed, concrete artifacts (e.g., detailed design, code).

**How later phases influence earlier ones:** Although the SDLC is often depicted as sequential, in practice later phases frequently reveal issues that require revisiting earlier ones:

- During **Design**, architects may discover that certain requirements are technically infeasible or contradictory, requiring **Requirements** to be revised.
- During **Implementation**, developers may uncover gaps or ambiguities in the design, feeding back into the **Design** phase.
- During **Testing**, defects may indicate design flaws or missed requirements, triggering changes in **Design** or even **Analysis**.
- During **Deployment** or **Maintenance**, user feedback may expose requirements that were never captured, restarting the requirements cycle.

This feedback-loop characteristic is explicitly modeled in iterative and spiral methodologies, and it's why many modern approaches treat SDLC phases as overlapping or concurrent rather than strictly sequential.

---

### 7. What does a software development process formally define in terms of activities, artifacts, roles, and control?

A formally defined software development process specifies:

- **Activities** – The specific tasks to be performed (e.g., requirements elicitation, architecture design, unit testing) and their sequence or dependencies.
- **Artifacts** – The inputs and outputs of each activity: documents (requirements specs, design documents), models (UML diagrams), code, test plans, test reports, release packages.
- **Roles** – The people or teams responsible for each activity: project manager, business analyst, architect, developer, tester, stakeholder, etc.
- **Entry and exit criteria** – Conditions that must be met before starting an activity and before declaring it complete.
- **Control mechanisms** – Reviews, audits, approvals, change control boards, and quality gates that govern the process and ensure conformance.
- **Standards and guidelines** – Coding standards, documentation templates, tool usage policies.
- **Metrics and measurements** – What to measure to assess process performance and product quality.

---

### 8. Which factors influence the choice of a solution development approach in a project context?

The choice of development approach is influenced by:

- **Clarity of requirements** – Well-understood, stable requirements favor structured approaches; unclear or evolving requirements favor iterative or Agile.
- **Project size and complexity** – Large, complex projects may require disciplined, structured approaches with extensive documentation.
- **Risk level** – High-risk projects benefit from risk-driven models like Spiral.
- **Team size and distribution** – Large or distributed teams need more formal processes; small co-located teams can use lighter Agile practices.
- **Organizational culture and maturity** – An organization's familiarity and comfort with a given methodology affects adoption success.
- **Stakeholder availability** – Agile requires continuous stakeholder engagement; if stakeholders are rarely available, a more upfront requirements approach is needed.
- **Time-to-market pressure** – RAD or Agile suit situations demanding rapid delivery.
- **Regulatory constraints** – Safety-critical or regulated industries (aerospace, healthcare) often mandate formal, documented processes.
- **Technology novelty** – Exploratory or innovative projects benefit from iterative approaches that allow learning and adaptation.
- **Budget and resource constraints** – Available tools, skills, and budget shape what is feasible.

---

### 9. What are the defining characteristics of structured (sequential) development methodologies?

Structured (sequential) methodologies, exemplified by the Waterfall model, are characterized by:

- **Linear progression** – Phases are executed one after another; each phase must be completed before the next begins.
- **Comprehensive upfront documentation** – Requirements and design are fully documented before development starts.
- **Formal phase gates** – Completion of each phase is verified through reviews, sign-offs, or audits before proceeding.
- **Fixed scope** – Requirements are locked early, and changes are controlled through formal change management.
- **Clear deliverables** – Each phase produces a defined set of artifacts that serve as inputs to the next phase.
- **Limited customer involvement** – Customers are engaged primarily at requirements gathering and final acceptance testing.
- **Late integration and testing** – The system is integrated and fully tested only after development is complete.
- **Strong planning emphasis** – Detailed project plans, schedules, and resource allocations are produced upfront.

**Strengths:** Predictability, clear milestones, works well for stable, well-understood requirements.
**Weaknesses:** Inflexible to change, defects discovered late are costly, customer sees the product very late.

---

### 10. How does the V-Model relate development phases to testing activities?

The **V-Model** is an extension of the Waterfall model that makes the correspondence between development phases and testing phases explicit. The left side of the "V" represents development (decomposition and definition), and the right side represents testing (integration and verification):

```
Requirements Analysis  ←────────────────→  Acceptance Testing
   System Design        ←──────────────→   System Testing
    Architecture         ←────────────→    Integration Testing
     Module Design        ←──────────→     Unit Testing
                            Coding
```

Each development phase has a corresponding testing phase:
- **Requirements Analysis** → **Acceptance Testing** (validates that the system meets business requirements)
- **System Design** → **System Testing** (verifies that the complete system functions correctly)
- **Architectural/High-Level Design** → **Integration Testing** (checks that modules work together)
- **Module/Detailed Design** → **Unit Testing** (verifies individual components)

The test plans for each level are developed during the corresponding development phase on the left side, even though testing is executed later on the right side. This approach ensures early test planning and traceability between specifications and tests.

---

### 11. What is the Spiral development model, and how does it address risk and uncertainty?

The **Spiral Model** (proposed by Barry Boehm) is an iterative, risk-driven process that combines elements of Waterfall and prototyping. Each cycle (spiral) passes through four quadrants:

1. **Determine objectives** – Define goals, alternatives, and constraints for the current cycle.
2. **Identify and resolve risks** – Analyze risks associated with chosen alternatives; build prototypes or conduct experiments to reduce uncertainty.
3. **Develop and test** – Implement and verify the product increment for this cycle.
4. **Plan the next iteration** – Review results and plan the next spiral.

**How it addresses risk and uncertainty:**
- Risk assessment is a mandatory activity in every cycle, not an afterthought.
- Prototyping and proof-of-concept work are used to resolve uncertainty before committing to full development.
- The team explicitly prioritizes the highest-risk elements in early spirals, ensuring that fatal problems are discovered and addressed before too much investment has been made.
- The number of spirals is not fixed; the project continues iterating until the product meets requirements and risks are acceptably low.
- Decisions to continue, stop, or change direction are made at each cycle's review, giving management control over an inherently uncertain process.

---

### 12. How do RAD-based methodologies differ from structured methodologies in terms of speed and user involvement?

**RAD (Rapid Application Development)** methodologies prioritize speed of delivery and high user involvement:

| Dimension | Structured (Waterfall) | RAD |
|---|---|---|
| **Speed** | Slow; each phase must be fully completed | Fast; uses time-boxing, parallel development, reuse, and prototyping |
| **User involvement** | Primarily at beginning and end | Continuous throughout the process |
| **Requirements** | Fully defined upfront | Discovered iteratively through prototyping |
| **Documentation** | Extensive, formal | Lean; working prototypes replace detailed specs |
| **Testing** | Late, separate phase | Ongoing as prototypes are reviewed |
| **Flexibility** | Very low | High within each time-box |
| **Tools** | General | Relies heavily on CASE tools, code generators, reusable components |
| **Team structure** | Large, specialized | Small, empowered, cross-functional teams |

RAD achieves speed by shortening the feedback cycle — users see and interact with working software quickly, which reduces the risk of building the wrong system. The trade-off is that RAD can struggle with very large systems or systems requiring tight control over security and performance.

---

### 13. How do Agile methodologies differ from structured methodologies with respect to requirements, documentation, and delivery?

| Dimension | Structured (e.g., Waterfall) | Agile (e.g., Scrum, XP) |
|---|---|---|
| **Requirements** | Fixed upfront; changes go through formal change control | Continuously refined; captured as user stories in a backlog; expected to change |
| **Documentation** | Comprehensive; documents serve as the primary artifact | Minimal; working software is the primary measure of progress; documentation created only when it adds value |
| **Delivery** | Single large release at project end | Frequent incremental releases (sprints/iterations), delivering working software every 1–4 weeks |
| **Customer role** | Limited; consulted at start and end | Continuous; product owner participates daily in prioritization and review |
| **Change management** | Formal change request process | Embraced; changes can be incorporated at any sprint boundary |
| **Planning** | Detailed long-term plan upfront | Short-term planning (sprint) within a longer-term vision; adapts as knowledge grows |
| **Team structure** | Hierarchical, specialized roles | Self-organizing, cross-functional teams |
| **Risk management** | Front-loaded reviews and gates | Continuous delivery and review reduces risk of late discovery |

The Agile Manifesto explicitly values *individuals and interactions* over processes, *working software* over comprehensive documentation, *customer collaboration* over contract negotiation, and *responding to change* over following a plan.

---

## PART 2: SYSTEMS THINKING & PROBLEM-SOLVING

---

### 14. What are the main elements of the analytical system entity construct?

The analytical system entity construct describes how a system is understood in analytical terms. Its main elements include:

- **Boundary** – What is inside the system versus what is in its environment.
- **Inputs** – Resources, information, or energy that enter the system from its environment.
- **Outputs** – Products, services, or information that the system delivers to its environment.
- **Processes/Functions** – The transformations and activities that convert inputs to outputs.
- **Components/Subsystems** – The parts or modules that together form the whole system.
- **Relationships/Interactions** – How components interact with each other and with the environment.
- **Control/Feedback mechanisms** – Mechanisms that regulate behavior and maintain the system within desired performance bounds.
- **Environment/Context** – The external entities and conditions that interact with the system but are outside its boundary.
- **Purpose/Goal** – The reason the system exists; what it is designed to accomplish.
- **Emergent properties** – Behaviors or qualities that arise from the system as a whole but are not present in any individual component.

---

### 15. What are the fundamental system principles?

The fundamental system principles include:

- **Holism** – The system must be understood as a whole; the behavior of the system cannot be fully explained by analyzing its parts in isolation.
- **Emergence** – Systems exhibit properties and behaviors that emerge from the interaction of their components and could not be predicted from the components alone.
- **Hierarchy** – Systems are nested; a system is composed of subsystems and is itself a part of a larger supersystem.
- **Communication** – Components of a system exchange information or signals, and this communication defines their relationships.
- **Control** – Systems have mechanisms for self-regulation and feedback to maintain stability or pursue goals.
- **Purpose** – Every purposeful system exists to achieve specific goals or provide specific value.
- **Boundary** – A system has a definable boundary that separates it from its environment.
- **Equifinality** – In open systems, the same end state can be reached from different initial conditions and through different paths.

---

### 16. What are the main system principles?

Expanding on the fundamentals, the main system principles are:

1. **System boundary** – Distinguishes the system from its environment.
2. **Decomposition** – Complex systems can be broken into manageable subsystems.
3. **Abstraction** – Focusing on essential characteristics while ignoring irrelevant details.
4. **Coupling and cohesion** – Components should be loosely coupled to each other but highly cohesive internally.
5. **Feedback** – Output of the system feeds back as input to regulate behavior.
6. **Stability and adaptability** – Systems must be stable enough to function and adaptable enough to survive change.
7. **Complexity management** – Mechanisms (modularization, interfaces, standards) to make complexity manageable.
8. **Traceability** – Ability to trace relationships between requirements, design decisions, components, and tests.
9. **Interoperability** – Systems must be able to interact with other systems in their environment.

---

### 17. How should a problem statement be formulated?

A well-formulated problem statement should:

1. **Identify the problem clearly** – Describe what is wrong or what gap exists (not a solution).
2. **Identify affected stakeholders** – Who is experiencing the problem.
3. **Describe the impact** – What the consequences of the problem are (business, technical, human).
4. **Define the scope** – The context or domain in which the problem exists.
5. **Avoid prescribing a solution** – A problem statement should describe the *what* and *why*, not the *how*.
6. **Be specific and measurable** – Where possible, quantify the problem (e.g., "delays of more than 3 days occur in 40% of cases").

**Template:** "The problem of [describe the problem] affects [stakeholders], the impact of which is [describe the impact]. A successful solution would [describe the desired outcome]."

---

### 18. What is the general problem-solving model?

The general problem-solving model typically follows these steps:

1. **Recognize and define the problem** – Understand that a problem exists and articulate it clearly.
2. **Gather information** – Collect relevant data, understand constraints, and identify stakeholders.
3. **Analyze the problem** – Understand root causes, distinguish symptoms from causes.
4. **Generate alternatives** – Brainstorm multiple possible solutions without premature judgment.
5. **Evaluate alternatives** – Assess each option against criteria (cost, feasibility, risk, benefit).
6. **Select the best solution** – Choose the option that best meets requirements and constraints.
7. **Implement the solution** – Plan and execute the chosen approach.
8. **Monitor and evaluate results** – Verify the solution worked; apply lessons learned.

This model is iterative — if the selected solution does not resolve the problem, the cycle repeats.

---

### 19. What are the six user or stakeholder benefits that every system, product, or service should provide?

Every system, product, or service should provide these six categories of benefit:

1. **Utility** – The system accomplishes what it is intended to do; it performs its core function effectively.
2. **Usability** – The system is easy to learn and use; users can accomplish their goals efficiently and with satisfaction.
3. **Reliability** – The system performs consistently and correctly; it is available when needed and free from defects.
4. **Performance** – The system responds quickly enough and handles the expected load.
5. **Safety** – The system does not cause harm to users, data, or other systems; it behaves safely under adverse conditions.
6. **Security** – The system protects information and resources from unauthorized access, modification, or destruction.

(Some frameworks also include *Scalability* and *Maintainability* as system-level benefits relevant to operators and developers, not just end users.)

---

### 20. What is the difference between problem-solving and symptom solving?

- **Problem-solving** addresses the **root cause** of an issue. It identifies *why* the problem exists and implements a solution that eliminates or mitigates the underlying cause, preventing recurrence.
- **Symptom solving** (also called "firefighting") addresses the **visible manifestation** of a problem without addressing its root cause. The symptom may temporarily disappear, but the problem recurs or manifests in a different form.

**Example:** A system that frequently crashes (symptom). Symptom solving → restart the server. Problem solving → identify that a memory leak in a specific module causes the crash and fix the leak.

Good problem-solving models (e.g., Root Cause Analysis, 5 Whys, Fishbone/Ishikawa diagrams) are tools specifically designed to move beyond symptoms to causes.

---

### 21. What are the key system engineering heuristics that guide early project work?

Key system engineering heuristics include:

- **Understand the problem before proposing a solution** – Resist the urge to jump to implementation; ensure requirements are well-understood first.
- **Define the problem before designing the system** – A clearly articulated problem statement is the foundation of all subsequent work.
- **Separate concerns** – Divide the system into parts with distinct responsibilities to reduce complexity.
- **Decompose to manageable units** – Break complex problems into sub-problems that can be addressed independently.
- **Seek multiple alternatives** – Never accept the first solution; generating alternatives improves final decision quality.
- **Validate early and often** – Verify understanding of requirements and design through prototypes, reviews, and user feedback before full commitment.
- **Design for change** – Expect requirements and technology to evolve; design systems that can absorb change with minimal rework.
- **Focus on interfaces** – System boundaries and component interfaces are the most critical and risky aspects to get right.
- **Balance competing concerns** – Performance, cost, security, usability, and maintainability are often in tension; make trade-offs explicit.
- **Keep it simple** – Complexity is the enemy of reliability and maintainability; prefer simple solutions.

---

## PART 3: BUSINESS ANALYSIS

---

### 22. What is business analysis?

**Business analysis** is the practice of enabling change in an organizational context by defining needs and recommending solutions that deliver value to stakeholders. It involves researching and analyzing how organizations function to accomplish their purposes, and defining the capabilities an organization needs to deliver products and services to external stakeholders.

Business analysis bridges the gap between business stakeholders (who have needs and problems) and solution teams (who design and build solutions). It covers a wide range: from strategic planning and enterprise architecture down to requirements elicitation and solution validation.

---

### 23. What are the core concepts of business analysis?

The core concepts of business analysis (as defined by IIBA in the BABOK Guide) form the **Business Analysis Core Concept Model (BACCM)**:

- **Change** – The act of transformation in response to a need; business analysis enables change.
- **Need** – A problem or opportunity that must be addressed; the driver of change.
- **Solution** – A specific way of satisfying one or more needs; may be a product, service, process, or organizational change.
- **Stakeholder** – A group or individual with a relationship to the change, the need, or the solution.
- **Value** – The worth, importance, or usefulness of something to a stakeholder within a context.
- **Context** – The circumstances that influence, are influenced by, and provide understanding of the change.

These six concepts are interrelated: every piece of business analysis work involves understanding the **context**, identifying **stakeholders** and their **needs**, defining a **change** that will deliver **value** through a **solution**.

---

### 24. Who is a business analyst? What are their main responsibilities?

A **Business Analyst (BA)** is a professional who acts as a liaison between business stakeholders and technical teams. They analyze organizational needs, translate them into clear requirements, and help ensure that the delivered solution meets business objectives.

**Main responsibilities:**

- **Eliciting requirements** – Conducting interviews, workshops, observations, and surveys to understand stakeholder needs.
- **Analyzing and documenting requirements** – Writing requirements specifications (functional and non-functional), user stories, use cases, and process models.
- **Stakeholder management** – Identifying stakeholders, managing their expectations, and facilitating communication.
- **Problem investigation** – Analyzing current-state business situations, identifying root causes of problems, and identifying improvement opportunities.
- **Options appraisal** – Evaluating solution options for feasibility, cost, and benefit.
- **Modeling** – Creating business process models (BPMN), data models, and conceptual system models.
- **Facilitating workshops** – Running structured sessions to gather requirements or resolve issues.
- **Supporting solution design and testing** – Ensuring the designed solution meets requirements and verifying acceptance criteria.
- **Change management support** – Assisting with transition to the new solution, training, and communication.

---

### 25. What are the main business analysis principles?

The main business analysis principles include:

1. **Focus on value** – All analysis work should ultimately deliver value to stakeholders and the organization.
2. **Understand context** – Solutions cannot be designed without understanding the business environment in which they will operate.
3. **Engage stakeholders** – Effective collaboration with the right people at the right time is essential.
4. **Think holistically** – Consider the whole system, not just individual requirements or components.
5. **Be iterative** – Requirements and understanding evolve; revisit and refine as knowledge grows.
6. **Communicate clearly** – Use appropriate language, models, and formats for each audience.
7. **Remain neutral** – The BA's role is to represent stakeholder needs, not advocate for a specific solution.
8. **Verify and validate** – Confirm that requirements are correct (verify) and that the solution works as intended in the business context (validate).
9. **Manage change** – Expect and manage changes to requirements, scope, and solutions systematically.

---

### 26. What are the differences between Holistic and Agile business analysis approaches?

| Dimension | Holistic BA Approach | Agile BA Approach |
|---|---|---|
| **Scope** | Full upfront analysis of the entire system or domain | Continuous, just-in-time analysis focused on the next iteration |
| **Requirements documentation** | Comprehensive, detailed requirements documents | Lightweight artifacts (user stories, acceptance criteria, prototypes) |
| **Timing** | Analysis largely precedes design and implementation | Analysis happens iteratively alongside design and development |
| **Stakeholder involvement** | Engagement intensive upfront | Continuous involvement throughout sprints |
| **Change management** | Formal change control process | Changes welcomed and accommodated in backlog refinement |
| **Artifacts** | Business requirements document, functional specs, process models | Product backlog, user story maps, sprint backlogs |
| **BA role** | Distinct, often separate from the development team | Embedded in or closely aligned with the delivery team |
| **Risk tolerance** | Lower; aims to resolve uncertainty upfront | Higher; accepts ambiguity and resolves it iteratively |
| **Best fit** | Stable requirements, regulated environments, large-scale programs | Innovative, uncertain, or fast-changing domains |

---

### 27. What are the common phases of the Business Analysis Process Framework?

A typical Business Analysis Process Framework consists of the following phases:

1. **Strategic Context Analysis** – Understand the organization's mission, vision, goals, and external environment.
2. **Situation Investigation** – Analyze the current state (AS-IS), identify problems, root causes, and opportunities.
3. **Improvement Identification** – Define the desired future state (TO-BE) and identify gaps between current and desired state.
4. **Options Evaluation & Feasibility Assessment** – Generate and evaluate solution options; assess technical, financial, and organizational feasibility.
5. **Requirements Definition** – Elicit, analyze, document, and validate requirements for the chosen solution.
6. **Solution Design Support** – Assist the design and development team in translating requirements into solutions.
7. **Solution Validation** – Verify that the delivered solution meets requirements and delivers expected value.
8. **Transition Support** – Support deployment, training, change management, and organizational transition.

---

### 28. What is strategic context? What techniques can be used to analyze it?

**Strategic context** refers to the organizational, environmental, and competitive landscape within which a project or change initiative takes place. Understanding strategic context ensures that solutions align with organizational goals and respond appropriately to external forces.

**Techniques for analyzing strategic context:**

- **SWOT Analysis** – Strengths, Weaknesses (internal), Opportunities, Threats (external).
- **PESTLE Analysis** – Political, Economic, Social, Technological, Legal, Environmental factors.
- **Porter's Five Forces** – Competitive rivalry, threat of new entrants, bargaining power of suppliers/customers, threat of substitutes.
- **Balanced Scorecard** – Aligns business activities to strategy across financial, customer, internal processes, and learning/growth perspectives.
- **Business Motivation Model (BMM)** – Maps ends (vision, goals, objectives) and means (mission, strategies, tactics).
- **Value Chain Analysis** – Identifies how an organization creates value through its primary and support activities.
- **Benchmarking** – Comparison of performance metrics against industry standards or best practices.
- **Gap Analysis** – Compares current state with desired future state to identify what needs to change.

---

### 29. What techniques are applicable to stakeholder engagement?

Techniques for stakeholder identification, analysis, and engagement include:

- **Stakeholder Register** – A list of stakeholders with their roles, interests, influence, and contact information.
- **Power/Interest Grid** – Maps stakeholders by their level of power and interest to prioritize engagement strategies.
- **RACI Matrix** – Assigns Responsible, Accountable, Consulted, and Informed roles to stakeholders for each activity.
- **Stakeholder Onion Diagram** – Visualizes stakeholders in concentric rings based on their proximity to the solution.
- **Interviews** – One-on-one conversations to understand individual stakeholder needs, concerns, and priorities.
- **Workshops/Focus Groups** – Facilitated group sessions to gather requirements and build consensus.
- **Surveys/Questionnaires** – Used when many stakeholders need to be consulted.
- **Observation (Shadowing)** – Watching stakeholders perform their work to understand real-world needs.
- **Document Analysis** – Reviewing existing documents, policies, and procedures to understand the context.
- **Personas** – Fictional profiles representing types of users or stakeholders to guide design decisions.

---

### 30. What is the goal of situation investigation during business analysis?

The goal of **situation investigation** is to thoroughly understand the **current state** (AS-IS) of the business area under consideration. This involves:

- Understanding how the current business processes work.
- Identifying pain points, inefficiencies, bottlenecks, and root causes of problems.
- Understanding the organizational structure, culture, and constraints.
- Identifying what is working well and should be preserved.
- Building a shared understanding among stakeholders of what the real problems and opportunities are.

The outcome of situation investigation is a clear, evidence-based picture of the current reality that forms the foundation for defining improvements and requirements.

---

### 31. What techniques can be used to investigate the situation?

- **Rich Pictures** – Informal, visual representations of a complex situation, capturing people, processes, concerns, and relationships.
- **Business Process Modelling (BPMN)** – Formal diagrams of how current processes work, showing activities, flows, decision points, and actors.
- **Use Case Analysis** – Identifies what users need to accomplish with the system (useful even in AS-IS analysis).
- **Root Cause Analysis (5 Whys, Fishbone/Ishikawa)** – Traces problems back to their fundamental causes.
- **Mind Mapping** – Visual brainstorming tool to explore and organize ideas about the current situation.
- **Interviews and Workshops** – Direct stakeholder engagement to gather first-hand information.
- **Observation / Job Shadowing** – Watching people work to understand their real experience.
- **Document and Data Analysis** – Reviewing existing reports, data, policies, and system logs.
- **CATWOE** – Analyzes a situation through six lenses: Customers, Actors, Transformation, Worldview, Owners, Environmental constraints.
- **Impact Mapping** – Links business goals to behaviors and deliverables.

---

### 32. What is the goal of improvement identification during business analysis?

**Improvement identification** aims to define the **desired future state (TO-BE)** by identifying opportunities to address the problems and gaps discovered during situation investigation. Goals include:

- Identifying which specific aspects of the current state should be changed.
- Defining target improvements in terms of performance, cost, quality, or capability.
- Prioritizing improvement opportunities based on value and feasibility.
- Aligning improvement initiatives with organizational strategy and goals.
- Establishing the basis for requirements definition by specifying what the improved state must look like.

---

### 33. What techniques can be applied to support issue finding?

- **Brainstorming** – Open, collaborative idea generation to surface problems and their causes.
- **Affinity Mapping** – Groups related ideas or observations into themes to reveal patterns.
- **Fishbone (Ishikawa) Diagram** – Organizes potential causes into categories (people, process, technology, environment).
- **5 Whys** – Iteratively asks "why" to move from symptom to root cause.
- **Pareto Analysis (80/20 rule)** – Identifies the vital few causes responsible for most of the problems.
- **Gap Analysis** – Compares current and desired performance to identify where improvement is needed.
- **SWOT Analysis** – Identifies weaknesses and threats that represent issues to be addressed.
- **Process Walk-through** – Tracing a process step-by-step to identify where delays, errors, or rework occur.

---

### 34. What is the goal of options evaluation and feasibility assessment during business analysis?

**Options evaluation and feasibility assessment** aims to:

- Generate a range of possible solutions (options) to the identified problem or improvement need.
- Assess each option for **feasibility** across dimensions: technical, financial, operational, legal/regulatory, schedule, and resource constraints.
- Compare options against defined criteria such as cost, benefit, risk, alignment with strategy, and complexity.
- Recommend a preferred option (or a shortlist) to decision-makers with a clear rationale.

The goal is to ensure that investment decisions are based on a structured, evidence-based evaluation rather than assumption or preference.

---

### 35. What techniques can be applied to find ideas and evaluate options?

**Idea generation:**
- **Brainstorming** – Generates a wide range of ideas without judgment.
- **Brainwriting** – Written variant of brainstorming; useful for introverted participants.
- **SCAMPER** – Stimulates ideas by prompting to Substitute, Combine, Adapt, Modify, Put to other uses, Eliminate, Reverse.
- **Benchmarking** – Examines how other organizations solve similar problems.
- **Analogical Thinking** – Applying solutions from other domains.
- **Prototyping** – Build a rough version to test and explore options.

**Options evaluation:**
- **Cost-Benefit Analysis (CBA)** – Compares the costs and benefits of each option over time.
- **Multi-Criteria Analysis (MCA)** – Scores options against weighted criteria.
- **SWOT Analysis** – Applied to each option.
- **Risk Assessment** – Identifies and weighs the risks of each option.
- **Feasibility Study** – Structured assessment of technical, financial, and operational viability.
- **Decision Matrix** – Tabular scoring of options against criteria.
- **Proof of Concept (PoC)** – A minimal implementation to test technical feasibility.

---

### 36. What are the goals of requirements definition?

The goals of requirements definition are to:

- **Capture** all relevant stakeholder needs accurately and completely.
- **Specify** what the system must do (functional requirements) and how well it must do it (non-functional/quality requirements).
- **Communicate** requirements unambiguously to designers, developers, testers, and stakeholders.
- **Provide a basis for design** so that developers understand exactly what to build.
- **Enable validation** so that acceptance criteria can be defined and tested.
- **Support estimation and planning** by giving teams a clear scope to estimate effort.
- **Manage scope** by providing a controlled baseline against which changes can be evaluated.
- **Create a contract** between stakeholders and the delivery team about what will be delivered.

---

### 37. What are common approaches to document requirements?

- **Business Requirements Document (BRD)** – High-level document capturing business objectives, context, and stakeholder needs.
- **System/Software Requirements Specification (SRS/SRS)** – Detailed technical specification of functional and non-functional requirements.
- **Use Cases** – Descriptions of interactions between actors and the system to achieve a goal; includes main and alternative flows.
- **User Stories** – Short, informal descriptions of features from an end-user perspective: "As a [role], I want to [action] so that [benefit]."
- **Acceptance Criteria** – Conditions that must be satisfied for a requirement or user story to be accepted.
- **Process Models (BPMN)** – Diagrams showing business process flows.
- **Data Models (ERD, class diagrams)** – Structural descriptions of data entities and their relationships.
- **Prototypes / Wireframes** – Visual representations of UI and system behavior.
- **Feature Lists / Product Backlog** – Prioritized list of features (common in Agile).
- **Decision Tables / Decision Trees** – Used for complex business rules.
- **State Machine Diagrams** – Show how an entity changes state in response to events.

---

## PART 4: MODELLING

---

### 38. Why do we need models?

Models are needed because:

- **Complexity management** – Real systems are too complex to understand in their entirety; models simplify reality by focusing on relevant aspects.
- **Communication** – Models provide a shared language between stakeholders with different backgrounds (business, technical, operational).
- **Analysis and validation** – Models allow analysts and designers to think through a system's behavior before it is built, identifying errors and inconsistencies early.
- **Documentation** – Models serve as a precise, persistent record of understanding and design decisions.
- **Cost reduction** – Finding problems in models is far cheaper than finding them in built systems.
- **Abstraction** – Different models focus on different concerns (structure, behavior, data) allowing concerns to be addressed independently.

---

### 39. What is the scope of the model?

The **scope of a model** defines the boundaries of what the model covers — what aspects of the real-world system it represents and what is intentionally left out. Scope decisions include:

- Which system entities, actors, and processes are included.
- Which level of detail is captured (strategic, conceptual, logical, physical).
- Which time period or state the model represents (current state vs. future state).
- Which viewpoint the model adopts (user perspective, system perspective, data perspective, etc.).

A model that is too narrow may miss important interactions; a model that is too wide becomes unmanageably complex. Defining scope explicitly helps keep the model purposeful and comprehensible.

---

### 40. What is the quality of the model?

A high-quality model should exhibit:

- **Correctness** – Accurately represents the real-world system or the intended design.
- **Completeness** – Covers all relevant aspects within its defined scope.
- **Consistency** – No contradictions within the model or between related models.
- **Clarity** – Unambiguous; any intended reader can interpret it correctly.
- **Conciseness** – No unnecessary complexity; includes only what is needed for the model's purpose.
- **Traceability** – Can be linked to the requirements, decisions, or other models that motivate it.
- **Maintainability** – Can be updated as the system evolves without becoming inconsistent.
- **Validatability** – Can be verified against the real system or requirements.

---

### 41. What is a modelling language? What parts is it composed of? What types of modelling languages are there?

A **modelling language** is a formal or semi-formal notation used to express models of systems, processes, or structures in a consistent and communicable way.

**Components of a modelling language:**

- **Syntax** – The rules defining what symbols and constructs are valid (the "grammar").
- **Semantics** – The meaning assigned to each symbol and construct.
- **Notation** – The visual or textual representation of syntax elements (how symbols look).
- **Pragmatics** – Guidelines on how to use the language effectively in practice.

**Types of modelling languages:**

- **Graphical modelling languages** – Use visual diagrams; examples: UML (Unified Modeling Language), BPMN (Business Process Model and Notation), ArchiMate, ER diagrams, DFDs.
- **Textual modelling languages** – Represent models as structured text; examples: OCL (Object Constraint Language), Alloy, YAML/JSON-based DSLs.
- **Formal specification languages** – Mathematically rigorous; examples: Z notation, VDM, B Method.
- **Domain-Specific Languages (DSLs)** – Tailored to a specific domain or purpose; examples: SQL (data), HTML (web structure), Gherkin (behavior-driven requirements).
- **General-purpose modelling languages** – Can describe systems in any domain; UML is the most prominent example.

---

### 42. What is the importance of modelling standards?

Modelling standards are important because they:

- **Enable communication** – A shared, widely understood standard allows people from different organizations, teams, and backgrounds to interpret models consistently.
- **Reduce ambiguity** – Standardized notation eliminates the need to explain what each symbol means.
- **Support tooling** – Standardized languages are supported by many tools, enabling model exchange and automation.
- **Improve interoperability** – Models can be shared between tools, teams, and organizations without translation.
- **Facilitate learning** – Practitioners can invest in learning a standard once and apply it across many contexts.
- **Enable quality assurance** – Compliance with standards can be checked systematically.
- **Regulatory compliance** – Some industries require the use of specific modelling standards (e.g., BPMN for process documentation in regulated sectors).

Key standards include: **UML** (structural and behavioral modeling), **BPMN** (business process modeling), **ArchiMate** (enterprise architecture), **SysML** (systems engineering), **ERD/IDEF1X** (data modeling).

---

### 43. What is the purpose of the Business Motivation Model (BMM)?

The **Business Motivation Model (BMM)**, defined by the Object Management Group (OMG), provides a framework for developing, communicating, and managing business strategy and plans. Its purpose is to:

- Provide a structured way to define and relate **business ends** (what the organization wants to achieve) and **business means** (how it intends to achieve them).
- Ensure alignment between organizational strategy, goals, tactics, and operational activities.
- Support business planning and governance by making motivations explicit and traceable.
- Communicate strategy clearly across all levels of the organization.
- Connect influencing factors (regulations, competition, market trends) to strategic decisions.
- Provide a foundation for enterprise architecture and business requirements analysis.

---

### 44. What are the general principles of BMM definition?

The BMM is organized around two main axes:

- **Ends** – What the organization seeks to accomplish (Vision, Goals, Objectives).
- **Means** – How the organization intends to accomplish its Ends (Mission, Strategies, Tactics).
- **Influencers** – Internal and external factors that affect the business (e.g., regulations, competition, technology, market).
- **Assessments** – Evaluations of how influencers affect Ends and Means.
- **Directives** – Business policies and business rules that govern how the organization operates.

The fundamental principle is that **Ends drive Means** — the organization's means (mission, strategies, tactics) exist to serve its ends (vision, goals, objectives). Influencers and assessments provide context for why specific means were chosen.

---

### 45. What are Mission and Vision, Strategies and Goals, Tactics and Objectives? How do they relate to each other?

- **Vision** – An aspirational description of what the organization ultimately wants to achieve or become in the long term. It is inspiring and directional. *Example: "To be the world's most customer-centric company."*
- **Mission** – A statement of the organization's fundamental purpose and how it operates to pursue the Vision. It describes what the organization does, for whom, and how. *Example: "To offer the widest selection of goods at the lowest prices through exceptional customer service."*
- **Goals** – Long-term, qualitative statements of desired outcomes that support the Vision. Goals are aspirational but not necessarily time-bound or measurable. *Example: "Improve customer satisfaction across all channels."*
- **Objectives** – Specific, measurable, time-bound targets that operationalize Goals. They make goals actionable and verifiable. *Example: "Reduce customer complaint resolution time to under 24 hours by Q4 2025."*
- **Strategies** – Broad approaches that define how the organization will achieve its Goals. They guide resource allocation and major decisions. *Example: "Invest in AI-driven customer service automation."*
- **Tactics** – Specific, short-term actions that implement Strategies. They are the concrete, day-to-day activities that realize the strategy. *Example: "Deploy chatbot on the customer portal by March 2025."*

**Relationships:**
- Vision → Mission (mission serves the vision)
- Vision → Goals (goals make the vision concrete)
- Goals → Objectives (objectives make goals measurable)
- Goals → Strategies (strategies are the approach to achieving goals)
- Strategies → Tactics (tactics are the actions that execute strategies)
- Objectives → Tactics (tactics are the activities that hit specific objectives)

---

### 46. What are the differences between a Goal and an Objective?

| Dimension | Goal | Objective |
|---|---|---|
| **Nature** | Qualitative, broad, directional | Quantitative, specific, actionable |
| **Measurability** | Not necessarily measurable | Must be measurable (SMART) |
| **Time-bound** | Usually long-term, open-ended | Specific time-bound target |
| **Example** | "Improve employee engagement" | "Increase employee satisfaction score from 72 to 85 by December 2025" |
| **Purpose** | Expresses intent and aspiration | Defines success criteria precisely |
| **Relationship** | Broader; decomposed into objectives | Supports a specific goal |

---

## PART 5: SOFTWARE SYSTEM DESIGN

---

### 47. What is software system design? Why do we perform it?

**Software system design** is the process of defining the architecture, components, modules, interfaces, data structures, and behaviors of a software system to satisfy specified requirements. It translates *what* the system must do (requirements) into *how* it will be built.

**Why we perform it:**

- **Bridge requirements and implementation** – Design fills the gap between abstract requirements and concrete code.
- **Manage complexity** – Breaking the system into well-defined, manageable parts makes complex systems understandable and buildable.
- **Enable parallel development** – Well-defined interfaces allow different teams to develop components independently.
- **Reduce cost of change** – A good design localizes the impact of changes; a bad design causes cascade effects.
- **Ensure quality attributes** – Design decisions determine performance, security, maintainability, and scalability — qualities that cannot be added later.
- **Document decisions** – Design artifacts communicate the intent and rationale of structural choices for current and future teams.
- **Enable estimation** – A design gives teams a concrete basis for effort estimation.

---

### 48. What are the general design viewpoints?

Design viewpoints describe different perspectives from which a system can be examined:

- **Logical/Functional Viewpoint** – Describes the system's functional decomposition: what components exist and what responsibilities they have.
- **Process/Dynamic Viewpoint** – Describes runtime behavior: how components interact, communicate, and coordinate over time.
- **Data/Information Viewpoint** – Describes the structure, storage, and flow of data within the system.
- **Physical/Deployment Viewpoint** – Describes how software maps onto hardware: which components run where, on what infrastructure.
- **Development/Implementation Viewpoint** – Describes the organization of source code, packages, modules, and libraries as they exist in the repository.
- **User/Interaction Viewpoint** – Describes the system from a user perspective: what they see and how they interact with it.

The **4+1 View Model** (Kruchten) is a well-known approach that organizes architecture views into: Logical, Process, Development, Physical, and Scenarios (use cases that validate the other views).

---

### 49. What are the general design strategies? What are the commonalities and differences between them?

**General design strategies:**

1. **Top-Down Design** – Start with the highest-level abstraction and decompose into increasingly detailed components. Works best when the overall structure is understood upfront.
2. **Bottom-Up Design** – Start with the lowest-level components (often reusable or existing) and compose them into higher-level structures. Works well when leveraging existing components or libraries.
3. **Middle-Out Design** – Identify the most critical or central components first and design outward in both directions. Common in data-centric systems.
4. **Divide and Conquer** – Break a complex problem into smaller, independent sub-problems and solve them separately.
5. **Iterative/Incremental Design** – Design a small slice of the system, implement and test it, then design the next slice. Common in Agile.
6. **Model-Driven Design** – Use domain models as the primary design artifact; code is derived from or tightly aligned with domain concepts.

**Commonalities:** All strategies seek to manage complexity, produce a comprehensible structure, and enable implementation.
**Differences:** They differ in starting point (high vs. low abstraction), in when decisions are made, in how much upfront design is done versus discovered during implementation, and in how well they leverage existing components.

---

### 50. What is the design process? What phases and activities does it consist of?

The design process typically consists of:

1. **Architectural Design (High-Level Design)**
   - Define system context and boundaries.
   - Identify architectural drivers (quality attributes, constraints, key requirements).
   - Select architectural style(s) and patterns.
   - Decompose system into major components/subsystems and define their responsibilities.
   - Define major interfaces and interactions.

2. **Detailed Design (Low-Level Design)**
   - Design individual components in detail: algorithms, data structures, internal logic.
   - Define class structures, module interfaces, API contracts.
   - Specify data models and database schemas.
   - Determine technology-specific implementation details.

3. **Design Evaluation and Review**
   - Validate design against requirements.
   - Conduct architecture reviews, design walkthroughs, and threat modeling.
   - Assess design quality: cohesion, coupling, adherence to principles.

4. **Design Refinement**
   - Revise the design based on review findings, prototyping, or new information.
   - Apply design patterns where appropriate.

5. **Design Documentation**
   - Produce architecture decision records (ADRs), design documents, diagrams, and interface specifications.

---

### 51. What are the software values?

Software values represent the fundamental qualities that good software should exhibit, viewed from different perspectives:

- **Correctness** – The software does what it is specified to do.
- **Reliability** – The software performs consistently under expected and unexpected conditions.
- **Performance** – The software responds quickly and efficiently under load.
- **Security** – The software protects data and functionality from unauthorized access.
- **Usability** – The software is easy to learn and use effectively.
- **Maintainability** – The software can be easily understood, modified, and extended.
- **Scalability** – The software can handle growing load or data volume.
- **Portability** – The software can be run on different environments with minimal changes.
- **Testability** – The software can be verified efficiently and effectively.
- **Simplicity** – The simplest solution that meets the requirements is preferred over unnecessarily complex ones.

At the business level, the primary values are: **delivery of working software** and **long-term economic sustainability** (i.e., the ability to continue delivering value without prohibitive change costs).

---

### 52. What are the common design strategies? How to decide which one to select?

Common design strategies (principles):

- **Separation of Concerns** – Divide the system so each part addresses a distinct concern.
- **Abstraction** – Hide implementation details behind well-defined interfaces.
- **Encapsulation** – Bundle data and behavior together; hide internal state.
- **Single Responsibility Principle (SRP)** – Each module has one reason to change.
- **Open/Closed Principle** – Open for extension, closed for modification.
- **Dependency Inversion** – Depend on abstractions, not concretions.
- **DRY (Don't Repeat Yourself)** – Avoid duplication by centralizing shared logic.
- **YAGNI (You Aren't Gonna Need It)** – Don't build functionality before it is needed.
- **KISS (Keep It Simple, Stupid)** – Prefer simpler designs.

**How to decide:** The choice depends on the system's quality attribute priorities. If **maintainability** is key, emphasize SRP, DRY, and separation of concerns. If **performance** is critical, abstraction and separation may be relaxed where they add overhead. If **extensibility** is important, Open/Closed and Dependency Inversion guide design. Ultimately, design decisions are trade-offs; select strategies that address the most important quality drivers for the specific system in its specific context.

---

## PART 6: SOFTWARE ARCHITECTURE

---

### 53. What is software architecture? Explain using both "fundamental organization" and "set of structures" perspectives.

**"Fundamental organization" perspective (Bass, Clements, Kazman):**
Software architecture is the fundamental organization of a system, embodied in its components, their relationships to each other and the environment, and the principles governing its design and evolution. This view emphasizes architecture as the set of significant decisions made about a system — decisions that are hard to change later.

**"Set of structures" perspective (Clements et al., "Documenting Software Architectures"):**
A software architecture is the set of structures needed to reason about the system, which comprise software elements, relations among them, and properties of both. This view recognizes that no single diagram captures everything; instead, multiple structures (e.g., module structure, component-and-connector structure, deployment structure) together define the architecture.

**Combined:** Architecture defines what the major building blocks are, how they are organized and interact, what principles and constraints guide the design, and how quality attributes are addressed. It is the blueprint that guides all subsequent design and implementation decisions.

---

### 54. Why is software architecture important for quality, change, predictability, communication, decision capture, constraints, delivery, planning, reuse, and onboarding?

- **Quality** – Architecture is the primary determinant of a system's non-functional qualities (performance, security, scalability, reliability). These cannot be retrofitted; they must be designed in.
- **Change** – Good architecture localizes the impact of change. Without it, every change risks breaking unrelated parts of the system.
- **Predictability** – An explicit architecture makes the system's behavior and structure understandable and predictable, enabling reliable estimation.
- **Communication** – Architecture documents provide a shared model that all stakeholders (product owners, developers, testers, operators) use to discuss and reason about the system.
- **Decision capture** – Architecture artifacts record key design decisions and their rationale (via Architecture Decision Records), preserving institutional knowledge.
- **Constraints** – Architecture defines what is and is not possible within the system, guiding lower-level design choices and preventing inconsistent decisions.
- **Delivery** – A clear architecture enables teams to work in parallel on different components with well-defined interfaces, accelerating delivery.
- **Planning** – Architecture decomposes the system into work units that can be planned, estimated, and assigned.
- **Reuse** – Architecture identifies opportunities for component or pattern reuse, within and across projects.
- **Onboarding** – New team members can use architecture documentation to understand the system quickly without reading all the code.

---

### 55. Why is software quality an economic decision, and how does architecture influence the long-term cost of change?

Software quality is an economic decision because every quality investment has a cost (additional design effort, testing, tooling) and a benefit (reduced future rework, lower maintenance cost, faster feature delivery). Organizations must balance the cost of quality now against the future cost of poor quality (defects, rework, slow development due to technical debt).

**Architecture's influence on cost of change:** The cost of changing a software system is strongly influenced by its structural properties:

- **High coupling** – When components are tightly interconnected, a change in one requires changes in many others; cost of change grows quadratically with coupling.
- **Low cohesion** – When responsibilities are scattered, changes require touching many places; increases risk and effort.
- **Absence of layers/clear interfaces** – Without well-defined module boundaries, implementation details leak everywhere, making changes fragile.
- **Good architecture** creates components with **high cohesion** and **low coupling**, behind **stable interfaces**, so changes are local and predictable. This directly translates to lower cost of change over the system's lifetime.
- Over time, a system with poor architecture accumulates **technical debt** — structural problems that make every subsequent change more expensive. Architecture investment upfront pays compound interest in reduced maintenance cost over years.

---

### 56. What are the main activities of architectural design, and what outputs should you expect from them?

**Main architectural design activities and their outputs:**

1. **Identifying architectural drivers** – Analyze requirements for quality attribute scenarios, business constraints, technical constraints, and key functional requirements.
   - *Output:* Architecture drivers list, quality attribute scenarios, constraints register.

2. **Analyzing architectural issues** – Identify the major concerns, risks, and uncertainties that architecture must address.
   - *Output:* Architecture significant requirements, risk register.

3. **Defining core structure** – Select architectural styles and patterns; define the top-level decomposition of the system.
   - *Output:* High-level architecture diagram, architectural style/pattern decisions.

4. **Defining components** – Specify the major components: their responsibilities, provided and required interfaces, and key behaviors.
   - *Output:* Component descriptions, interface specifications.

5. **Defining relationships** – Specify how components interact: communication protocols, data flows, dependency directions, and runtime collaboration.
   - *Output:* Sequence/collaboration diagrams, component-and-connector views, deployment diagrams.

6. **Evaluation and review** – Validate that the architecture addresses its drivers; identify risks.
   - *Output:* Architecture review report, Architecture Decision Records (ADRs), risk mitigation actions.

---

### 57. What kinds of issues influence architectural decisions?

**Business context:** Business goals, organizational constraints, project budget and timeline, stakeholder priorities, time-to-market pressure.

**Quality drivers:** Non-functional requirements such as performance targets, availability SLAs, security requirements, scalability needs, usability expectations. These often conflict and require explicit trade-off decisions.

**Evolution and reuse:** Anticipated changes, extensibility needs, reuse of existing components or platforms, integration with legacy systems.

**Deployment and operations:** Target infrastructure (cloud, on-premise, edge), deployment model (containerized, serverless, virtual machines), operational monitoring, update and rollback strategies.

**External constraints:** Third-party APIs, integration standards, legal and regulatory requirements, data residency, licensing restrictions.

**Team constraints:** Skills and experience of the development team, organizational structure (Conway's Law: architecture tends to mirror communication structures), team size and distribution.

---

### 58. What does it mean that "everything is a trade-off" in architecture, and how would you apply "it depends" thinking?

**"Everything is a trade-off"** means that no architectural decision can optimize for all quality attributes simultaneously. Optimizing for one attribute typically comes at the cost of another:

- **High availability** requires redundancy, which increases cost and complexity.
- **High security** typically reduces performance (due to encryption, access checks) and may reduce usability.
- **High performance** may require tight coupling or caching strategies that reduce maintainability.
- **Simple, monolithic** architecture is easy to develop initially but may limit scalability and independent deployment.

**"It depends" thinking** means that the correct architectural choice depends on the specific context: the system's requirements, constraints, team, and goals. There is no universally correct pattern, style, or technology. When asked "Should I use microservices or a monolith?", the answer is *it depends* on team size, deployment frequency, scale requirements, organizational maturity, and domain complexity.

**How to apply it concretely:** When facing a design decision (e.g., synchronous vs. asynchronous communication), list the quality attributes in tension (e.g., consistency vs. availability vs. coupling), assess their relative priority for this specific system, and choose the option that best satisfies the highest-priority attributes while acceptably compromising the others. Document the reasoning.

---

### 59. How do technical breadth and technical depth differ, and why does an architect need broader technical breadth than a developer?

- **Technical depth** – Deep, detailed knowledge of a specific technology, language, framework, or domain. A senior developer may have deep expertise in Java, Spring, and JPA.
- **Technical breadth** – Knowledge of a wide range of technologies, patterns, paradigms, and approaches — not necessarily at an expert level, but enough to evaluate options, understand trade-offs, and make informed decisions.

**Why architects need breadth more than developers:** Architects make decisions that span the entire system and affect many technologies (database, messaging, security, deployment, UI, APIs). They must evaluate whether technology A or B is appropriate for a given problem, how different components will interoperate, and what patterns apply to which problems. Deep specialization in one technology would leave the architect blind to better alternatives and unable to reason about the system as a whole.

Developers can focus their depth and rely on the architect for breadth; architects must maintain enough breadth to make sound cross-cutting decisions, while maintaining sufficient depth to remain credible and grounded.

---

### 60. What expectations and responsibilities are typically associated with a software architect?

A software architect is typically expected to:

- **Make and own key technical decisions** – Define and evolve the architecture; be accountable for its soundness.
- **Continuously analyze the architecture** – Assess technical risks, identify emerging issues, and propose improvements as the system evolves.
- **Ensure architectural compliance** – Ensure that the team implements the architecture as designed; conduct architecture reviews of code and design.
- **Maintain technology awareness** – Stay current with technology trends, new tools, patterns, and industry best practices.
- **Understand the business domain** – Connect technical decisions to business value; understand how architecture enables or constrains business goals.
- **Demonstrate interpersonal and leadership skills** – Communicate complex technical concepts to diverse audiences, mentor developers, facilitate design discussions, and build consensus.
- **Define and evolve coding standards and design guidelines** – Provide guardrails that help the team make good local decisions.
- **Support estimation and planning** – Decompose the system into work packages and estimate architectural effort.
- **Evaluate build vs. buy vs. reuse decisions** – Assess when to adopt third-party components or services.

---

### 61. What is the difference between an architectural pattern and an architectural style?

- **Architectural style** – A high-level, global constraint that defines the overall organization of a system: how it is decomposed at the top level, how components communicate, and what the fundamental structural and behavioral rules are. A style constrains the entire system. Examples: layered, client-server, event-driven, microservices, pipe-and-filter, service-oriented.

- **Architectural pattern** – A reusable solution to a recurring design problem within a specific context. Patterns are more localized than styles; they address specific concerns within a larger architectural context. Examples: MVC (Model-View-Controller), CQRS (Command Query Responsibility Segregation), Saga, Event Sourcing, Repository, Gateway.

**Key distinction:** A style shapes the overall structure; a pattern solves a specific problem within that structure. A system can adopt a layered style and use MVC pattern in its presentation layer, CQRS in its data management, and Repository in its data access layer — multiple patterns co-exist within one style.

---

### 62. What are common architectural patterns and styles, and what problem/context each is suited for?

**Architectural Styles:**

| Style | Problem/Context |
|---|---|
| **Layered** | Separation of concerns in general-purpose systems; each layer has a distinct responsibility |
| **Client-Server** | Distributed systems where clients consume services from centralized servers |
| **Microservices** | Large-scale, independently deployable services needing high scalability and team autonomy |
| **Event-Driven** | Systems that react to events asynchronously; good for loose coupling and real-time processing |
| **Pipe-and-Filter** | Data transformation pipelines where data flows through a series of processing stages |
| **Service-Oriented (SOA)** | Enterprise integration of heterogeneous systems through interoperable services |
| **Monolithic** | Simple or small systems; lower operational complexity; good starting point |
| **Serverless** | Event-driven workloads with variable load; reduces operational overhead |

**Architectural Patterns:**

| Pattern | Problem/Context |
|---|---|
| **MVC / MVP / MVVM** | Separation of UI, business logic, and data in client-side or desktop applications |
| **CQRS** | High-performance read-write separation; complex domain with different read/write models |
| **Event Sourcing** | Systems that need full audit trail; event-driven with state rebuilt from events |
| **Saga** | Managing distributed transactions across microservices without two-phase commit |
| **API Gateway** | Single entry point for clients in microservices; handles routing, auth, rate limiting |
| **Strangler Fig** | Incremental migration from legacy monolith to new architecture |
| **Circuit Breaker** | Resilience in distributed systems; prevents cascading failures |
| **Repository** | Abstraction of data access; isolates domain from persistence technology |
| **Vertical Slice** | Organize code around features/use cases rather than technical layers |

---

### 63. What is the client-server pattern, and how do different client types influence architecture decisions?

The **client-server pattern** divides the system into two roles: **clients** that request services and **servers** that provide them. Clients and servers communicate over a network, typically via APIs. This separation allows servers to be shared, scaled, and updated independently from clients.

**How different client types influence architecture:**

- **Web browsers (SPA/PWA)** – Require REST or GraphQL APIs; stateless server sessions; concern with bundle size, caching, and CORS.
- **Mobile (iOS/Android)** – Require efficient, battery-aware APIs; may need offline support; often require push notification services; different versioning challenges (old app versions in the wild).
- **Desktop** – Can have richer local capabilities; may connect directly to databases or internal APIs; security model differs from web.
- **CLI tools** – Often require scripting-friendly APIs (REST, gRPC); minimal UI; automation-first.
- **IoT devices** – Limited compute and bandwidth; may require lightweight protocols (MQTT, CoAP); often unreliable connectivity; need edge processing.
- **Headless clients (machine-to-machine)** – Require stable, versioned APIs; authentication via service accounts or API keys; no UI considerations.
- **System integrations** – May require specific integration patterns (webhooks, message queues, adapters); versioning and backward compatibility are critical.
- **Edge nodes** – Process data locally before sending to server; need synchronization mechanisms; influence caching and data consistency strategies.

---

### 64. What are typical server responsibilities in client-server systems?

Servers typically carry the following responsibilities:

- **APIs** – Exposing well-defined interfaces (REST, GraphQL, gRPC, WebSocket) through which clients interact with the system.
- **Real-time communication** – WebSocket or server-sent events for push-based updates to clients.
- **Async processing** – Message queues, job queues, and event streams for processing that doesn't need to happen synchronously with the request.
- **Data storage** – Relational databases, NoSQL stores, object storage, file systems.
- **Caching** – Reducing latency and database load through in-memory caches (Redis, Memcached) or CDN caching.
- **Traffic management** – Load balancers, API gateways, reverse proxies for routing, rate limiting, and failover.
- **Identity and security** – Authentication (OAuth, JWT), authorization (RBAC, ABAC), encryption, and audit logging.
- **Business logic** – Processing requests, applying domain rules, orchestrating transactions.
- **Notification services** – Email, push notifications, SMS, webhooks.
- **Integration** – Connecting to third-party services, data sources, and external APIs.

---

### 65. What are common client/server application types, and what commonalities and differences matter most for architecture?

**Application types:** Desktop, Mobile, Web (SPA/PWA).

| Dimension | Desktop | Mobile | Web (SPA/PWA) |
|---|---|---|---|
| **Performance** | High; accesses local CPU/GPU/RAM | Constrained CPU, battery, network | Variable; depends on browser and network |
| **Connectivity** | Often reliable, wired/WiFi | Often intermittent, mobile networks | Variable; browser-based |
| **Distribution** | Installer packages; updates challenging | App store distribution; versioning issues (old versions persist) | Zero-install; instant updates on server |
| **Offline support** | Native; full offline possible | Native; requires explicit design | Service workers enable some offline capability |
| **Security** | Local install presents risks (code tampering); OS-level protections | Sandboxed; app store review; certificate pinning | Browser sandbox; CORS; HTTPS; CSP |
| **Diagnostics** | Full access to logs, system info | Crash reporting; limited remote diagnostics | Browser dev tools; remote logging services |
| **UI capabilities** | Rich native UI; full OS APIs | Rich native UI; sensors, camera, GPS | Rich via CSS/JS but within browser sandbox |

**Commonalities:** All three types consume server APIs, need authentication/authorization, benefit from caching, and need to handle network failures gracefully.

---

### 66. What are the key ideas behind SPA and PWA, including rendering approaches and service workers?

**SPA (Single-Page Application):**
- A web application that loads a single HTML page and dynamically updates content using JavaScript as the user interacts with it.
- All routing and view rendering happens in the browser; the server primarily serves an API.
- Enables app-like user experience with fast transitions.
- Challenge: Initial load time; SEO (search bots see little content without JavaScript execution).

**PWA (Progressive Web App):**
- A web application that uses modern web APIs to deliver app-like experiences: offline access, push notifications, home screen installation.
- Built on top of SPAs; enhanced with service workers and web manifests.

**Rendering approaches:**
- **CSR (Client-Side Rendering)** – JavaScript renders HTML in the browser after downloading a minimal HTML shell and a JavaScript bundle. Fast subsequent navigations; poor initial load time and SEO.
- **SSR (Server-Side Rendering)** – The server renders the full HTML for each request. Fast initial page load; good SEO; higher server load.
- **SSG (Static Site Generation)** – HTML is pre-rendered at build time. Extremely fast; great for content that changes infrequently; no server-side rendering at runtime.
- **ISR (Incremental Static Regeneration)** – Hybrid: pre-renders pages but can regenerate them on-demand in the background (used in Next.js).

**Service Workers:**
- A JavaScript file that runs in the background, separate from the web page, acting as a programmable network proxy.
- Enable **offline support** by caching resources and intercepting network requests.
- Support **background sync** (queuing requests when offline) and **push notifications**.
- Are key to PWA capability; run independently of the page lifecycle.

---

### 67. What are common structural and data-management patterns discussed, and how would you compare their goals, benefits, and drawbacks?

**Layered Architecture:**
- *Goal:* Separate concerns into horizontal layers (Presentation, Business Logic, Data Access). Each layer only depends on the layer below it.
- *Benefits:* Clear separation; easier to understand; layer implementations can be replaced independently.
- *Drawbacks:* Changes that span multiple layers are cumbersome; can lead to spaghetti code inside layers; performance overhead from layer traversal; tends to produce anemic domain models.

**Clean Architecture (Hexagonal / Onion Architecture):**
- *Goal:* Protect domain/business logic from external concerns (UI, database, frameworks). The domain is the center; dependencies flow inward.
- *Benefits:* Domain is independent of infrastructure; highly testable; flexible to change external technologies.
- *Drawbacks:* More complex; more code and abstraction; steeper learning curve; can be over-engineered for simple applications.

**CRUD (Create, Read, Update, Delete):**
- *Goal:* Simple, data-centric design where each operation directly maps to a persistence operation.
- *Benefits:* Simple and well-understood; minimal code; fast to implement.
- *Drawbacks:* Does not scale well for complex business logic; tightly couples business operations to data model; poor fit for event-driven or collaborative domains.

**CQRS (Command Query Responsibility Segregation):**
- *Goal:* Separate read (Query) and write (Command) models. Commands change state; queries return data.
- *Benefits:* Optimized read and write paths; scalability (read replicas); supports event sourcing; clearer intent in code.
- *Drawbacks:* More complex than CRUD; eventual consistency between read and write models; higher initial development effort; overkill for simple domains.

**Vertical Slice Architecture:**
- *Goal:* Organize code by feature/use case rather than by technical layer. Each slice contains everything needed for one feature (handler, domain logic, data access, validation).
- *Benefits:* Features are self-contained; easier to understand and modify in isolation; aligns with Agile team organization; reduces coupling between features.
- *Drawbacks:* Can lead to code duplication across slices; shared infrastructure concerns need explicit design; less familiar to developers trained on layered approaches.

---

*End of document. This Q&A covers all topics from SDLC and development methodologies through business analysis, modelling, software design principles, and software architecture.*

# Future Opportunities & Roadmap
The following initiatives were identified during the Spring 2026 founding semester. While our team established the "Secure Scaffolding" and the initial ER Clinical Snapshot, these items represent the next logical steps for the project’s evolution into a production-ready clinical tool.

**1. Multi-Tiered Environment Expansion (Workspaces B & C)**
* Current State: Workspace A was developed as a "No-PHI" environment using synthetic FHIR data to establish the core agent logic.
* Opportunity: Implementation of Workspaces B and C will move the project toward production readiness.
  * Workspace B: Integration of de-identified real-world data to test agent performance against "noisy" clinical records.
  * Workspace C: Transition to a fully HIPAA-compliant production environment, enabling the agent to handle Protected Health Information (PHI) with the necessary security controls.

**2. Transition to Live Clinical Data Streams**
* Current State: The system currently pulls from a HAPI FHIR server populated with synthetic records.
* Opportunity: Moving from synthetic datasets to live ER data feeds will allow future teams to refine the agent’s "clinical intuition." Real-world data often contains missing fields, non-standard coding, and irregular timing; tightening the validation nodes to handle these discrepancies will be essential for clinical safety.

**3. Human-in-the-Loop (HITL) & Interactivity**
* Current State: The current LangGraph workflow is a directed sequence ending in a generated snapshot.
* Opportunity: Implementing "Interrupt" nodes within the graph to allow for clinician feedback. For example, the agent could pause to ask a physician: "I found conflicting allergy data in the records; which should I prioritize for this snapshot?" This ensures the AI remains a supportive tool rather than an autonomous decision-maker.

**4. Multimodal Integration (Imaging and Notes)**
* Current State: The agent primarily processes structured FHIR resources (Medications, Observations, Allergies).
* Opportunity: As the project title suggests, the end goal is a multimodal agent. Future iterations could incorporate:
  * Unstructured Data: Using NLP to parse physician notes.
  * Imaging: Integrating metadata or radiology report summaries into the clinical snapshot.

**5. EHR Integration (SMART-on-FHIR)**
* Current State: The project runs as a standalone implementation on a sponsor-managed server.
* Opportunity: Developing the frontend components to allow the agent to be launched directly within an Electronic Health Record (EHR) system via the SMART-on-FHIR standard. This would place the AI agent directly into the clinician's existing workflow.
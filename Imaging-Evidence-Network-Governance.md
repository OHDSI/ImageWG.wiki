
# Imaging Evidence Network Governance


This charter establishes the OHDSI Imaging Evidence Network. It bridges the gap between researchers and healthcare organizations by creating an open network of observational health databases that index their DICOM archives using the Imaging OMOP extension.
To ensure long-term sustainability, transparency, and community-driven trajectory,  

Charter of the OHDSI Imaging Evidence Network

1. Vision and Objective
The primary objective of the OHDSI Imaging Evidence Network is to create a collaborative, open network where data and research questions align to generate impactful health research outcomes. By deploying the OMOP CDM Imaging Extension across participating sites, organizations can utilize their clinical data more effectively with medical imaging. Joining the network showcases organizations as leaders in the field, with their participation recognized on the OHDSI website.

2. Governance Model Principles
This network operates as a meritocratic, consensus-based community. Anyone with an interest in the integration of imaging and observational data can join. Participation and decision-making authority are tied directly to "merit"—defined as recognizable, constructive contributions to the network’s data models, codebase, documentation, or study execution.

2.1. Roles and Responsibilities

Data Partner Organization (DPO): An entity that owns or licenses one or more clinical imaging data sources standardized to the OMOP CDM with the Imaging Extension. DPOs maintain full custody and control of their patient-level data, which never leaves the local environment. Their responsibilities include: maintaining data quality and conformance to the CDM and Imaging Extension; securing and maintaining local governance approvals (IRB, privacy office); running network diagnostics and profiling tools and submitting aggregate metadata and concept counts to the  OCC; designating a Lead Contact Person; and, when opting into a network study, provisioning the local resources needed to execute it. Participation in the network and in any individual study is voluntary. 

OHDSI Coordinating Center for Imaging Evidence Network(OCC): The administrative and technical hub of the OHDSI Imaging Evidence Network. The OCC maintains the network's shared infrastructure and documentation; securely receives, stores, and safeguards site-level metadata and concept counts; publishes only network-level aggregate statistics as an open resource; produces benchmark reports for each participating data source; verifies that study leads have completed due diligence before any DPO is contacted; conducts feasibility assessments with researchers; and brokers study opportunities to DPOs via their @ohdsi.org accounts. The OCC facilitates but does not direct — it holds no authority over a DPO's decision to participate in any study. 

Data Partner Lead Contact Person: The named individual designated by each DPO as its primary liaison to the network. The Lead Contact Person holds the organizational @ohdsi.org account, receives study opportunity communications from the OCC, coordinates the internal review of study invitations within their organization, communicates the DPO's participation decisions, and ensures that a technical resource is available to run diagnostics packages and study code. This person also keeps the OCC informed of material changes to the site's data sources or governance status. 

Imaging Researchers: Individuals or teams who contribute to the network's scientific and technical activities, with or without access to their own data source. Contributions take many forms: proposing or leading network studies, developing and reviewing analytical code and study packages, advancing the Imaging Extension data model and vocabularies, writing documentation and tutorials, supporting DPOs with implementation, or participating in study design and interpretation. All researchers earn merit—and eligibility for committer status—through the quality and openness of their contributions, regardless of institutional affiliation or data ownership. 

The Project Management Committee (PMC): The governing body of the network, composed of individuals who have demonstrated leadership, participation in imaging evidence network studies,  and deep alignment with open-science principles. The PMC holds binding votes on strategic direction, structural charter amendments, official network study approvals, and the appointment of new committers.  The OHDSI Imaging Evidence Network PMC operates under the direction of the OHDSI Medical Imaging Working Group Leadership.


3. Data Partner Organizations (DPOs)
3.1. What it means to be a Data Partner Organization
A Data Partner Organization (DPO) is an entity that owns or licenses one or more clinical imaging data sources, which have been converted to the OMOP Common Data Model (CDM) v5.4 or higher along with the Imaging to OMOP extension. DPOs are interested in using their data to generate evidence supporting network use cases. Membership in the network is completely voluntary, as is participation in any individual network study.

3.2. Requirements to Join
A DPO must have a plan in place to execute the following parameters to officially join the network within one year.:
Standardized Observational Data: Possess Electronic Health Record health data standardized to the OMOP CDM v5.4 or higher following community-based best practices and data quality assessments.
Supported Environment: Data must be held in a supported SQL environment accessible by the organization.  A compute environment needs to be capable of running algorithms on imaging data according to individual network study protocols..
Imaging Data Readiness: Sites should have DICOM imaging studies available in, or have a documented plan to establish within 12 months of joining, a queryable research repository outside of the clinical PACS (e.g., DICOMweb service or research archive). MI-CDM implementation is not required at the time of joining, and the network will support sites through implementation.
Governance Approval: Obtain approval from an Institutional Review Board (IRB), privacy officer, or other local governance entity to share metadata and concept counts with the OHDSI Coordinating Center for Imaging Evidence Network (OCC). It is the sole responsibility of the DPO to ensure all appropriate local governance requirements are followed.
Technical Execution: Have an individual resource at the site who can run a data profiling package.
Baseline Profiling: Run the network’s diagnostics/profiling tools to generate metadata and high-level concept counts about each imaging data source.
Data Submission: Send the resulting aggregate information to the OCC via secure SFTP. Sending this information grants the OCC permission to use it to support OHDSI Community activities with the individual site name withheld.

4. Information Sharing & Privacy Boundaries
4.1. Data Governance and Privacy Safeguards
No PHI: Members agree not to share any patient information that constitutes protected health information (PHI) or share confidential business information.
Liability Limits: While the OCC intends to keep all shared information private within a secure environment, in the event of an external breach, the OCC is not liable for loss of the information. If a DPO accidentally shares confidential information, the OCC will delete that information to the extent possible upon discovery.
Privately Held Information: Direct contact information for organizational representatives and site-specific concept counts will be held privately and securely by the OCC.
Publicly Shared Information:.To promote network studies and help researchers identify data sources suited to their research questions, the OCC may publish an open, network-level data catalogue as a public resource. The catalogue is limited to aggregate, network-level statistics — such as the overall network total record count, descendant record counts for each imaging concept, and the number of data sources in the network with at least one record for a given concept. 
4.2. Onboarding Deliverables
Upon sending their metadata and concept counts to the OCC, the DPO will receive:
An organizational OHDSI account (@ohdsi.org) to use for secure communication within the OHDSI Teams environment. This email address will not be shared publicly.
Access to the OHDSI Teams resource library.
A customized benchmark report for each submitted data source. This report compares the data source to others in the network using network-based benchmarks (e.g., unique concepts, missing concepts present elsewhere in the network, and demographic representation comparisons).

5. Network Studies
5.1. Study Protocols and Communication
Because this is a volunteer network, Data Partner Organizations are under no obligation to participate in network studies. Every study will strictly follow these steps to assess potential data sources and solicit interest:

[ Researcher & OCC ] ──► Conducts Feasibility Assessment via Data Diagnostics
                                      │
                         (If Data Match Identified)
                                      ▼
[ OHDSI Coordinating Center (OCC) ] ──► Sends Opportunity Email to DPO's @ohdsi.org Account
                                      │
                           (If DPO Opts to Join)
                                      ▼
[ Data Partner Organization ] ──► Works Directly with Study Researcher

Prior to contacting a DPO regarding a network study, the OCC will ensure the study leads have performed due diligence, which includes providing:
A fully specified draft study protocol.
A public GitHub repository containing all related analytical code and documentation.
A Data Diagnostics output detailing exactly why a specific data source has the potential to participate in the study question successfully.

5.2. Local DPO Resources Required
If a DPO chooses to participate, they must either provide the local resources necessary to run the study or work with the researcher/sponsor to provision them. The time commitment varies depending on study complexity and the extent to which prior artifacts are reused. 

5.3. Attribution and Authorship
If a data source contributes evidence to a manuscript sharing the results of an OHDSI Network Study:
The data source will be listed and attributed according to the explicit guidelines of the data owner or data license.
Authorship will be determined in accordance with the OHDSI Authorship Guidance. 


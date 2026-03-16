<!-- Internal note: comment delimiters use standard HTML syntax to remain hidden in rendered Markdown. -->
Project Standard Operating Procedures (SOP)

Project Overview
This repository contains documentation, code, and reference materials for a project focused on legal literature and asbestos-related research. It is designed to help contributors follow consistent procedures to ensure accuracy, compliance, and collaboration.

Maintainer: @carolinastnkr  
Focus Areas: Technology, legal documentation, asbestos research, and collaborative project execution.

---

1. Objective
The goal of this project is to collect, organize, and analyze literature related to asbestos and the law, including legal precedents, industrial history, and health implications. This SOP ensures that all contributions are:
Accurate and validated
Cited properly according to legal and academic standards
Compliant with data privacy and ethical considerations

---

2. Repository Structure
/project-root
│
├── data/                  # Raw datasets, court case files, legal documents
├── references/            # Cited literature and reference PDFs
├── scripts/               # Scripts for parsing, processing, and analysis
├── reports/               # Generated reports and summaries
├── SOPs/                  # Standard operating procedures and guidelines
└── README.md              # Project overview

---

3. Standard Operating Procedures

3.1 Literature Review Process
Identify primary sources (case law, regulations, medical studies).
Document the source in references/ with clear metadata.
Maintain a citation log in references/references.csv.

3.2 Data Handling Protocol
Confidentiality: Ensure no private or sensitive information is shared.
Accuracy: Verify extracted data against source documents.
Updates: Log all changes in CHANGELOG.md.

3.3 Coding Standards
Use descriptive commits (e.g., feat: add asbestos case law parser).
Follow Python PEP 8 style guide (if using Python).
Use comments to explain any law-specific logic.

3.4 Collaboration Guidelines
Issues: Use GitHub Issues to propose changes or report findings.
Pull Requests: Must include detailed descriptions and references.
Reviews: At least one reviewer is required before merging.

---

4. Legal and Ethical Considerations
Follow all copyright rules: only include excerpts or summaries of legal sources when necessary.
Maintain chain of custody for any government or court-provided documents.
Include disclaimers that project outputs are not legal advice.

---

5. Contribution Checklist
Before submitting changes, verify:
[ ] All references are properly cited.
[ ] No personal or sensitive data is included.
[ ] Code or documents follow the SOP guidelines.
[ ] A brief explanation of relevance to asbestos and law is included.

---

6. Contact & Collaboration
If you want to collaborate or need guidance:
Open an Issue tagged collaboration-request
Contact @carolinastnkr via GitHub discussions

---

Disclaimer: This repository is for research and documentation purposes only. It is not intended to provide legal advice.

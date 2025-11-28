<!--
Sync Impact Report:
Version change: 0.0.0 → 0.1.0
Modified principles:
  - PROJECT_NAME: "[PROJECT_NAME]" → "Physical AI & Humanoid Robotics Textbook"
  - PRINCIPLE_1_NAME: "[PRINCIPLE_1_NAME]" → "Modularity and Reusability"
  - PRINCIPLE_2_NAME: "[PRINCIPLE_2_NAME]" → "Clarity and Accessibility"
  - PRINCIPLE_3_NAME: "[PRINCIPLE_3_NAME]" → "Accuracy and Verifiability"
  - PRINCIPLE_4_NAME: "[PRINCIPLE_4_NAME]" → "Practicality and Application"
  - PRINCIPLE_5_NAME: "[PRINCIPLE_5_NAME]" → "Consistency and Style"
  - PRINCIPLE_6_NAME: "[PRINCIPLE_6_NAME]" → "Review and Iteration"
  - SECTION_2_NAME: "[SECTION_2_NAME]" → "Technology Stack Requirements"
  - SECTION_3_NAME: "[SECTION_3_NAME]" → "Content Creation Workflow"
  - GOVERNANCE_RULES: "[GOVERNANCE_RULES]" → "This Constitution serves as the foundational guiding document for the project. Amendments require a documented proposal, review, and approval process. All contributions MUST comply with the principles outlined herein."
Added sections: None
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ✅ updated
  - .specify/templates/spec-template.md: ✅ updated
  - .specify/templates/tasks-template.md: ✅ updated
  - .specify/templates/commands/sp.adr.md: ✅ updated
  - .specify/templates/commands/sp.checklist.md: ✅ updated
  - .specify/templates/commands/sp.analyze.md: ✅ updated
  - .specify/templates/commands/sp.constitution.md: ✅ updated
  - .specify/templates/commands/sp.clarify.md: ✅ updated
  - .specify/templates/commands/sp.git.commit_pr.md: ✅ updated
  - .specify/templates/commands/sp.implement.md: ✅ updated
  - .specify/templates/commands/sp.tasks.md: ✅ updated
  - .specify/templates/commands/sp.specify.md: ✅ updated
  - .specify/templates/commands/sp.plan.md: ✅ updated
  - .specify/templates/commands/sp.phr.md: ✅ updated
Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Original adoption date is unknown. Needs to be determined.
-->
# Physical AI & Humanoid Robotics Textbook — Constitution

## Core Principles

### Modularity and Reusability
Content and code components MUST be modular, self-contained, and reusable across different sections or contexts of the textbook. Each component SHOULD have a clear, single purpose.

### Clarity and Accessibility
All explanations, code examples, and diagrams MUST be clear, concise, and accessible to the target audience, considering varying levels of prior knowledge. Complex topics SHOULD be broken down into understandable segments.

### Accuracy and Verifiability
All technical information, facts, and code examples MUST be accurate and verifiable against authoritative sources (e.g., official ROS 2 documentation, academic papers). Factual claims SHOULD be supported by evidence or references.

### Practicality and Application
Content SHOULD emphasize practical applications and real-world examples, especially for ROS 2, Isaac Sim, and Humanoid Robotics topics. Code examples MUST be functional and directly runnable where applicable.

### Consistency and Style
Maintain consistent terminology, formatting, and stylistic conventions throughout the textbook. Adhere to a defined style guide for code, prose, and diagrams.

### Review and Iteration
Content creation MUST involve a rigorous review process, including technical accuracy checks, pedagogical effectiveness, and adherence to editorial standards. The textbook SHOULD be designed for iterative improvement based on feedback.

## Technology Stack Requirements

All ROS 2 examples and discussions MUST be compatible with ROS 2 Humble. Isaac Sim content SHOULD specify the required version and any relevant dependencies. Python code MUST adhere to strict typing guidelines.

## Content Creation Workflow

New content creation MUST follow a spec-driven approach, starting with a clear specification (spec.md), an architectural plan (plan.md), and a task breakdown (tasks.md). All content contributions MUST be peer-reviewed.

## Governance

This Constitution serves as the foundational guiding document for the project. Amendments require a documented proposal, review, and approval process. All contributions MUST comply with the principles outlined herein.

**Version**: 0.1.0 | **Ratified**: TODO(RATIFICATION_DATE): Original adoption date is unknown. Needs to be determined. | **Last Amended**: 2025-11-28

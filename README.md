# Code0 – Product Management Intern Assessment

## Project Overview

This repository contains my Product Management Intern practical assessment for Code0 by Frigga Cloud Labs.

The assessment focuses on exploring Code0, understanding its developer experience, identifying product improvement opportunities, proposing new features, and preparing a detailed Product Requirements Document (PRD).

## Product Explored

- **Product:** Code0
- **Exploration Repository:** [Excalidraw](https://github.com/excalidraw/excalidraw)
- **Development Environment:** Visual Studio Code
- **AI Provider:** OpenRouter

## Assessment Deliverables

| No. | Document | Description |
|---|---|---|
| 1 | [Product Experience Report](01-Product-Experience-Report.md) | Documents product exploration, experiments, observations, strengths, and limitations. |
| 2 | [Improvement Opportunities](02-Improvement-Opportunities.md) | Identifies 12 potential product improvement opportunities. |
| 3 | [Feature Impact Explorer](03A-Feature-Impact-Explorer.md) | Proposes interactive dependency visualization and change impact analysis. |
| 4 | [Test Coverage Gap Analyzer](03B-Test-Coverage-Gap-Analyzer.md) | Proposes an AI-powered feature for identifying potential test coverage gaps. |
| 5 | [Evidence & Confidence Layer](03C-Evidence-and-Confidence-Layer.md) | Proposes evidence references and confidence indicators for AI-generated findings. |
| 6 | [Product Requirements Document](04-Product-Requirements-Document.md) | Provides detailed requirements, user stories, user flows, wireframes, metrics, and acceptance criteria. |
| 7 | [Prioritization and Roadmap](05-Prioritization-and-Roadmap.md) | Explains feature prioritization and the proposed implementation roadmap. |
| 8 | [Code0 Usage Reflection](06-Code0-Usage-Reflection.md) | Describes Code0 usage through four practical experiments. |

## Proposed Features

### 1. Feature Impact Explorer

Helps developers understand dependencies between functions, components, and modules and identify the potential impact of code changes.

### 2. Test Coverage Gap Analyzer

Identifies potential gaps in existing test coverage and recommends additional test scenarios based on code behaviour and dependencies.

### 3. Evidence & Confidence Layer

Provides source file references, supporting evidence, and confidence indicators to make AI-generated analysis easier to verify.

## Tools and Technologies Used

- **Code0** – AI-powered development and code exploration.
- **Visual Studio Code** – Development environment.
- **Git and GitHub** – Repository exploration and version control.
- **Excalidraw** – Open-source repository used for practical exploration.
- **TypeScript and React** – Technologies encountered during repository exploration.
- **OpenRouter** – AI model provider used during experimentation.
- **Markdown and SVG** – Assessment documentation, diagrams, and wireframes.

## Code0 Practical Experiments

Four practical experiments were performed using Code0:

1. **Repository Architecture Analysis:** Explored the Excalidraw monorepo structure, packages, entry points, and dependencies.
2. **Dependency Tracing:** Investigated arrow-to-shape binding and traced related functions, callers, and test files.
3. **Change Impact Analysis:** Examined the potential impact of modifying `FixedPointBinding`, including related references and tests.
4. **Test Coverage Analysis:** Reviewed existing binding-related tests and identified potential additional test scenarios.

These experiments helped evaluate Code0's usefulness for understanding unfamiliar codebases, tracing dependencies, and supporting developer workflows.

## Screenshots and Diagrams

The following screenshots document the practical experiments performed using Code0.

### 1. Code0 Main Interface

![Code0 Main Interface](Screenshots/01-code0-main-interface.png)

### 2. Repository Exploration

![Repository Exploration](Screenshots/02-repository-exploration.png)

### 3. Dependency Analysis

![Dependency Analysis](Screenshots/03-dependency-analysis.png)

### 4. Change Impact Analysis

![Change Impact Analysis](Screenshots/04-change-impact-analysis.png)

### 4b. Change Impact – Related Tests

![Change Impact Related Tests](Screenshots/04b-change-impact-tests.png)

### 5. Test Coverage Analysis

![Test Coverage Analysis](Screenshots/05-test-coverage-analysis.png)

## Proposed Feature Diagrams

The following diagrams illustrate the proposed Feature Impact Explorer.

### 1. Feature Impact Explorer – User Flow

![Feature Impact Explorer User Flow](Diagrams/feature-impact-explorer-user-flow.svg)

### 2. Feature Impact Explorer – Wireframe

![Feature Impact Explorer Wireframe](Diagrams/feature-impact-explorer-wireframe.svg)

## Project Structure

```text
Code0-Product-Management-Assessment/
│
├── README.md
├── 01-Product-Experience-Report.md
├── 02-Improvement-Opportunities.md
├── 03A-Feature-Impact-Explorer.md
├── 03B-Test-Coverage-Gap-Analyzer.md
├── 03C-Evidence-and-Confidence-Layer.md
├── 04-Product-Requirements-Document.md
├── 05-Prioritization-and-Roadmap.md
├── 06-Code0-Usage-Reflection.md
│
├── Screenshots/
│   ├── 01-code0-main-interface.png
│   ├── 02-repository-exploration.png
│   ├── 03-dependency-analysis.png
│   ├── 04-change-impact-analysis.png
│   └── 05-test-coverage-analysis.png
│
└── Diagrams/
    ├── feature-impact-explorer-user-flow.svg
    └── feature-impact-explorer-wireframe.svg
```

## Installation and Execution

This repository is a Product Management assessment and documentation project, not a runnable software application.

No installation or execution steps are required. All assessment documents, screenshots, and diagrams can be viewed directly from the repository.

## Conclusion

This assessment provided an opportunity to explore Code0 from a developer's perspective, understand its capabilities, identify areas for improvement, and translate observed user needs into practical product proposals and requirements.

The proposed features aim to improve developer productivity, code understanding, testing confidence, and transparency in AI-generated engineering analysis.
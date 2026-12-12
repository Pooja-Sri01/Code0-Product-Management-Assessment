# Code0 – Product Experience Report

## 1. Introduction

This report presents my hands-on experience exploring Code0, an AI-powered engineering workspace, using the Excalidraw open-source repository.

The objective was to evaluate how effectively Code0 helps developers understand unfamiliar codebases, trace dependencies, assess code changes, and identify testing gaps.

Four practical experiments were conducted to evaluate its capabilities.

## 2. Environment and Setup

| Item | Details |
|---|---|
| Product | Code0 |
| Development Environment | Visual Studio Code |
| Repository | Excalidraw |
| Operating System | Windows |
| AI Provider | OpenRouter |
| Repository Type | TypeScript monorepo |

### Visual Evidence – Code0 Environment

The following screenshot shows the Code0 interface and the repository workspace used during the exploration.

![Code0 Main Interface](Screenshots/01-code0-main-interface.png)

## 3. Experiment 1 – Codebase Architecture Analysis

### Objective

Understand the architecture and organization of an unfamiliar, large codebase.

### Task Performed

Used Code0 to analyze the Excalidraw repository and identify:

- Overall project architecture.
- Main packages and modules.
- Important entry points.
- Responsibilities of major components.
- Communication between modules.

### Observations

Code0 generated a structured explanation of the repository architecture. It identified the pnpm monorepo structure, important packages, entry points, and relationships between components.

### Developer Value

- Reduced manual repository navigation.
- Helped understand unfamiliar modules.
- Provided a useful starting point for further investigation.

### Limitations

Generated file references and architectural explanations require manual verification.

### Visual Evidence – Repository Exploration

The screenshot below captures the repository architecture analysis performed using Code0.

![Repository Architecture Analysis](Screenshots/02-repository-exploration.png)

## 4. Experiment 2 – Function and Dependency Tracing

### Objective

Understand how arrow-to-shape binding works and identify its related functions, files, and dependencies.

### Task Performed

Asked Code0 to trace the implementation of arrow binding, including:

- Binding and unbinding functions.
- Data structures.
- Functions that modify binding relationships.
- Related modules and callers.
- Associated test files.

### Observations

Code0 identified the central implementation in `packages/element/src/binding.ts`, the `FixedPointBinding` data structure, and multiple dependent functions and test suites.

It also explained how binding relationships are maintained between arrows and their target elements.

### Developer Value

- Reduced manual searching across multiple packages.
- Helped understand relationships between functions.
- Provided a useful overview of the implementation's dependency structure.

### Limitations

The large output required manual verification of important file references and technical claims.

### Visual Evidence – Dependency Analysis

The following screenshot shows the updated dependency analysis performed using Code0, including the identified relationships between relevant components and files.

![Code0 Dependency Analysis](Screenshots/03-dependency-analysis.png)

## 5. Experiment 3 – Change Impact Analysis

### Objective

Evaluate how effectively Code0 identifies potential consequences of modifying an important data structure.

### Task Performed

Asked Code0 to analyze the potential impact of changing `FixedPointBinding` in `packages/element/src/types.ts`.

The analysis covered:

- Direct consumers.
- Functions that construct and modify the type.
- Serialization and restoration.
- Related tests.
- Public API compatibility.
- Safe implementation and testing strategies.

### Observations

Code0 identified approximately 60 references across 14 files in its analysis.

It also highlighted restoration compatibility, public type exposure, and potential risks to dependent functionality.

### Developer Value

- Helped understand the potential scope of a code change.
- Highlighted important compatibility considerations.
- Identified relevant tests before making modifications.

### Limitations

Some conclusions about external consumers and collaboration compatibility were inferred rather than directly verified.

### Visual Evidence – Change Impact Analysis

The following screenshots demonstrate the change impact investigation, including the related test files identified during the analysis.

**Change Impact Analysis**

![Change Impact Analysis](Screenshots/04-change-impact-analysis.png)

**Change Impact – Related Tests**

![Change Impact Related Tests](Screenshots/04b-change-impact-tests.png)

## 6. Experiment 4 – Test Coverage and Gap Analysis

### Objective

Evaluate Code0's ability to identify existing test coverage and recommend additional test scenarios.

### Task Performed

Asked Code0 to investigate arrow-binding test coverage, including:

- Main test files.
- Existing behaviour and edge cases.
- Different bindable element types.
- Restoration, duplication, undo/redo, and deletion.
- Potentially missing test scenarios.

### Observations

Code0 identified 17 relevant test files and mapped their responsibilities.

It highlighted potential gaps involving image, iframe, embeddable, and magicframe targets, along with skip mode, locked targets, and restoration scenarios.

It also recommended five additional test cases.

### Developer Value

- Helped compare implementation behaviour with existing tests.
- Identified potential areas requiring additional testing.
- Reduced manual investigation effort.

### Limitations

Some findings were based on targeted searches rather than complete execution of every relevant test. Indirect and snapshot-based coverage could not always be ruled out.

No automated tests were executed during this experiment; the investigation was based on static inspection of test files and assertions.

### Visual Evidence – Test Coverage Analysis

The screenshot below captures Code0's investigation of existing arrow-binding test files and their responsibilities.

![Test Coverage Analysis](Screenshots/05-test-coverage-analysis.png)

## 7. Overall Product Observations

### Strengths

1. Helps developers understand unfamiliar codebases.
2. Connects functions, files, and dependencies.
3. Supports change-impact investigation.
4. Identifies relevant test suites.
5. Generates structured technical explanations.

### Improvement Opportunities

1. Interactive dependency visualization.
2. More detailed change-impact previews.
3. Automated test coverage gap detection.
4. Evidence-linked AI responses.
5. Confidence and verification indicators.
6. Better handling of lengthy analysis outputs.
7. Clearer repository status information.

## 8. Challenges Encountered

During experimentation, a few challenges were observed:

- Some technical findings required manual verification.
- Large investigations produced lengthy responses.
- One analysis reached the helper token budget, interrupting the investigation.
- An AI provider request was aborted during experimentation.
- OpenRouter displayed confusing usage-limit information.

The provider-related messages were treated as external integration observations, not confirmed Code0 defects.

## 9. Key Learnings

Through these experiments, I learned that AI-assisted engineering tools can significantly reduce the time required to understand complex repositories.

However, useful AI-generated analysis should also provide traceable evidence, communicate uncertainty, and handle large investigations reliably.

The experiments helped me identify opportunities to improve developer productivity, testing confidence, and transparency in Code0.

## 10. Conclusion

My hands-on exploration demonstrated the value of Code0 in codebase understanding, dependency tracing, change-impact investigation, and test coverage analysis.

The findings from these experiments formed the foundation for the proposed improvements and product requirements presented in this assessment.
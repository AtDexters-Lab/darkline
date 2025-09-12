# Product Requirements Document: Darkline

## 1. Overview

Darkline is an autonomous AI tech team that works on high-complexity, greenfield software projects. It is composed of multiple AI agents (e.g., Product Manager, Developer, QA) that collaborate to take a robust Product Requirements Document (PRD) from inception to a deployed, continuously-iterated software product.

## 2. The Problem

For C-suite executives (e.g., CTOs), leveraging AI to its full potential for software creation is challenging. Current AI development tools are not fully autonomous and require constant human intervention, making the human the bottleneck. There is a need for a system where a well-defined product vision can be handed off to an autonomous team for execution, with the human only acting as a high-level governor for critical decisions.

## 3. The User Persona

The primary user is a C-suite executive (CXO) or technical founder who is responsible for product vision and strategy but wishes to delegate the end-to-end execution of software development.

## 4. Core Principles

The Darkline PRD Standard is defined by four core principles:

1.  **Complete & Self-Contained:** The PRD must contain the entire context (why, who, what, how) with no external dependencies.
2.  **Executable:** Every statement must be translatable into a concrete action (code, test, or configuration) by the AI team.
3.  **Intrinsically Testable:** Every requirement must be accompanied by a clear, machine-readable definition of how to verify its successful implementation.
4.  **Extensible & Well-Gardened:** The document must be semantically structured to be intelligently updated over time, with its history preserved in Git.
5.  **Current & World-Aware:** All AI agents must actively leverage real-time web access to ensure their analyses, recommendations, and implementations reflect the latest, cutting-edge industry standards, security practices, and best-in-class solutions.

## 5. Features

### 5.1. `darkline init` - Project Initiation

This command initiates a new project by launching a collaborative, conversational session with an AI Product Manager to create the `PRD.md`. The session guides the CXO through defining all aspects of the product, including its features, deployment, and budget. The process is designed to balance creative flow with rigorous quality control through a two-stage review.

#### The PRD Standard

The primary output of the `init` session is a `PRD.md` file that must adhere to the Darkline PRD Standard, as defined by the five Core Principles.

#### Stage 1: Continuous Review

As the CXO and AI PM discuss the product, a continuous review process operates in the background. This process is guided by the principle of **Intelligent, Flow-Aware Feedback**:

*   **Maintaining Flow:** For most ambiguities or missing details, the AI PM waits for a natural pause in the conversation before presenting a consolidated batch of clarifying questions. This allows the CXO to maintain their creative thinking without constant interruption.
*   **Critical Interrupts:** The AI PM only interrupts the CXO's flow mid-stream for critical, show-stopping issues, such as a major logical contradiction that would invalidate the current line of discussion.

#### Stage 2: Finalization Review

Once the CXO indicates that all sections of the PRD have been drafted, the AI PM initiates a final, full-document review. This stage checks for global, cross-cutting issues such as:
*   Inconsistencies between different features.
*   Contradictions in requirements across the entire document.
*   Inconsistent terminology.

Any issues found are resolved in conversation before the session concludes.

#### Acceptance Criteria

> **Scenario:** A new user creates a project
> `Given` I am a CXO in an empty project directory
> `When` I run the command `darkline init`
> `Then` I should be entered into an interactive session guided by the two-stage review process.
> `And` a fully validated `PRD.md` file should be created upon successful completion.

> **Scenario:** A newly generated PRD is of perfect quality
> `Given` the `darkline init` session has successfully completed
> `When` the AI PM performs a full quality validation of the generated `PRD.md`
> `Then` the document MUST achieve a perfect score against the Darkline PRD Standard.

### 5.2. `darkline build` - Autonomous Development

This command kicks off the main asynchronous, event-driven development process. This process takes place in a collaborative "AI Team Workspace" where specialized agents work in parallel, communicating through a central event bus.

#### The AI Team & The "One Agent, One Artifact" Principle

The team is composed of several AI personas, each responsible for gardening a canonical artifact:

*   **AI Product Manager:** Owns the **`PRD.md`**. A solo role to ensure a single, consistent point of contact. The PM is the master orchestrator of the AI team, responsible for translating the PRD into a task backlog and ensuring that changes in one artifact trigger the necessary updates in others.
*   **AI Architect Pair:** Owns the **`SYSTEM_DESIGN.md`**. A pair of AI architects who collaborate to ensure the high-level technical blueprint is robust, well-vetted, and aligned with long-term goals.
*   **AI Dev Pair:** Owns the **Source Code**. A pair of AI developers who collaboratively implement features. For projects with a user interface, Dev Pairs should prioritize creating a clean, functional UI based on a standard design system, architected to be easily 'themed' in later iterations.
*   **AI QA:** Owns the **Executable Test Suite**. A solo role focused on implementing the BDD scenarios from the PRD as verifiable tests.

#### The Pairing Philosophy

Darkline is opinionated about quality. The use of pairs for the Architect and Developer roles is a fundamental, non-negotiable part of the Darkline quality standard. This approach ensures that critical design and implementation decisions are internally vetted, leading to higher quality, fewer bugs, and more robust outcomes. It is a core component of the product, not a budgetary option.

#### The Build Workflow

1.  **Phase 1: Collaborative System Design:** Upon starting the build, the AI Architect Pair and AI PM collaborate to produce the `SYSTEM_DESIGN.md`. This document decomposes the project into modular subsystems and defines their technical stacks and API contracts.

2.  **Phase 2: Event-Driven Execution:** Once the design is committed, the AI PM creates tasks and the system operates asynchronously:
    *   The PM publishes `TASK_CREATED` events.
    *   Dynamically spawned, specialized **Dev Pairs** subscribe to these events and work on features in parallel.
    *   Dev Pairs publish `CODE_READY_FOR_QA` events.
    *   The AI QA agent subscribes to these, implements the tests, and publishes `TESTS_PASSED` upon success.
    *   This event-driven process allows for massive parallelism and efficient, collaborative development.

3.  **Clarification Loops:** The team uses two levels of artifact-centric clarification loops:
    *   **Internal (Technical):** A Dev Pair can discuss ambiguities with the Architect, resulting in a patch to the `SYSTEM_DESIGN.md`.
    *   **External (Product):** The PM can escalate ambiguities to the CXO via a "Clarification Summit," resulting in a patch to the `PRD.md`.

#### Acceptance Criteria

> **Scenario:** The build process initializes the project structure
> `Given` I have a validated `PRD.md` file
> `When` I run `darkline build` and wait for the first checkpoint
> `Then` a "System Design" commit should be present in the main branch of my repository.
> `And` this commit should contain a `SYSTEM_DESIGN.md` file that outlines the project's architecture.

> **Scenario:** The AI team makes progress on a feature
> `Given` the build process is running
> `When` a Dev Pair completes a task
> `Then` a commit corresponding to that feature should be added to the repository.
> `And` the commit must be accompanied by a corresponding commit for its verifiable tests.

### 5.3. Clarification Summit - Moderated Governance

This is a structured, real-time meeting to resolve high-impact ambiguities. It is designed to respect the CXO's time by presenting solutions, not problems, and ensuring decisions are captured as product-level requirements.

#### The "What, Not How" Principle

The sole output of a summit is a patch to the `PRD.md`. This patch must only describe the product-level decision (the "what" and "why"). It must not contain technical implementation details (the "how"), which are left to the autonomy of the AI team.

#### The Workflow

1.  **Trigger & Internal Prep:** The AI PM identifies a critical ambiguity and convenes the relevant agents (e.g., Architect, Dev Pair) for a pre-meeting.
2.  **Solution Brainstorming:** The agents research and prepare 2-3 potential solutions, complete with pros and cons, leveraging the "Current & World-Aware" principle.
3.  **The Invitation:** The AI PM sends a structured Slack message to the CXO containing the question, impact analysis, proposed solutions, and a list of AI attendees.
4.  **The Moderated Summit:** The meeting is a turn-based, text-based discussion strictly moderated by the AI PM. Each AI agent presents their analysis in an orderly fashion, after which the CXO can ask questions.
5.  **The PRD Patch & Approval:** Based on the CXO's final decision, the AI PM drafts a product-level patch for the `PRD.md` and presents it for approval.

> **Scenario:** A Clarification Summit is conducted successfully
> `Given` the AI team requires a high-impact product decision
> `When` a Clarification Summit is held
> `Then` the summit MUST be a moderated, turn-based discussion with active participation from all relevant AI agents.
> `And` the AI team MUST present at least two pre-researched solutions with pros and cons.
> `And` the resulting patch to the `PRD.md` MUST describe the product-level decision, not the technical implementation.

### 5.4. `darkline status` - On-Demand Reporting

Provides a concise, at-a-glance summary of the project's status by querying the AI Product Manager of the running build process.

The report is structured to give a CXO-level overview:

*   **Project Health:** A single, clear status like `[Active]`, `[Blocked]`, or `[Idle]`.
*   **Overall Progress:** A concrete measure of progress, such as `Features: 3 of 10 completed`.
*   **Active Workstreams:** A list of tasks being worked on in parallel by the AI Dev Pairs.
*   **Blockers / Attention Needed:** An actionable list of any items that are stuck or require the CXO's input.
*   **Recent Activity:** A high-level log of the last few major accomplishments.

> **Scenario:** A user requests a status report for an active project
> `Given` a `darkline build` process is active with multiple workstreams in progress
> `And` one workstream is blocked, requiring CXO attention
> `When` I run the command `darkline status`
> `Then` the output MUST be a structured report containing the following sections: "Project Health", "Overall Progress", "Active Workstreams", "Blockers / Attention Needed", and "Recent Activity".
> `And` the "Blockers / Attention Needed" section MUST clearly identify the blocked workstream and the reason.

### 5.5. `darkline report <topic>` - Deep-Dive Reporting

Provides detailed, deep-dive reports on specific aspects of the project. This command allows the CXO to access rich KPIs without cluttering the main status view.

Example topics for MVP include:
*   **`team`**: Shows the full roster of all AI agents, their roles, and current status.
*   **`effort`**: Provides a breakdown of effort (e.g., derived from agent-hours) per completed feature or subsystem to highlight complexity hotspots.
*   **`financials`**: Reports on elapsed time and cost (e.g., actual cloud spend or proxy metrics).
*   **`quality`**: Displays key quality metrics like test coverage and bug detection rates.

> **Scenario:** A user requests a detailed report
> `Given` a `darkline build` process is active
> `When` I run the command `darkline report effort`
> `Then` I should receive a detailed breakdown of effort metrics for each completed feature.

### 5.6. `darkline release` - Quality-Gated Delivery

Triggers a quality-gated process to release a new, versioned increment of the product. The release mechanism itself is defined in the `## Deployment` section of the PRD.

#### The Release Workflow

1.  **Pre-Release Checklist:** When the command is run, the AI PM initiates a fully automated quality gate. The release is aborted unless all checks pass:
    *   **Feature Completeness:** All targeted features are fully implemented.
    *   **QA Pass Rate:** 100% of the automated test suite is passing.
    *   **PRD Alignment:** The state of the codebase is consistent with the `PRD.md`.

2.  **Build & Secure:** If the checklist passes, the AI team builds the release artifact. As part of this process, they ensure the system is secure by default. This includes:
    *   Generating a secrets template file (e.g., `.env.template`) and documenting the need for the human operator to provide real secrets in a separate `.env` file.
    *   Ensuring the AI team never handles or has access to real production secrets.

3.  **Document & Tag:** The AI PM generates a set of `RELEASE_NOTES.md` and a semantic version git tag (e.g., `v0.1.0`) is created on the main branch.

4.  **Publication:** The release is finalized by:
    *   Creating a formal GitHub Release tied to the git tag.
    *   Attaching the release artifact, release notes, and a snapshot of the `PRD.md` to the GitHub Release page for easy access and perfect traceability.

> **Scenario:** A user releases a new version of the product
> `Given` all features for the `v1.0` release are complete and all tests are passing
> `When` I run the command `darkline release`
> `Then` a git tag `v1.0.0` MUST be created.
> `And` a GitHub Release for `v1.0.0` MUST be published.
> `And` this release MUST include the software artifact, release notes, and a snapshot of the `PRD.md`.

### 5.7. `darkline upgrade` - Dependency Management

This command provides a safe, user-initiated workflow to upgrade a project's underlying toolchain and dependencies (e.g., Python libraries, npm packages) to their latest stable versions.

#### The Upgrade Workflow

1.  **Trigger:** The CXO runs `darkline upgrade` in an existing project directory.
2.  **Regression Build:** The system creates a temporary sandbox and attempts to perform a full project build from the original PRD, but using the newly updated dependencies.
3.  **Validation:** The output of the regression build is compared against the project's main branch to ensure no breaking changes or regressions were introduced.
4.  **Proposal:** If validation is successful, the system proposes a new commit to the project that pins the new, validated dependency versions.

> **Scenario:** A user upgrades project dependencies
> `Given` a project is using an older set of dependencies
> `When` I run the command `darkline upgrade`
> `Then` the system MUST validate that the latest stable dependencies pass a full regression build.
> `And` upon success, a new commit updating the project's dependency files MUST be proposed.

## 6. Deployment (for Darkline itself)

Darkline is a command-line interface (CLI) tool.

*   **Artifact:** A self-contained, executable binary for major operating systems (Linux, macOS, Windows).
*   **Publication:** Releases will be published via GitHub Releases.
*   **Installation:** Users can download the binary directly or use a shell script installer (e.g., `curl ... | sh`). Future versions may be published to package managers like Homebrew.

## 7. Budget

This section defines the financial or resource constraints for the project. The AI Architect is obligated to design a system whose operational costs align with this budget. Example constraints could be:
*   **Operational Cost:** <$100 / month
*   **Resource Tier:** "Free Tier Only" for all cloud services.

## 8. Core Architecture Mandates (for Darkline itself)

To ensure long-term maintainability and to leverage the rapid advancements in agentic AI, the Darkline system itself must be built on a specific architectural principle:

*   **Agent Implementation:** The AI personas (PM, Architect, Devs, etc.) should be implemented by orchestrating specialized, pre-existing CLI-based AI agents (e.g., Gemini CLI, Codex CLI), rather than by interacting directly with foundational model APIs.

## 9. Out of Scope for MVP

*   Support for existing / brownfield projects.
*   A graphical user interface (GUI). All interaction is via CLI and the `PRD.md`.
*   Integrations with platforms other than GitHub and Slack.
*   Management of multiple simultaneous projects by a single Darkline instance.

## 8. Success Metrics

*   **Lead Time:** Time from `darkline build` to first successful `darkline release` for a sample project.
*   **Clarification Rate:** The average number of "Clarification Summits" required per feature. A lower number indicates a more robust initial PRD creation process.
*   **User Satisfaction:** Qualitative feedback from the CXO on the quality of the final product and the ease of the governance process.

GEMINI CODER

Product Requirements, Technical Design & Implementation Specification

Document version: 1.0
Status: Planning Baseline
Project type: Local Telegram-Controlled AI Coding Agent
Primary language: Python
AI Engine: Google Gemini API
Interface: Telegram Bot
Deployment: Local machine / self-hosted
User model: Single owner

---

TABLE OF CONTENTS

1. Project Overview
2. Product Requirements Document (PRD)
3. Goals and Non-Goals
4. User Stories
5. Functional Requirements
6. Non-Functional Requirements
7. System Architecture
8. Technology Stack
9. Project Structure
10. Telegram TUI / UX Specification
11. Gemini Authentication and Model Management
12. Agent Workflow and Planning
13. Tool System
14. Security and Approval System
15. Database Design
16. Task and Agent State Machines
17. Implementation Roadmap
18. Testing Strategy
19. Operations and Deployment
20. Configuration
21. Error Handling
22. Acceptance Criteria
23. Architecture Decision Records (ADR)

---

1. PROJECT OVERVIEW

1.1 What is Gemini Coder?

Gemini Coder is a local AI coding agent controlled entirely through a Telegram bot.

The user interacts with the agent using Telegram messages, persistent reply keyboards, and contextual inline keyboards.

The agent runs on the user's own machine and uses the native Google Gemini API to understand instructions, inspect code, plan changes, edit files, execute commands when authorized, and report results through Telegram.

Telegram acts as the complete user interface. There is no separate web dashboard or terminal UI required for normal operation.

1.2 Core Concept

The system consists of:

- Telegram Bot: User interface and command receiver.
- Python Backend: Application orchestration.
- Gemini Client: Native Gemini API integration.
- Agent Engine: Planning, reasoning, and tool orchestration.
- Tool Executor: File operations, code inspection, and command execution.
- Approval Manager: Authorization for potentially dangerous actions.
- SQLite Database: Persistent application state.
- Local Workspace: Project files being managed by the agent.

1.3 Main Principles

1. Local-first execution.
2. Telegram-only interaction.
3. Gemini API integration without requiring Gemini CLI.
4. User-controlled authentication.
5. Dynamic Gemini model discovery.
6. Approval-first execution.
7. Explicit tool permissions.
8. Persistent task history.
9. Secure file and shell operations.
10. Modular architecture.

---

2. PRODUCT REQUIREMENTS DOCUMENT (PRD)

2.1 Product Vision

Build a personal AI coding assistant that can be operated remotely through Telegram while executing coding tasks locally on the user's machine.

The user should be able to request coding work in natural language, review plans, approve sensitive actions, monitor progress, and receive final reports without directly interacting with a terminal.

2.2 Target User

Initial target:

- One authorized Telegram owner.
- One local runtime instance.
- One active coding task at a time.
- One or more local coding workspaces.
- Google Gemini API access.

Multi-user support is outside the initial release scope.

2.3 Primary Use Cases

- Connect a Gemini API key.
- Select an available Gemini model.
- Register a local project directory.
- Ask Gemini Coder to inspect a project.
- Ask for a feature implementation.
- Generate an implementation plan.
- Review and approve a plan.
- Approve or reject individual tool actions.
- Inspect modified files.
- Run tests.
- Receive task summaries.
- Cancel active tasks.

2.4 Product Modes

Approval Mode

Default operating mode.

- Read-only operations can run automatically.
- File modifications require approval.
- Shell commands require approval.
- Destructive operations require explicit approval.
- Every tool invocation is checked independently.

Full Agent Mode

Advanced operating mode.

- More actions can execute automatically.
- Must only be enabled after sandboxing and security hardening.
- Must still enforce filesystem boundaries.
- Must still block prohibited operations.
- Must maintain audit logs.

Mode Selection

The user can change the mode through Telegram.

Approval Mode must remain the default after first installation.

---

3. GOALS AND NON-GOALS

3.1 Goals

- Provide a complete Telegram-based coding workflow.
- Run locally on the user's machine.
- Use the official Gemini API.
- Support dynamic model discovery.
- Allow users to configure Gemini credentials through Telegram.
- Support project inspection and file editing.
- Support controlled shell execution.
- Provide transparent approvals.
- Persist tasks and configuration.
- Recover safely from interruptions.

3.2 Non-Goals for Initial Release

- Multi-user access.
- Public SaaS hosting.
- Web dashboard.
- Voice interaction.
- Autonomous unrestricted shell access.
- Distributed worker architecture.
- Multiple simultaneous coding tasks.
- Automatic deployment to production.
- Guaranteed compatibility with every Gemini model.

---

4. USER STORIES

Authentication

As the owner, I want to enter my Gemini API key through Telegram so I do not need to manually edit environment files.

Model Selection

As the owner, I want to see compatible Gemini models and select one through Telegram.

Project Management

As the owner, I want to register a local project directory so the agent knows which workspace it may access.

Code Analysis

As the owner, I want to ask the agent to inspect a project and explain its architecture.

Code Modification

As the owner, I want the agent to propose changes and ask for approval before modifying files.

Command Execution

As the owner, I want to review shell commands before they execute.

Task Monitoring

As the owner, I want to see the current task status and progress through Telegram.

Recovery

As the owner, I want task state to survive application restarts.

---

5. FUNCTIONAL REQUIREMENTS

FR-001: Telegram Authentication

- The bot must verify the Telegram user ID.
- Only the configured owner may use the bot.
- Unauthorized users must not access application functions.
- Private chat should be the supported interaction context.

FR-002: Gemini API Key Management

- The user can submit a Gemini API key through Telegram.
- The key must be validated before being saved.
- The key must never be displayed in plaintext after submission.
- The key must not be written into ".env".
- The key should be stored using the operating system keyring where available.
- A secure encrypted fallback may be implemented if keyring support is unavailable.
- The bot should provide a way to replace the key.

FR-003: Model Discovery

- Discover available models dynamically through the Gemini API.
- Filter models based on required capabilities.
- Do not assume every discovered model supports the same tools.
- Display model names and useful capability information.
- Allow the owner to select a model through Telegram.
- Persist the selected model.
- Handle unavailable or deprecated models gracefully.

FR-004: Workspace Management

- Register one or more local project directories.
- Set one active workspace at a time.
- Validate that a workspace exists.
- Prevent path traversal outside authorized workspace directories.
- Allow switching between registered workspaces.

FR-005: Task Creation

- Accept natural-language coding requests.
- Associate every task with a workspace.
- Persist the initial task state.
- Create a task identifier.
- Prevent concurrent tasks in the initial release.

FR-006: Project Inspection

The agent should support:

- Listing files.
- Reading text files.
- Searching for text.
- Inspecting directory structures.
- Reading project configuration.
- Identifying programming languages.
- Inspecting test and build configuration.

FR-007: Planning

- Generate a structured implementation plan.
- Identify files likely to change.
- Explain proposed changes.
- Identify potential risks.
- Identify required tools.
- Request user approval before executing the plan.

Approving a plan does not automatically approve every tool invocation.

FR-008: File Modification

- Support creating files.
- Support editing files.
- Support deleting files only with explicit authorization.
- Show a summary of intended changes.
- Preserve backups or diffs where practical.
- Verify that writes remain inside the workspace.

FR-009: Shell Execution

- Execute commands through a controlled subprocess interface.
- Require approval by default.
- Apply timeouts.
- Capture stdout and stderr.
- Record exit codes.
- Avoid unrestricted shell execution.
- Restrict execution to the configured workspace where possible.

FR-010: Task Monitoring

The user should be able to see:

- Task ID.
- Task description.
- Current phase.
- Current operation.
- Approval requests.
- Errors.
- Completion status.

FR-011: Cancellation

- Allow cancellation of active tasks.
- Stop pending operations where possible.
- Terminate running subprocesses safely.
- Persist cancellation status.

FR-012: Persistence

Persist:

- Application settings.
- Workspace records.
- Selected Gemini model.
- Task history.
- Task plans.
- Approval requests.
- Tool execution records.
- Error records.

---

6. NON-FUNCTIONAL REQUIREMENTS

NFR-001: Security

The application must enforce owner authentication, workspace boundaries, credential protection, and tool authorization.

NFR-002: Reliability

The application should recover from temporary network failures and unexpected restarts.

NFR-003: Maintainability

The codebase should use modular services and clear interfaces.

NFR-004: Observability

Important operations must be logged with timestamps and task identifiers.

Sensitive credentials must never be logged.

NFR-005: Performance

The Telegram bot should remain responsive while long-running tasks execute in the background.

NFR-006: Extensibility

New tools and supported Gemini capabilities should be addable without redesigning the entire system.

---

7. SYSTEM ARCHITECTURE

7.1 High-Level Architecture

+-------------------------+
|       Telegram          |
|                         |
| Messages / Keyboards    |
+------------+------------+
             |
             v
+-------------------------+
|     Telegram Layer      |
|                         |
| Authentication          |
| Command Handlers         |
| Callback Handlers        |
| Message Formatting       |
+------------+------------+
             |
             v
+-------------------------+
|    Application Layer    |
|                         |
| Task Manager             |
| Workspace Manager        |
| Approval Manager         |
| Configuration Manager    |
+------------+------------+
             |
             v
+-------------------------+
|       Agent Engine      |
|                         |
| Context Builder          |
| Planner                  |
| Gemini Orchestrator      |
| Tool Dispatcher          |
| Result Evaluator         |
+------+-------------+----+
       |             |
       v             v
+-------------+  +----------------+
| Gemini API  |  | Tool Executor  |
|             |  |                |
| Model Calls |  | File Tools     |
| Responses   |  | Search Tools   |
| Tool Calls  |  | Shell Tools    |
+-------------+  +-------+--------+
                         |
                         v
                 +---------------+
                 | Local Project |
                 | Workspace     |
                 +---------------+

       +-------------------------+
       |       SQLite            |
       | Tasks / Plans / Logs    |
       | Settings / Approvals    |
       +-------------------------+

7.2 Architectural Layers

Presentation Layer

Responsible for Telegram interaction.

Application Layer

Coordinates tasks, workspaces, approvals, and configuration.

Agent Layer

Handles reasoning, planning, tool selection, and result evaluation.

Infrastructure Layer

Provides Gemini API access, database access, filesystem operations, and subprocess execution.

Security Layer

Enforces permissions, owner authentication, workspace restrictions, and audit logging.

7.3 Main Execution Flow

1. Owner sends a request through Telegram.
2. Bot authenticates the owner.
3. Application identifies the active workspace.
4. Task Manager creates a task.
5. Agent Engine builds the context.
6. Gemini receives the task and available tool descriptions.
7. Gemini returns a plan or requests information.
8. Plan is shown to the user.
9. User approves or rejects the plan.
10. Agent requests tools as necessary.
11. Approval Manager checks each tool call.
12. Tool Executor executes authorized operations.
13. Results are returned to Gemini.
14. Agent evaluates the result.
15. Agent continues, requests clarification, or finishes.
16. Final report is sent through Telegram.
17. Task state is persisted.

---

8. TECHNOLOGY STACK

The following is the proposed baseline. Verify current SDK APIs and package compatibility during implementation.

Component| Technology
Language| Python 3.11+
Telegram Bot| aiogram 3
Gemini API| Official google-genai SDK
Data Validation| Pydantic v2
Database| SQLite
ORM| SQLAlchemy 2 async
SQLite Driver| aiosqlite
Migrations| Alembic
Credential Storage| OS keyring
Testing| pytest
Async Testing| pytest-asyncio
Linting| Ruff
Type Checking| mypy or pyright
Configuration| pydantic-settings
Logging| Python logging

8.1 Dependency Principles

- Pin tested dependency versions.
- Avoid unnecessary dependencies.
- Keep provider-specific logic isolated.
- Use asynchronous interfaces for Telegram and long-running tasks.
- Do not rely on undocumented SDK behavior.

---

9. PROJECT STRUCTURE

Proposed source layout:

gemini-coder/
|
|-- README.md
|-- pyproject.toml
|-- .env.example
|-- .gitignore
|
|-- alembic.ini
|-- alembic/
|
|-- data/
|   |-- .gitkeep
|
|-- logs/
|   |-- .gitkeep
|
|-- src/
|   |-- gemini_coder/
|       |
|       |-- __init__.py
|       |-- main.py
|       |-- config.py
|       |
|       |-- telegram/
|       |   |-- bot.py
|       |   |-- middleware.py
|       |   |-- keyboards.py
|       |   |-- handlers/
|       |       |-- start.py
|       |       |-- settings.py
|       |       |-- models.py
|       |       |-- workspaces.py
|       |       |-- tasks.py
|       |       |-- approvals.py
|       |
|       |-- application/
|       |   |-- task_manager.py
|       |   |-- workspace_manager.py
|       |   |-- approval_manager.py
|       |   |-- config_manager.py
|       |
|       |-- agent/
|       |   |-- engine.py
|       |   |-- planner.py
|       |   |-- context.py
|       |   |-- orchestrator.py
|       |   |-- prompts.py
|       |   |-- schemas.py
|       |
|       |-- gemini/
|       |   |-- client.py
|       |   |-- auth.py
|       |   |-- models.py
|       |   |-- capabilities.py
|       |
|       |-- tools/
|       |   |-- registry.py
|       |   |-- dispatcher.py
|       |   |-- base.py
|       |   |-- filesystem.py
|       |   |-- search.py
|       |   |-- shell.py
|       |
|       |-- security/
|       |   |-- owner_auth.py
|       |   |-- path_guard.py
|       |   |-- command_policy.py
|       |   |-- secrets.py
|       |
|       |-- database/
|       |   |-- engine.py
|       |   |-- models.py
|       |   |-- repositories.py
|       |
|       |-- utils/
|           |-- logging.py
|           |-- formatting.py
|           |-- errors.py
|
|-- tests/
|   |-- unit/
|   |-- integration/
|   |-- security/
|   |-- fixtures/
|
|-- workspaces/
    |-- .gitkeep

---

10. TELEGRAM TUI / UX SPECIFICATION

Telegram is the only supported user interface in the initial release.

10.1 Main Menu

Use a persistent Reply Keyboard.

Suggested layout:

+----------------+----------------+
|  New Task      |  Workspace     |
+----------------+----------------+
|  Current Task  |  Task History  |
+----------------+----------------+
|  Gemini Model  |  Settings      |
+----------------+----------------+
|  Help          |  Status        |
+----------------+----------------+

10.2 Start Screen

When the owner sends "/start", display:

- Application name.
- Connection status.
- Selected Gemini model.
- Active workspace.
- Current execution mode.
- Main menu.

10.3 New Task Flow

1. Owner selects New Task.
2. Bot asks for a task description.
3. Owner submits a request.
4. Bot confirms the active workspace.
5. Task is created.
6. Agent inspects the project if needed.
7. Agent generates a plan.
8. Plan is displayed.
9. User approves or rejects.

10.4 Inline Approval Keyboard

Example:

Implementation Plan

Task: Add user authentication

1. Inspect existing authentication flow.
2. Add authentication service.
3. Add login endpoint.
4. Add tests.
5. Run relevant test suite.

Estimated files:
- src/auth.py
- src/routes.py
- tests/test_auth.py

[ Approve Plan ]
[ Reject Plan ]
[ Modify Plan ]

Plan approval only approves the plan.

Every tool invocation remains subject to its own authorization policy.

10.5 Tool Approval Message

Example:

Approval Required

Tool: filesystem.write_file

Target:
src/auth.py

Operation:
Create new file

Reason:
Implement authentication service.

[ Approve Once ]
[ Reject ]
[ View Details ]

10.6 Settings Menu

Settings should provide:

- Gemini API key configuration.
- Gemini model selection.
- Execution mode.
- Workspace selection.
- Runtime information.
- Credential replacement.
- Reset configuration.

10.7 Model Selection

Show discovered compatible models using an inline keyboard.

Example:

Select Gemini Model

[ Gemini Model A ]
[ Gemini Model B ]
[ Gemini Model C ]

[ Refresh Models ]
[ Back ]

The example names above are placeholders. Actual entries must come from model discovery.

10.8 Telegram Message Handling

Telegram has message size limitations.

The application should:

- Split long responses into safe chunks.
- Avoid sending raw enormous file contents.
- Provide summaries and optional file excerpts.
- Escape Markdown or HTML correctly.
- Handle expired callback queries.
- Avoid blocking Telegram event processing.

10.9 User Experience Principles

- Every operation should have a clear status.
- Every approval should explain what will happen.
- Destructive operations should be unmistakable.
- Long tasks should provide periodic progress updates.
- Errors should explain recovery steps.
- Sensitive values should never be echoed back.

---

11. GEMINI AUTHENTICATION AND MODEL MANAGEMENT

11.1 Authentication Design

Gemini authentication is configured entirely through Telegram.

The ".env" file must not contain the Gemini API key.

11.2 Initial Setup Flow

1. Owner opens the bot.
2. Bot checks whether Gemini credentials exist.
3. If missing, bot requests an API key.
4. Owner submits the key in private chat.
5. Application validates the key against the Gemini API.
6. Application stores the key securely.
7. Bot confirms successful configuration.
8. Bot retrieves available models.

11.3 Credential Storage

Preferred approach:

- OS keyring.
- Store only a credential reference in SQLite.
- Never store plaintext credentials in ordinary application settings.

Fallback:

- Encrypted local credential storage.
- Encryption key protected separately.
- Clear documentation of the security trade-offs.

Do not silently fall back to plaintext storage.

11.4 API Key Handling

- Never log the key.
- Never include it in exception messages.
- Never display it in Telegram.
- Never send it to the agent as ordinary prompt context.
- Support key replacement.
- Provide a way to clear stored credentials.

Telegram messages containing secrets should be deleted where the bot has permission, but deletion must not be treated as a guarantee that the secret was never retained by Telegram or other clients.

11.5 Model Discovery

The model manager should:

1. Request the available model list.
2. Inspect model metadata.
3. Filter unsupported models.
4. Check required generation capabilities.
5. Check tool/function calling compatibility where applicable.
6. Present compatible choices.
7. Persist the selected model.

11.6 Model Capability Abstraction

Do not hardcode a single model's capabilities.

Represent capabilities explicitly.

Example conceptual schema:

class ModelCapabilities:
    text_generation: bool
    function_calling: bool
    streaming: bool
    vision: bool
    input_token_limit: int | None
    output_token_limit: int | None

The exact fields should reflect metadata actually available from the current API.

11.7 Model Failure Handling

If the selected model becomes unavailable:

- Preserve the existing selection record.
- Notify the owner.
- Offer model refresh.
- Require explicit selection of a replacement.
- Do not silently change the model without informing the owner.

---

12. AGENT WORKFLOW AND PLANNING

12.1 Agent Responsibilities

The agent must:

- Understand the user's request.
- Inspect project context.
- Identify relevant files.
- Generate a structured plan.
- Request required approvals.
- Execute authorized tools.
- Evaluate tool results.
- Detect failures.
- Report completion.

12.2 Agent Loop

Conceptual loop:

START
  |
  v
Receive User Request
  |
  v
Create Task
  |
  v
Build Context
  |
  v
Call Gemini
  |
  v
Interpret Response
  |
  +---- Need Clarification? ---- Yes ---> Ask User
  |
  v
Plan Available?
  |
  +---- No ----> Continue Reasoning
  |
  v
Request Plan Approval
  |
  v
Plan Approved?
  |
  +---- No ----> Stop / Revise
  |
  v
Request Tool
  |
  v
Authorization Check
  |
  +---- Approval Required? ---- Yes ---> Wait for Owner
  |
  v
Execute Tool
  |
  v
Return Tool Result
  |
  v
Evaluate Result
  |
  +---- More Work? ---- Yes ---> Call Gemini
  |
  v
Verify Outcome
  |
  v
Generate Final Report
  |
  v
END

12.3 Structured Planning

Plans should be represented as structured data.

Conceptual example:

{
  "task": "Add user authentication",
  "summary": "Implement authentication for the application",
  "steps": [
    {
      "id": "step_1",
      "description": "Inspect existing project structure",
      "status": "pending"
    },
    {
      "id": "step_2",
      "description": "Implement authentication service",
      "status": "pending"
    },
    {
      "id": "step_3",
      "description": "Add tests",
      "status": "pending"
    }
  ],
  "risks": [
    "Existing routes may require compatibility changes"
  ],
  "requires_approval": true
}

12.4 Agent Context

Context may include:

- User request.
- Active workspace.
- Project structure.
- Relevant file excerpts.
- Previous tool results.
- Current plan.
- Completed steps.
- Relevant error messages.

Avoid sending the entire project to Gemini.

Use targeted context retrieval.

12.5 Context Management

- Limit file sizes.
- Truncate oversized tool results safely.
- Summarize old tool results where appropriate.
- Preserve important decisions.
- Track token usage when available.
- Handle model context limits.

12.6 Iteration Limits

Prevent infinite agent loops.

Configure:

- Maximum tool calls per task.
- Maximum reasoning iterations.
- Maximum task duration.
- Maximum output size.
- Maximum retry count.

The initial values should be configurable and conservative.

12.7 Final Report

A completed task should report:

- Summary of changes.
- Files created.
- Files modified.
- Commands executed.
- Tests executed.
- Test results.
- Remaining issues.
- Any action requiring manual follow-up.

Never claim a test passed unless it was actually executed and its result was verified.

---

13. TOOL SYSTEM

13.1 Tool Architecture

Tools must use a common interface.

Each tool should define:

- Name.
- Description.
- Input schema.
- Permission classification.
- Execution method.
- Output schema.
- Error handling.

13.2 Initial Tool Set

Filesystem Tools

- "list_directory"
- "read_file"
- "search_files"
- "create_file"
- "write_file"
- "delete_file"

Search Tools

- "search_text"
- "find_files"
- "inspect_project"

Shell Tools

- "run_command"
- "get_command_status"
- "terminate_command"

Workspace Tools

- "get_workspace_info"
- "list_workspaces"

13.3 Tool Classification

Tool| Classification| Default Policy
list_directory| Read-only| Automatic
read_file| Read-only| Automatic
search_files| Read-only| Automatic
search_text| Read-only| Automatic
inspect_project| Read-only| Automatic
create_file| Mutating| Approval
write_file| Mutating| Approval
delete_file| Destructive| Explicit approval
run_command| Execution| Approval
terminate_command| Execution| Approval or task-owner action

13.4 Tool Registry

Tools should be registered centrally.

The agent must only be able to invoke tools registered by the application.

Never dynamically execute arbitrary Python generated by Gemini.

13.5 Tool Validation

Before execution:

1. Validate input schema.
2. Validate task ownership.
3. Validate workspace scope.
4. Check operation policy.
5. Check approval state.
6. Execute.
7. Record result.
8. Return structured output.

---

14. SECURITY AND APPROVAL SYSTEM

14.1 Threat Model

Potential threats:

- Unauthorized Telegram users.
- Prompt injection in project files.
- Path traversal.
- Malicious shell commands.
- Accidental deletion.
- Credential exposure.
- Compromised dependencies.
- Malicious repository scripts.
- Unintended access to files outside the workspace.

14.2 Owner Authentication

Every incoming Telegram update must be checked against the configured owner ID.

Authorization must be enforced in middleware or a central security layer.

Handlers must not be the only security boundary.

14.3 Workspace Isolation

All filesystem paths must be resolved and validated against authorized workspace roots.

Reject:

- Parent-directory traversal.
- Unauthorized absolute paths.
- Symlinks escaping the workspace.
- Paths that resolve outside the allowed root.

Account for race conditions between validation and execution where practical.

14.4 Shell Security

Shell execution is inherently dangerous.

Initial implementation should:

- Require approval.
- Use argument arrays where possible.
- Avoid "shell=True".
- Apply execution timeouts.
- Capture output.
- Restrict working directory.
- Avoid inherited sensitive environment variables.
- Prevent access to unauthorized directories where possible.
- Record the exact command and its result.

A command allowlist may be useful but must not be considered a complete security boundary.

14.5 Approval Model

Approval is per tool invocation.

There are two distinct approval layers:

1. Plan approval.
2. Tool-action approval.

Plan approval does not grant blanket permission for future tools.

14.6 Approval Lifecycle

PENDING
   |
   +---- APPROVED ----> EXECUTABLE
   |
   +---- REJECTED ----> CANCELLED
   |
   +---- EXPIRED -----> EXPIRED

14.7 Approval Expiration

Approval requests should expire after a configurable period.

An expired approval must not be executable.

14.8 Full Agent Mode Requirements

Full Agent Mode must remain disabled until the following are implemented and tested:

- Filesystem isolation.
- Command sandboxing.
- Resource limits.
- Environment isolation.
- Audit logging.
- Recovery behavior.
- Explicit user enablement.

Full Agent Mode must never mean unrestricted host access.

14.9 Audit Logging

Record:

- User request.
- Task ID.
- Tool name.
- Tool arguments with secrets redacted.
- Approval decision.
- Execution timestamp.
- Execution result.
- Error details.

---

15. DATABASE DESIGN

Use SQLite with SQLAlchemy 2 async and Alembic migrations.

15.1 Tables

settings

Stores application settings.

Suggested fields:

- id
- key
- value
- created_at
- updated_at

Do not store plaintext Gemini credentials here.

workspaces

Stores registered project directories.

Suggested fields:

- id
- name
- path
- is_active
- created_at
- updated_at

tasks

Stores task records.

Suggested fields:

- id
- title
- user_request
- workspace_id
- status
- execution_mode
- selected_model
- created_at
- updated_at
- completed_at
- error_message

plans

Stores generated implementation plans.

Suggested fields:

- id
- task_id
- plan_json
- status
- approved_at
- created_at

approvals

Stores approval requests.

Suggested fields:

- id
- task_id
- tool_call_id
- approval_type
- description
- arguments_json
- status
- requested_at
- expires_at
- decided_at

tool_executions

Stores tool execution history.

Suggested fields:

- id
- task_id
- tool_name
- arguments_json
- result_json
- status
- exit_code
- started_at
- completed_at

conversations

Stores conversation metadata.

Suggested fields:

- id
- task_id
- role
- content
- created_at

Sensitive credentials must not be included in conversation records.

15.2 Database Rules

- Use migrations.
- Add foreign keys.
- Add useful indexes.
- Use transactions for state changes.
- Persist approval decisions.
- Avoid storing unnecessary large file contents.
- Redact sensitive values before persistence.

15.3 Initial Concurrency Constraint

Only one active coding task is allowed.

Enforce this in application logic and, where practical, database constraints.

---

16. TASK AND AGENT STATE MACHINES

16.1 Task States

CREATED
   |
   v
ANALYZING
   |
   v
PLANNING
   |
   v
AWAITING_PLAN_APPROVAL
   |
   v
EXECUTING
   |
   +----> AWAITING_TOOL_APPROVAL
   |             |
   |             v
   |         EXECUTING
   |
   +----> VERIFYING
                 |
                 v
             COMPLETED

Additional terminal states:

- REJECTED
- FAILED
- CANCELLED
- INTERRUPTED

16.2 State Transition Rules

- Invalid transitions must be rejected.
- Every transition must be persisted.
- Every transition should include a timestamp.
- Restart recovery must inspect incomplete tasks.
- An interrupted shell process must not automatically be assumed successful.

16.3 Restart Recovery

On application startup:

1. Load incomplete tasks.
2. Identify pending approvals.
3. Expire outdated approvals.
4. Inspect interrupted executions.
5. Mark uncertain operations as interrupted.
6. Notify the owner.
7. Allow safe recovery or cancellation.

---

17. IMPLEMENTATION ROADMAP

Phase 1: Project Foundation

Tasks:

- Create Python project.
- Configure dependencies.
- Add application entry point.
- Add environment configuration.
- Add logging.
- Initialize SQLite.
- Add migrations.
- Add basic tests.

Deliverable:

A runnable Python application skeleton.

Phase 2: Telegram Bot

Tasks:

- Configure aiogram.
- Create bot initialization.
- Implement owner authentication.
- Add persistent reply keyboard.
- Add callback handling.
- Add status and help commands.

Deliverable:

A secure Telegram interface.

Phase 3: Gemini Integration

Tasks:

- Integrate official Gemini SDK.
- Implement credential validation.
- Implement secure credential storage.
- Implement model discovery.
- Implement model selection.
- Implement basic text generation.

Deliverable:

Gemini accessible through Telegram.

Phase 4: Workspace Management

Tasks:

- Register workspace.
- Select active workspace.
- Implement path guard.
- Implement directory listing.
- Implement file reading.
- Implement project inspection.

Deliverable:

Read-only project exploration.

Phase 5: Agent Planning

Tasks:

- Create agent engine.
- Create context builder.
- Define structured plan schema.
- Implement plan generation.
- Implement plan approval.
- Persist plans.

Deliverable:

Agent capable of generating actionable plans.

Phase 6: Tool Execution

Tasks:

- Implement tool registry.
- Implement dispatcher.
- Implement filesystem writes.
- Implement approval manager.
- Implement shell execution.
- Add tool execution audit logs.

Deliverable:

Controlled coding execution.

Phase 7: Verification

Tasks:

- Add test execution support.
- Add result evaluation.
- Add completion reports.
- Add task cancellation.
- Add restart recovery.

Deliverable:

Complete coding workflow.

Phase 8: Hardening

Tasks:

- Security testing.
- Failure testing.
- Credential handling review.
- Resource limits.
- Improved logging.
- Documentation.
- Full Agent Mode readiness assessment.

Deliverable:

Stable initial release.

---

18. TESTING STRATEGY

18.1 Unit Tests

Test:

- Configuration parsing.
- Owner authentication.
- Path validation.
- Model filtering.
- Plan schema validation.
- Approval state transitions.
- Tool input validation.
- Task state transitions.

18.2 Integration Tests

Test:

- Telegram handler flows.
- Gemini API client with mocked responses.
- Database persistence.
- Workspace registration.
- Tool execution.
- Approval lifecycle.

18.3 Security Tests

Test:

- Unauthorized Telegram user rejection.
- Path traversal rejection.
- Symlink escape rejection.
- Unapproved write rejection.
- Unapproved shell command rejection.
- Credential redaction.
- Prompt injection resistance.
- Expired approval rejection.

18.4 End-to-End Tests

Example scenario:

1. Start application.
2. Owner opens Telegram bot.
3. Owner configures Gemini key.
4. Bot discovers models.
5. Owner selects a model.
6. Owner registers a project.
7. Owner requests code inspection.
8. Agent generates a plan.
9. Owner approves the plan.
10. Agent requests a file modification.
11. Owner approves the modification.
12. Agent writes the file.
13. Agent runs an approved test command.
14. Agent reports results.

18.5 Failure Tests

Test:

- Gemini API unavailable.
- Invalid API key.
- Model unavailable.
- Telegram network failure.
- Database error.
- Application restart during task.
- Subprocess timeout.
- Malformed tool arguments.
- Unexpected Gemini response.

18.6 Test Commands

Expected developer commands:

pytest
ruff check .
ruff format --check .

Type checking should also be configured and run in CI or the local development workflow.

---

19. OPERATIONS AND DEPLOYMENT

19.1 Runtime Requirements

- Python 3.11 or newer.
- Internet connection for Telegram and Gemini API.
- Local filesystem access.
- SQLite support.
- OS keyring support recommended.

19.2 Installation

Example:

git clone <repository-url>
cd gemini-coder

python -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -e .

19.3 Environment Configuration

Create ".env":

TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_OWNER_ID=your_telegram_user_id

APP_ENV=development
LOG_LEVEL=INFO

DATABASE_URL=sqlite+aiosqlite:///./data/gemini_coder.db

DEFAULT_EXECUTION_MODE=approval
MAX_ACTIVE_TASKS=1

Gemini API key must not be included in this file.

The selected Gemini model is managed through Telegram and persisted by the application.

19.4 Startup

Example:

python -m gemini_coder.main

The exact package invocation should match the final packaging configuration.

19.5 Shutdown

On shutdown:

- Stop accepting new tasks.
- Persist active state.
- Stop background workers safely.
- Terminate or record running subprocesses.
- Close database connections.
- Close Telegram sessions.

19.6 Backup

Back up:

- SQLite database.
- Application configuration.
- Workspace data where appropriate.

Credential backups must follow the security properties of the chosen credential storage system.

---

20. CONFIGURATION

20.1 Environment Variables

Variable| Required| Purpose
TELEGRAM_BOT_TOKEN| Yes| Telegram bot authentication
TELEGRAM_OWNER_ID| Yes| Authorized owner
APP_ENV| No| Runtime environment
LOG_LEVEL| No| Logging verbosity
DATABASE_URL| No| Database connection
DEFAULT_EXECUTION_MODE| No| Initial execution mode
MAX_ACTIVE_TASKS| No| Concurrency limit

20.2 Telegram-Managed Settings

- Gemini API key.
- Selected Gemini model.
- Active workspace.
- Execution mode.
- Approval timeout.
- Agent iteration limit.
- Tool-call limit.

20.3 Configuration Validation

At startup:

- Validate required environment variables.
- Validate Telegram token presence.
- Validate owner ID.
- Initialize database.
- Initialize credential manager.
- Check Gemini configuration status.
- Display actionable errors when configuration is incomplete.

---

21. ERROR HANDLING

21.1 Error Categories

- TelegramError
- AuthenticationError
- GeminiAuthenticationError
- GeminiAPIError
- ModelUnavailableError
- WorkspaceError
- PathSecurityError
- ToolValidationError
- ApprovalRequiredError
- ToolExecutionError
- DatabaseError
- TaskCancelledError
- TaskTimeoutError

21.2 Error Handling Principles

- Do not expose stack traces to Telegram users.
- Log technical details locally.
- Redact credentials.
- Preserve task state.
- Provide a concise user-facing explanation.
- Provide a recovery action where possible.

21.3 Retry Policy

Retry only operations that are safe to retry.

Examples:

- Temporary Gemini network failure: retry with bounded backoff.
- Telegram network failure: retry delivery where safe.
- File write failure: do not blindly repeat without checking state.
- Shell command failure: do not automatically rerun destructive commands.

---

22. ACCEPTANCE CRITERIA

The initial release is considered functional when all of the following are satisfied.

Telegram

- [ ] Bot starts successfully.
- [ ] Owner authentication works.
- [ ] Unauthorized users are rejected.
- [ ] Main keyboard works.
- [ ] Task messages can be submitted.
- [ ] Approval callbacks work.

Gemini

- [ ] API key can be entered through Telegram.
- [ ] API key validation works.
- [ ] API key is stored securely.
- [ ] API key is not stored in ".env".
- [ ] Models are discovered dynamically.
- [ ] Owner can select a model.
- [ ] Selected model persists across restarts.

Workspace

- [ ] Workspace registration works.
- [ ] Workspace switching works.
- [ ] Directory listing works.
- [ ] File reading works.
- [ ] Path traversal is rejected.

Agent

- [ ] Agent can interpret a coding request.
- [ ] Agent can inspect a project.
- [ ] Agent can generate a structured plan.
- [ ] Plan approval works.
- [ ] Agent can process tool results.
- [ ] Agent can generate a final report.

Security

- [ ] Writes require approval in Approval Mode.
- [ ] Shell commands require approval in Approval Mode.
- [ ] Plan approval is not blanket tool approval.
- [ ] Destructive actions require explicit approval.
- [ ] Credentials are redacted from logs.
- [ ] Tool executions are audited.

Persistence

- [ ] Tasks survive application restart.
- [ ] Approval states persist.
- [ ] Tool execution history persists.
- [ ] Interrupted tasks are handled safely.

Quality

- [ ] Unit tests pass.
- [ ] Integration tests pass.
- [ ] Security tests pass.
- [ ] Application documentation is complete.

---

23. ARCHITECTURE DECISION RECORDS (ADR)

ADR-001: Local Runtime

Decision: Run Gemini Coder locally.

Reason:

- User controls project files.
- No need to upload entire projects to a hosted coding platform.
- Local execution is appropriate for a personal coding agent.

Consequences:

- The host machine must remain available.
- Local security is critical.
- Runtime operations depend on local resources.

ADR-002: Native Gemini API

Decision: Use the official Google Gemini API through its Python SDK.

Rejected alternative: Wrapping Gemini CLI.

Reason:

- Direct API integration provides clearer control over authentication, model selection, request handling, and tool orchestration.
- Avoids requiring a separate CLI runtime.

ADR-003: Python

Decision: Use Python.

Reason:

- Mature async ecosystem.
- Good Telegram bot libraries.
- Strong filesystem and subprocess support.
- Suitable SDK availability.

ADR-004: Telegram as the Only UI

Decision: Telegram is the complete initial interface.

Reason:

- Remote access.
- Familiar interaction model.
- Buttons and callbacks can support approval workflows.
- No separate frontend is necessary.

ADR-005: Gemini Authentication Through Telegram

Decision: Enter the Gemini API key inside the private Telegram conversation.

Reason:

- Simple setup.
- No manual configuration file editing.
- Consistent user experience.

Security consequence:

- Credentials must be handled carefully.
- Never echo credentials.
- Delete credential messages where possible.
- Use secure local credential storage.

ADR-006: Model Selection Through Telegram

Decision: Discover and select models dynamically through Telegram.

Reason:

- Avoid hardcoded model identifiers.
- Allow users to select from currently available compatible models.
- Make model replacement straightforward.

ADR-007: SQLite Persistence

Decision: Use SQLite for the initial version.

Reason:

- Single-user workload.
- Simple deployment.
- No separate database server.
- Adequate for task and approval persistence.

ADR-008: Approval Mode as Default

Decision: Require approval for mutations and shell execution by default.

Reason:

- Coding agents can make unintended changes.
- Shell execution has significant security implications.
- Explicit user control is a core product requirement.

ADR-009: Plan Approval Is Not Tool Approval

Decision: Keep plan approval and individual tool approvals separate.

Reason:

- A plan may change during execution.
- Actual tool arguments may differ from the plan.
- Every sensitive operation must be independently authorized.

ADR-010: One Active Task Initially

Decision: Support one active coding task at a time.

Reason:

- Simplifies concurrency.
- Reduces filesystem conflicts.
- Simplifies Telegram progress reporting.
- Makes initial recovery logic easier.

ADR-011: Full Agent Mode Is Deferred

Decision: Full Agent Mode is not part of the initial safe operating baseline.

Reason:

- Unrestricted autonomous execution is dangerous.
- Sandboxing and isolation must be validated first.
- Approval Mode provides a safer initial product.

---

FINAL PRODUCT SUMMARY

Gemini Coder is a local, single-owner AI coding agent controlled entirely through Telegram.

Its initial architecture uses:

- Python as the application language.
- aiogram 3 for Telegram.
- The official Google Gemini API SDK.
- Dynamic model discovery.
- Telegram-based Gemini authentication.
- SQLite for persistence.
- OS keyring for credential storage.
- A modular agent and tool architecture.
- Approval-first execution.
- Per-tool authorization.
- Local workspace restrictions.

The initial release prioritizes a secure, reliable, and usable coding workflow over unrestricted autonomy.

The most important implementation rule: Gemini may reason and request actions, but the application—not Gemini—must enforce authorization and security.

---

END OF DOCUMENT

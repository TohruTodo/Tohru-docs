# Tohru — Product Philosophy & Development Guidelines

[English](product-guidelines.md) · [Tiếng Việt](product-guidelines.vi.md)

English is the default document. The Vietnamese text is the original source,
kept for cross-checking.

## 1. Product Vision

Tohru aims to be a space for capturing and managing the intentions, tasks, and
information that users want to keep so they can act on them when needed.

Tohru does not aim to become a complex work management system with many
processes, metadata fields, and mandatory planning mechanisms.

Instead, Tohru focuses on three values:

- Capture quickly what users do not want to forget.
- Let content grow and become organized over time, according to real needs.
- Keep data under the user's control, independent of the application.

**Core philosophy: Capture first. Organize naturally. Own your data.**

## 2. Core Product Principles

### 2.1. Capture Before Organizing

Capture must be easier than organizing.

When an intention appears, the user should be able to save it immediately
without first thinking about:

- Which project it belongs to.
- What priority it has.
- When it must be completed.
- Which tags it needs.
- Which management process it belongs to.

A task can start with only a short title.

The user can add a description, context, checklist, or classification later.

**Development guidelines:**

- Reduce the number of required fields when creating a task.
- Prefer direct input with few steps.
- Do not require classification before saving.
- Support capture from many contexts, including while the user is using another
  application.
- Do not interrupt the flow of thought just to complete metadata.

### 2.2. Structure Only When Needed

Organization structure should grow from actual needs, not from a classification
system defined in advance.

Tohru uses the model:

`Group → Topic → Task`

Group represents a broad area of work. Topic represents a specific subject
inside a Group. Task is the unit of content and action.

A task does not have to belong to a Group or Topic.

There is no need to create structure before there is content to organize.

**Development guidelines:**

- Allow tasks to exist independently.
- Allow Groups and Topics to emerge from use.
- Do not force users to build a project hierarchy.
- Keep the structure simple and understandable.
- Add a new organization level only when a clear need exists.

### 2.3. Task Is a Flexible Unit of Intention

A task is not necessarily a job with a deadline or a defined execution process.

It can be:

- A simple action to remember.
- Something to check.
- An idea to test.
- Something to learn about.
- A plan with no defined way to execute it.
- A job that can grow into more complex content.

A task can stay a single short line forever. It can also grow into a Markdown
document with a description, checklist, links, and more context.

Do not force every task to become a project or a long document.

**Development guidelines:**

- Keep a task simple when the content is simple.
- Allow content to expand when needed.
- Do not impose complex structure on a small task.
- Support Markdown as a natural means of expression.
- Distinguish the task done state from checklist state inside the content.

### 2.4. Filesystem Is the Foundation

Tohru data is Markdown files organized in a filesystem and managed with Git.

The application should not be the only place that can read, edit, or interpret
the data.

Structure in the application must reflect structure in the data outside it.

| In the application | In the filesystem |
| --- | --- |
| Group | Directory |
| Topic | Subdirectory |
| Task | Markdown file |
| Done | `_done/` |
| Archived | `_archived/` |
| Manual order | `_order.json` |
| Task content | Markdown body |
| Task identity | Stable ID in frontmatter and filename |

**Development guidelines:**

- Prefer open and common file formats.
- Data must be readable with external tools.
- Do not depend on a proprietary database to interpret task content.
- Limit private metadata that only the application understands.
- Keep the folder structure predictable.
- Make sure that actions in the app have a corresponding meaning in the
  filesystem.
- Do not lose data when the user moves to another tool.

### 2.5. User Owns the Data

Data belongs to the user, not to the service.

Tohru acts as a tool for interacting with data, not as a platform that owns the
data.

Git stores change history, backups, and synchronization between devices.

**Development guidelines:**

- Do not require an account or a proprietary server to access data.
- Do not lock data into a private format.
- Do not fetch, pull, or push automatically before the user requests it. Local
  commits when a task is saved preserve data; they are not network
  synchronization.
- Keep control of commit, fetch, pull, push, and conflict handling.
- Do not silently overwrite or discard user changes.
- Prefer recoverability and transparency of data.

### 2.6. Application Is a View Over User-Owned Files

Tohru should be seen as a convenient interface for interacting with the data
store, not as a system separate from the filesystem.

Users can work with the same data through Tohru, a Markdown editor, a file
manager, or a Git client.

**Development guidelines:**

- Keep the organization inside the app consistent with the filesystem.
- Do not create organization concepts that cannot be represented outside the
  application without a clear reason.
- Support external data edits.
- Handle external changes safely.
- Detect invalid data and avoid moving or deleting it on your own.
- Document the file structure and data conventions.

## 3. Interaction & UX Principles

### 3.1. Minimize Friction

Every capture action should have as few steps as possible.

Prefer:

- Quick Add.
- Quick Task Overlay.
- Automatic draft saving.
- Title first, description later.
- Direct actions on the task list.

Do not turn task creation into a form-filling process.

### 3.2. Progressive Organization

Users can organize data gradually.

A task can go through:

`Capture → Add Context → Organize → Act → Complete`

But this is not a mandatory workflow.

Users can skip any step. A captured task can be completed immediately without
classification or extra information.

### 3.3. Flexible, Not Workflow-Driven

Tohru should not impose a specific work management method.

Users can use Tohru in their own way:

- Capture-first.
- Personal task management.
- Part of GTD.
- Personal work management with PARA.
- Just-in-time task management.
- Capturing intentions with no clear way to execute them.

Tohru provides foundational structure and does not require users to follow a
methodology.

### 3.4. Calm and Predictable Interaction

The interface should prioritize clarity and predictability.

- Do not add unnecessary warnings or notifications.
- Do not turn every task into a problem that needs optimization.
- Do not pressure users to update status constantly.
- Do not create completion pressure through unnecessary gamification.
- Prefer direct actions and understandable feedback.

## 4. Organization Principles

### 4.1. Keep the Hierarchy Shallow

The default structure should stay:

`Group → Topic → Task`

Do not expand it into arbitrary folder depths without a clear need.

A shallow structure helps users understand, browse, and manage data outside the
application.

### 4.2. Avoid Mandatory Metadata

Do not require attributes such as:

- Priority.
- Deadline.
- Reminder.
- Tags.
- Context.
- Project.

Minimum technical metadata for identity and ordering (`id`, `title`, `created`,
`updated`) is required. Work-management attributes such as priority, deadline,
or tags are not.

Add only attributes that genuinely help the core experience.

Every new metadata field must be evaluated for input cost, representability in
Markdown, and compatibility with external tools.

### 4.3. Preserve Simple Tasks

Do not create secondary concepts such as subtask, project, or workflow just to
make the system look complete.

If the user only needs to write:

`Buy coffee`

then that task should stay that simple.

## 5. Technical Development Principles

### 5.1. Data Integrity First

Data correctness matters more than short-term convenience.

- Stable task ID.
- File paths with clear conventions.
- Consistent frontmatter.
- Relative links maintained when a task moves.
- No silent overwrite of external changes.
- When duplicate or invalid data must be handled, prefer keeping the newest
  valid copy and avoid deleting data before the correct copy is known.
- Mechanisms to detect and handle invalid data.

### 5.2. Filesystem Compatibility

Every data structure change must consider:

- Readability in a Markdown editor.
- Manageability with a file manager.
- Version control with Git.
- Compatibility with existing data.
- Recoverability when the user edits by hand.

### 5.3. Explicit Synchronization

Synchronization must be transparent and controlled by the user.

- No automatic push or pull in the background.
- Show clearly which changes need synchronization.
- Do not perform destructive operations without protection.
- Conflicts must be resolved explicitly.
- Keep data from both sides when a conflict occurs.

### 5.4. Incremental Evolution

Prefer incremental improvements over continuous expansion of the system.

Every change must keep compatibility with the current data store or include a
clear migration plan.

## 6. Feature Evaluation Framework

Before developing a new feature, evaluate these questions:

1. Does the feature help users capture or find intentions more easily?
2. Does it increase the number of actions or mandatory decisions?
3. Does it require users to organize data before they can use it?
4. Does it make the data structure more complex?
5. Can it be represented and managed outside Tohru?
6. Does it increase dependence on the application or a proprietary service?
7. Does it solve a real need, or does it only add a feature to keep up with
   other applications?

A feature should be prioritized when it improves the core experience without
weakening the foundational principles.

### Feature Priority

#### **Core**

- Quick capture.
- Markdown editing.
- Group / Topic organization.
- Search.
- Done / Archive.
- File-based storage.
- Git synchronization.
- Data integrity.

#### **Supporting**

- Better navigation.
- Improved task discovery.
- Markdown enhancements.
- External editing compatibility.
- Faster bulk operations.
- Optional reminders when justified by actual usage.

#### **Carefully Considered**

- Complex project management.
- Multiple mandatory metadata fields.
- Deep folder hierarchies.
- Automated scheduling.
- Team collaboration systems.
- Features that require proprietary cloud infrastructure.

Features in the last group are not absolutely forbidden, but they must prove
their value and their fit with the product direction.

## 7. Non-Goals

Tohru does not aim to become:

- An enterprise project management system.
- A comprehensive scheduling and time management tool.
- A team collaboration platform.
- A multi-dimensional note database.
- A productivity system that imposes a workflow.
- A cloud service where data is accessible only through the application.

Tohru can support part of the needs in these areas, but it must not trade its
core identity to compete directly with them.

## 8. Product Decision Principle

When two design choices conflict, prioritize in this order:

1. Data ownership and integrity.
2. Ease of capture.
3. Simplicity of organization.
4. Filesystem compatibility.
5. Predictable interaction.
6. Additional productivity capabilities.

Not every useful feature belongs in Tohru.

A good feature must not only solve the problem. It must solve the problem in a
way that fits the product philosophy.

## 9. Product Philosophy in One Statement

**Tohru is a lightweight, file-based task manager that helps people capture
intentions with minimal friction, organize them naturally over time, and retain
complete ownership of their data.**

Tohru does not require users to know in advance how to organize their life and
work.

They only need to record what matters. Structure can form later, when the need
appears.

The application should make working with personal data easier, without making
that data dependent on the application.

License: [CC BY-SA 4.0](../LICENSE).

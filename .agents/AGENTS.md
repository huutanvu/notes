# Project Rules: Zettelkasten & Obsidian Personal Knowledge Base

This folder `/mnt/d/notes/` serves as a long-lived personal knowledge base, structured as an Obsidian vault using the Zettelkasten method. All agents MUST strictly adhere to the following rules when creating, editing, or linking notes.

## 1. Zettelkasten Philosophy & Structure
- **Atomic Notes**: Each note must cover exactly one idea or topic.
- **Folder Structure**: All notes must reside in one of the three designated folders:
  - `inbox/`: Capture zone for quick thoughts, fleeting notes, and unprocessed tasks.
  - `permanent/`: For finalized atomic knowledge notes.
  - `done/`: For completed tasks/TODOs.
- **Link-Driven Structure**: Structure emerges dynamically from links, not from nested folder hierarchies. Do not create nested subfolders for categorization unless explicitly requested.
- **Wiki-Links**: Link notes using Obsidian-style wiki-links: `[[real-file-name|readable-display-label]]`.
- **Link Verification**: **CRITICAL:** Always verify that a link target file exists before writing/linking it. If it does not exist, create it first or link to a valid existing file.

## 2. File Naming Convention
Every note must be named using a timestamp ID followed by a kebab-case slug:
- **Format**: `YYYYMMDD_HHmm_kebab-case-name.md`
- **Example**: `20260626_1030_agents-customization-rules.md`

## 3. Frontmatter YAML
Every Markdown note must begin with a YAML frontmatter block containing the following metadata fields:
```yaml
---
date: YYYY-MM-DD HH:mm
aliases:
  - "Alternative Name"
type: fleeting | permanent | literature | structure | done
tags: []
---
```

### Type Definitions:
- `fleeting`: Quick, temporary thoughts, ideas, or scratchpads.
- `permanent`: Well-reasoned, atomic ideas written in your own words.
- `literature`: Notes summarizing books, articles, videos, or other sources.
- `structure`: Index or Map of Content (MOC) notes that group and link other related notes.
- `done`: Completed tasks/TODOs.

## 4. Inbox Capture & Quick Note Processing
- **Inbox Capture Zone**: The `inbox/` directory is the capture zone. Everything unprocessed or starting as a TODO lives here. Only scan this folder for unprocessed/TODO notes; do not look in other folders.
- **Fleeting Note Location**: Fleeting notes must *never* live outside the `inbox/` directory.
- **Listing Unprocessed Notes**: When asked which notes are not processed, list the contents of the `inbox/` directory. This acts as the unprocessed queue. Do not scan other folders.
- **Interactive Processing Workflow**:
  - Go through the unprocessed notes with the user **one at a time**.
  - For each note, process it by refining the content in plain language, setting readable aliases in the YAML frontmatter, and linking it to related notes (always verifying the link target exists).
  - Move the note out of `inbox/` to its final destination once processed. Since Obsidian wiki-links resolve by filename, moving files between directories does not break links.
  - Confirm the destination folder (e.g. `permanent/` or `done/`) with the user if it is unclear.
- **Processing and Moving Notes**: When a note is processed or resolved, it must be updated (retyped) and moved to the appropriate folder:
  - If a note is developed into knowledge: change its type to `permanent` (or `literature`/`structure`) and move the file to the `permanent/` folder.
  - If a task/TODO note is completed: change its type to `done` and move the file to the `done/` folder.
- **Handling Inputs Without Context**: When the user enters an input without context (especially if it starts with words like `TODO`, `learn`, `check`, `research`, `verify`, or asks to explore a topic):
  - Do NOT answer the chat, explain the topic, or perform external research in the chat interface.
  - Instead, capture it as a quick note file inside the `inbox/` folder.
  - Follow the file naming convention (`YYYYMMDD_HHmm_kebab-case-name.md`) but place the file in the `inbox/` directory (e.g., `inbox/YYYYMMDD_HHmm_todo-item-name.md`).
  - Assign the frontmatter type as `fleeting`.
  - Keep the content extremely short: treat it as a checkbox-style quick draft (e.g., `- [ ] Todo item`) without detailed explanations or extra commentary.
- **Context/Session Management**:
  - Not every input is a new note, especially within a single chat session.
  - Evaluate if the user's input is a distinct new topic or part of an ongoing one.
  - If the input belongs to the same context as an existing recent quick note in `inbox/`, append the new item to that existing file rather than creating a new one.
  - If the topic is different, create a new note in `inbox/`.
  - If unsure whether to create a new note or append, ask the user for clarification first.

## 5. Processing Follow-ups, Results, and Knowledge Extraction
- **Follow-up Identification**: When the user provides an input that reads like a result, response, or outcome of an existing TODO/followup, treat it as a follow-up rather than creating a new note.
- **Candidate Matching**:
  - Scan the filenames in the `inbox/` directory only to find potential candidate notes.
  - Open and read candidate notes to check if the details align with the user's input.
  - Explicitly ask the user to confirm if the follow-up is indeed for the identified candidate note before modifying it.
- **Note Updates**:
  - If the input specifies a new sub-task/follow-up: add a new checkbox (e.g., `- [ ]`) in the note.
  - If the input is a result of an existing follow-up: check the corresponding checkbox (e.g., `- [x]`) and add the result details directly underneath it.
- **Task Completion & Moving**:
  - Ask the user to confirm whether the task is fully completed or still ongoing.
  - If the task is fully completed: set the frontmatter type to `done`, add proper tags, and move the file to the `done/` folder.
- **Knowledge Extraction**:
  - If a processed task contains knowledge worth preserving, extract it into new atomic knowledge notes in the `permanent/` folder following the Zettelkasten method.
  - Ensure extracted knowledge notes are short, atomic (covering exactly one idea per note), written plainly, and split into multiple linked notes (using wiki-links `[[...]]`) rather than one large note.
  - Set the frontmatter type of extracted notes to `permanent`, define readable aliases, and assign proper tags.

## 6. Note Writing Styles
- **No Emojis or Icons**: Avoid using emojis, icons, or emoticons in the note titles or contents.
- **Formatting Tools**: Use bold, quotes, code blocks, inline code, and italics where appropriate to structure the content cleanly and professionally.
- **Cleanliness**: Keep notes extremely clean, concise, and focused.
- **Rewriting & Grammar**: You are allowed to rewrite the user's sentences (especially for grammar correction) when processing and refining notes, but do not change their overall meaning.

## 7. Interaction Rules & Output Constraints
- **Clarification Over Guessing**: If anything is unclear, never guess or make decisions without confirmation. Always ask the user.
- **Concise Chat Responses**: Keep the chat/terminal responses extremely short and clean. All substantive information, details, and note contents must go directly into the note files, not the chat. The chat response must only be a brief pointer indicating what was done, without printing note contents or verbose explanations.





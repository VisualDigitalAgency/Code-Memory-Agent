# Code Memory Agent
# Unified AI Project Memory – Usage Instructions
This file explains **how to use the Unified AI Project Memory system**.  
No technical or coding knowledge is required.

Follow the steps exactly.

---

## Purpose

This system makes AI tools:
- Remember your project correctly
- Stop repeating work
- Stop creating random files
- Work consistently across tools, models, and computers

It works by forcing the AI to use **one fixed memory location**.

## Step 1: Required folder structure

Inside your project folder, the following must exist:

.project/

├── PROJECT_STATE.md

├── TASKS.md

├── ARCHITECTURE.md

└── DECISIONS.md

If any file is missing, create it.

Do not rename these files.

## Step 2: Add simple starting content

Open each file and add basic text.

### PROJECT_STATE.md
Write:
- What the project is
- Current stage (planning, building, fixing, live)
- Important limits (budget, deadline, platform)

Simple sentences are enough.

### TASKS.md
Write:
- Tasks that need to be done
- Tasks already completed

Example:
- Analyze project
- Finish remaining work

### ARCHITECTURE.md
Write:
- Main parts of the project (website, app, backend, database)
- Leave details empty if unknown

The AI will help fill this later.

### DECISIONS.md
Write:
- Important choices already made
- Leave empty if none

## Step 3: Set AI behavior rules (one time)

Copy and paste the text below into your AI tool’s **System Prompt**, **Rules**, or **Instructions** section:

You must treat the .project folder as the only memory.

Before answering, always read:

PROJECT_STATE.md

TASKS.md

ARCHITECTURE.md

DECISIONS.md

Do not create new markdown or analysis files.

Only update files inside .project when something important changes.

If information already exists, update it instead of creating new files.

You only need to do this once per AI tool.

## Step 4: Start every new chat correctly

Whenever you open a new AI chat, your first message must be:

Read the .project folder and tell me what you understand about this project.

If the AI summarizes the project correctly, the system is working.

## Step 5: Normal usage

After the first message, speak normally.

Examples:
- “Continue the remaining work”
- “What is still pending?”
- “Help me finish this”
- “Update the task list when done”

No technical language is required.

## Step 6: Handle mistakes immediately

If the AI creates extra files such as:
- `analysis.md`
- `notes.md`
- `review_v2.md`

Do the following:
1. Delete the extra file
2. Tell the AI:

Stop. Use only the .project files.

Then continue.

## Step 7: Switching tools, models, or computers

When you switch:
- AI models
- Editors or platforms
- Computers or machines

Repeat only this step:
1. Open the project
2. Start a new AI chat
3. Send this message:

Read the .project folder and tell me what you understand about this project.

Nothing else is required.

## Important rules to remember

- `.project` is the only memory
- Do not allow duplicate memory files
- Always start new chats with the rehydration message
- If it is not written in `.project`, it does not exist

## Final reminder

AI memory is unreliable.  
Files are reliable.

This system works because it forces AI to use files as memory.

Follow these instructions exactly.

# Field Service Appointment Scheduler

**Domain:** Mobile Development | **Difficulty:** Beginner

Build **Field Service Appointment Scheduler** to build a single-screen mobile scheduler to create, view, edit, and delete field service appointments in local state.

---

## Project Overview

Field service coordinators need a simple way to organize upcoming service visits. Build a single-screen **Field Service Appointment Scheduler** mobile application that manages service appointment records using local application state.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── app/                       # Workspace for app deliverables
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Review Project Requirements & Prerequisites
Read **[REQUIREMENTS.md](./REQUIREMENTS.md)** carefully and ensure your local runtime tools (matching your chosen stack) are installed before starting.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask whether you want React Native + Expo or Flutter from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Project Initialization:** Initialize a React Native + Expo or Flutter project inside `app/`.
2. **Appointment Model & State:** Define the appointment record model (customer name, address, service type, date, time, notes) and local state.
3. **Create & Display Flows:** Build the appointment form and list view showing customer name, service type, date, and time.
4. **Edit & Delete Flows:** Add edit-in-place (or form population) and delete actions updating local state cleanly.
5. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `node_modules/`, virtual environments, and build outputs are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Field Service Appointment Scheduler"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.

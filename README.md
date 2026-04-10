# MMS Tools & AI Registry 🛠️

Welcome to the central repository for the **MMS Documentation Team’s** automation scripts, AI prompts, and configurations. This repo serves as our collective "brain" to streamline how we write, lint, and optimize our AsciiDoc content.

## 🎯 Purpose
The goal of this repo is to minimize manual effort and ensure consistency across our documentation by sharing:
* **AI Prompts:** Structured templates for LLMs (ChatGPT, Claude, etc.) to help with drafting, summarizing, or refactoring.
* **Vale Configurations:** Rules and custom vocabularies for our automated linting.
* **Scripts:** Python, Bash, or Node scripts for bulk file processing or API interactions.
* **Workflow Guides:** How-tos for integrating tools like CodeRabbit into our PR process.

---

## 📂 Repository Structure

| Folder | Content |
| :--- | :--- |
| `/prompts` | System and user prompts for AI-assisted writing/editing. |
| `/scripts` | Automation tools for AsciiDoc manipulation or repo maintenance. |
| `/vale` | Custom styles, vocab lists, and `.vale.ini` templates. |
| `/configs` | Settings for CodeRabbit, GitHub Actions, and other integrations. |

---

## 🚀 Getting Started

### 1. Using AI Prompts
Before using a prompt in production, check the `/prompts` folder. We categorize prompts by task (e.g., `refactor-to-active-voice.md`, `summarize-release-notes.md`).

### 2. Running Validation
To run our local linting suite:
1. Install [Vale](https://vale.sh/).
2. Copy the `.vale.ini` from this repo to your local docs repo.
3. Run `vale path/to/your/docs`.

---

## 🤝 How to Contribute
If you find a prompt that works exceptionally well or write a script that saves you 10 minutes a day, **share it!**

1. Create a new branch.
2. Add your tool/prompt (ensure you include a brief comment on what it does).
3. Open a Pull Request for the team to review.

---

## 🛠 Active Tooling
* **Language:** AsciiDoc
* **Linter:** [Vale](https://vale.sh/)
* **AI Reviewer:** [CodeRabbit](https://coderabbit.ai/)
* **CI/CD:** GitHub Actions



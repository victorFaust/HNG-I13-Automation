# HNG-I13-Automation

**All automations done during the HNG Internship I13, with a focus on integrating AI and workflow tools.**

This repository serves as a central hub for various automation projects developed during the HNG Internship, particularly focusing on tasks that streamline development workflows, enhance code quality, and leverage modern AI tools (LLMs).

---

## ✨ Key Project: AI Code Review Assistant (The Core Focus)

The primary automation project within this repository is the **AI Code Review Assistant**. This system is designed to accelerate the code review process by providing automated, preliminary feedback on code submissions before human mentors spend time on reviews.

### 🤖 How It Works

This automation is built using **n8n** (a workflow automation tool) and integrated with **GitHub/GitLab** and an **LLM** (e.g., Gemini, GPT-4).

1.  **Trigger:** A Pull Request (PR) is opened or updated on this repository.
2.  **Code Retrieval:** The n8n workflow fetches the code diff (the lines changed) from the PR.
3.  **AI Analysis:** The diff is sent to the LLM with a specific prompt, instructing it to act as a **Linter/Style Guide Enforcer**.
4.  **Automated Feedback:** The LLM-generated feedback (focusing on style, potential errors, and best practices) is posted as a comment directly on the Pull Request.

### 🎯 Goals

* **Accelerate Review:** Reduce the time mentors spend on basic style checks and common errors.
* **Enforce Standards:** Automatically enforce consistent code style and best practices (e.g., PEP 8 for Python, etc.).
* **Mentorship at Scale:** Provide instant, objective feedback to interns, enabling mentors to focus on higher-level architectural and logical concerns.

---

## 🚀 Setup and Installation

This project requires setting up both the GitHub/GitLab integration and the n8n workflow.

### Prerequisites

1.  **Repository Access:** Write access to this `HNG-I13-Automation` repository.
2.  **n8n Instance:** A running instance of n8n (self-hosted or cloud).
3.  **LLM API Key:** An API key for your chosen Large Language Model (e.g., Gemini API Key, OpenAI API Key).

### 1. GitHub Webhook Setup

Configure a webhook on this repository to trigger the n8n workflow:

1.  Go to `Settings` > `Webhooks`.
2.  Add the URL of your n8n workflow's Webhook node.
3.  Set the payload format to **`application/json`**.
4.  Select the **`Pull requests`** event (and any other relevant events like `push` if needed).

### 2. n8n Workflow Configuration

The core logic resides in the n8n workflow.

* **Workflow File:** The n8n workflow configuration file (`.json`) will be stored in this repository (e.g., `n8n/ai_code_review.json`).
* **API Credentials:** Ensure your LLM API Key is securely stored as a **Credential** within your n8n instance.
* **Prompt Customization:** Modify the LLM prompt within the workflow to define the precise code standards and feedback style you want the AI to use.

---

## 🤝 Contribution

Contributions are highly encouraged! If you have suggestions for new automations, improvements to the AI prompt, or enhancements to the n8n workflow:

1.  **Fork** the repository.
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a **Pull Request** (which will trigger the AI Assistant!).

---

## 📄 License

This project is licensed under the MIT License - see the `LICENSE.md` file (if you create one) for details.

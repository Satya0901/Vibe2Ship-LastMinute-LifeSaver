# 🚀 ActuateAI: The Last-Minute Life Saver

> **An Autonomous, Action-Oriented Chief of Staff for Your Deadlines.**  
> Built for the *Vibe2Ship Build Phase Hackathon* using **Gemini 3.5** and **Google AI Studio**.

---

## 💡 The "Why" Behind ActuateAI

Let’s be completely honest: traditional productivity tools are broken. 

Apps like Trello, Notion, and standard calendar tools all suffer from **passive friction**. They expect you to manually sit down, break your tasks into tiny sub-tasks, assign dates, and organize your life *while you are already stressed out*. Then, they reward your effort by sending you passive, easily ignored notifications that only add to your anxiety without doing anything to lighten your actual workload.

**ActuateAI** flips this paradigm completely. 

Instead of demanding structured data entry, it acts like an elite, autonomous Executive Chief of Staff. You throw your chaotic brain-dumps, unorganized syllabus outlines, or messy text timelines at it, and it doesn't just nag you about them—**it handles the heavy lifting, generates the work deliverables instantly, and steps in to clear your critical path.**

---

## ✨ Core Features (How It Saves Your Day)

*   **⚡ Cognitive Chaos Triage:** Toss in an unorganized text mess. ActuateAI parses the context, evaluates immediate deadlines against task complexity, and dynamically assigns an absolute priority score (1–10 matrix) so you know exactly where to direct your focus first.
*   **🤖 "Do It For Me" Execution Engine:** The hardest part of a task is always starting it. ActuateAI destroys this friction by auto-generating your actual deliverables natively inside the application interface. Whether it's drafting a formal leave application email to your manager, generating clean Markdown documentation templates, or compiling high-yield technical study cheat sheets, the baseline work is instantly prepared for you.
*   **📅 Agentic Focus Time-Blocking:** It doesn’t stop at text generation. For any critical task scoring an urgency rating of 8 or higher, the agent autonomously executes a structured function call (`schedule_focus_block`), computing exact duration windows to intelligently recommend dedicated calendar reservations.

---

## 🛠️ Under the Hood (Technical Stack)

ActuateAI is engineered entirely within the Google AI ecosystem for ultra-low latency and maximum reasoning power:

*   **Model Core:** Gemini 3.5 via Google AI Studio — leveraging state-of-the-art context-handling and structured tool execution.
*   **Data Constraints:** Enforced using strict **OpenAPI 3.0 JSON Schema specifications**. By locking the model output to a deterministic JSON layout, data nodes (`urgency_analysis`, `action_items`, `automated_deliverable`) render flawlessly with 100% structural stability.
*   **Tool Interface:** Programmatic **Function Calling Array Layer** allowing the LLM engine to compute ISO 8601 timestamps and autonomously format external application payloads.
*   **Hosting:** Fully cloud-native containerized architecture deployed seamlessly to **Google Cloud Run**.

---

## 📂 Repository Structure

This repository acts as the absolute blueprint for ActuateAI’s logic engine:

```text
├── system_instructions.txt   # The core behavioral alignment and agentic persona prompt
├── response_schema.json     # The strict OpenAPI object schema forcing structured outputs
├── tools.json               # The array declaration enabling calendar function calling hooks
└── README.md                # You are here!

# 🏥 Multi-Agent AI Hospital

An experimental **Multi-Agent AI system** where AI doctors collaborate to diagnose a patient based on symptoms.
Each doctor is represented by a specialized AI agent, and a hospital director agent evaluates all diagnoses to select the best one.

This project demonstrates **agent orchestration, dynamic agent creation, evaluation pipelines, and structured LLM outputs** using the **AutoGen framework**.

---

# 🧠 System Architecture

The system simulates a hospital where multiple AI agents collaborate to diagnose a patient.

```
Patient Symptoms
        ↓
Doctors Recruiter Agent
        ↓
Creator Agent (Generates AI Doctors)
        ↓
Doctor Agents (Diagnose Patient)
        ↓
Hospital Director Agent (Evaluator)
        ↓
Best Diagnosis Selected
```

---

# 🤖 Agents in the System

## 1. Doctors Recruiter Agent

Selects doctors from well-known medical TV series based on the patient's symptoms.

Responsibilities:

* Select relevant doctors
* Return a structured JSON list
* Provide doctor name, specialization, and origin

Examples:

* Gregory House
* Matthew Chastain
* Shaun Murphy

---

## 2. Creator Agent

An **Agent that creates other Agents**.

Responsibilities:

* Generates new doctor agents dynamically
* Uses an agent template
* Registers the generated agent in the runtime system

This demonstrates **dynamic AI agent generation using LLMs**.

---

## 3. Doctor Agents

Each doctor acts as an AI specialist.

Responsibilities:

* Analyze symptoms
* Produce a structured diagnosis
* Optionally consult another doctor agent

Example doctor agents:

```
doctor_GregoryHouse_Neurologist
doctor_MatthewChastain_Neurosurgeon
```

Each agent follows a structured reasoning process:

1. Symptom assessment
2. Possible diagnoses
3. Recommended next steps

---

## 4. Hospital Director (Evaluator Agent)

The final decision-maker.

Responsibilities:

* Read all doctor diagnoses
* Evaluate them using a scoring system
* Select the best diagnosis

Output format:

```json
{
  "evaluations": [...],
  "chosen": {...}
}
```

---

# 🖥️ User Interface

The system includes a **Gradio dashboard**.

Users can:

* Enter patient symptoms
* Run the AI hospital pipeline
* See all diagnoses
* View the winning doctor and diagnosis

Dashboard features:

* Real-time pipeline progress
* Diagnosis comparison table
* Winning diagnosis report

---

# ⚙️ Tech Stack

* Python
* AutoGen
* OpenAI API
* Gradio
* Pydantic
* Async runtime architecture

Core concepts demonstrated:

* Multi-Agent Systems
* Agent Orchestration
* Dynamic Agent Generation
* Structured LLM Outputs
* Tool usage
* Workflow pipelines



Pipeline output:

1. Recruit doctors
2. Generate doctor agents
3. Doctors produce diagnoses
4. Evaluator selects best doctor

Example output:

```
🏆 Winner: Dr. Gregory House
Speciality: Neurologist
Score: 9/10
```

---

# 📂 Project Structure

```
.
├── agent.py
├── creator.py
├── recruiter.py
├── evaluator.py
├── messages.py
├── schemas.py
├── main.py
├── ui.py
├── output/
└── README.md
```

---

# 🔬 Future Improvements

Potential upgrades for this system:

* Medical knowledge base (RAG)
* Real medical datasets
* Streaming agent reasoning
* Agent memory
* Tool integrations (PubMed, symptom checkers)

---

# 🎯 Why This Project

This project demonstrates **real-world AI engineering concepts**:

* Multi-agent collaboration
* AI workflow orchestration
* structured reasoning pipelines
* dynamic AI systems

It serves as a **portfolio project for AI Engineers working with LLM-based agents**.

---



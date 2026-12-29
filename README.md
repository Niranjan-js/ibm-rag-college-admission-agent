# 🎓 College Admission Agent (RAG Based)
### IBM University Engagement Project Submission
**"Exploring the Power of Agentic AI with IBM Granite and LangFlow"**

---

## 👤 Student Details

| Field | Details |
|-------|---------|
| **Name** | S. Niranjan |
| **Email** | niranniranjan66@gmail.com |
| **Mobile / WhatsApp** | 7603812502 |
| **GitHub** | [ibm-rag-college-admission-agent](https://github.com/Niranjan-js/ibm-rag-college-admission-agent) |
| **Domain** | Artificial Intelligence / Education Technology |
| **Project Title** | IBM Internship Assistant RAG — College Admission Agent |

---

## 📌 Problem Statement 4 — College Admission Agent (RAG Based)

### The Challenge
Students seeking college admissions often struggle to find accurate information regarding eligibility criteria, application procedures, cut-off marks, seat availability, and documentation requirements. Information is scattered across websites, PDFs, and portals, making it difficult to retrieve relevant answers quickly. As a result, students spend significant time searching instead of focusing on their preparation.

### The Objective
Build an **AI-powered College Admission Agent** using **Agentic AI**, **IBM Granite Models**, **LangFlow**, and **Retrieval-Augmented Generation (RAG)** that can provide accurate, context-aware, and real-time assistance to students throughout their college admission journey.

The solution should:
- ✅ Answer student queries about eligibility, procedures, and deadlines using uploaded documents
- ✅ Retrieve information from college prospectus, brochures, and cut-off data using RAG
- ✅ Generate SOPs, application forms, and required documentation for admission
- ✅ Provide intelligent recommendations for courses, streams, and colleges based on student profile
- ✅ Maintain high accuracy using IBM Granite Models and Vector Search
- ✅ Support conversational interaction through a user-friendly interface

---

## 🏗️ Multi-Agent Architecture

The solution consists of **5 specialized AI agents**:

| Agent | Role |
|-------|------|
| 🔍 **Admission Document Retrieval Agent** | Retrieves information from uploaded college admission documents, prospectus, and eligibility criteria |
| 🧠 **Admission Knowledge Agent** | Answers student queries about admission procedures, deadlines, and eligibility using RAG |
| 🎯 **Course & College Guidance Agent** | Provides intelligent recommendations for courses, streams, and colleges based on student profile and marks |
| 📝 **Application Support Agent** | Generates SOPs, application forms, recommendation letters, and assists with application document preparation |
| 📤 **Admission Submission Agent** | Helps students prepare and submit complete college admission applications |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **LangFlow** | Designing and orchestrating multi-agent workflows visually |
| **IBM Granite Models** (`granite-13b-instruct`) | Natural language understanding, query answering, and document summarization |
| **IBM watsonx.ai** | Model deployment, embeddings, and AI governance |
| **IBM Cloud Object Storage** | Storing admission documents, brochures, and eligibility PDFs (`admission-bucket`, `us-south`) |
| **IBM Granite Guardrails** | Safe and compliant AI responses |
| **RAG Pipeline** | Fetch real data first, then generate intelligent answers |
| **Vector Database** (FAISS/Chroma) | RAG-based admission document retrieval and semantic search |
| **LangChain** | Retrieval chain and embedding integration |
| **text-embedding-3-small** | Vector embeddings for semantic search |

**Tech Stack Used:** `LangFlow + IBM watsonx.ai + Granite Models`

---

## 🔄 LangFlow Workflow

The LangFlow pipeline consists of:

1. **Chat Input** — Interface where students enter admission queries and upload documents
2. **IBM watsonx AI Agent** — Processes student queries using IBM Granite models
3. **IBM Granite Model** (`granite-13b-instruct`) — For admission query answering and document summarization
4. **File Component** — Stores and retrieves college prospectus PDFs, admission guidelines, and eligibility documents
5. **Split Text** — Chunks large admission documents (Chunk Size: 1000, Overlap: 200)
6. **Embedding Model** (`text-embedding-3-small`) — Converts text chunks into vectors
7. **IBM Cloud Object Storage** — Bucket: `admission-bucket`, Region: `us-south`
8. **IBM Granite Guardrails** — Ensures safe and accurate responses
9. **Chat Output** — Displays college recommendations, eligibility checks, and admission guidance

---

## 🏛️ Architecture Blueprint

```
User Input (Query + Documents)
        │
        ▼
┌─────────────────────┐
│  IBM Granite         │
│  Guardrails          │ ──── unsafe ──► Block Response
│  (Default Guard)     │
└─────────┬───────────┘
          │ safe
          ▼
┌─────────────────────────────────────────────┐
│              IBM watsonx                     │
│                                             │
│  ┌──────────┐  ┌──────┐  ┌───────────────┐ │
│  │ Ask w/   │  │ RAG  │  │  Web Search   │ │
│  │ RAG      │  │      │  │               │ │
│  └──────────┘  └──────┘  └───────────────┘ │
│                                             │
│  Knowledge Vector Store ◄── store using ── │
└─────────────────┬───────────────────────────┘
                  │
        ┌─────────▼──────────┐
        │   Watsonx.ai        │
        │   Vector DB         │
        │   LangChain         │
        │   Backup Store      │
        └─────────┬───────────┘
                  │ retrieved context
                  ▼
        ┌─────────────────────┐
        │   NLP & Processing   │
        │   Parser             │
        │   IBM Embedding      │
        │   Model              │
        └─────────┬───────────┘
                  │ final response
                  ▼
            User Response
```

---

## 🤖 Role of Agentic AI

**Agentic AI** enables the College Admission Agent to function as an intelligent, autonomous system rather than a simple chatbot. Using **IBM watsonx.ai** and **IBM Granite models**, it coordinates multiple specialized agents to deliver accurate college admission guidance.

Key capabilities:
- **Multi-Agent Coordination** — Each agent performs a specific role while working collaboratively
- **Context Awareness** — Understands student profiles, academic records, and college requirements
- **Real-Time Adaptation** — Continuously updates responses based on new admission documents
- **Tool Use** — RAG, Web Search, Code Interpreter, and Audit Checks
- **Goal-Driven** — Acts like a smart digital college admission mentor

---

## ✨ Novelty & Uniqueness

| Feature | Description |
|---------|-------------|
| 🧩 **Multi-Agent Intelligence** | Multiple specialized agents collaborate for comprehensive admission support |
| 📚 **RAG-Based Accuracy** | Real-time document retrieval reduces misinformation |
| 🎯 **Context-Aware Responses** | Tailored to student academic profile, marks, and eligibility |
| 🔄 **Real-Time Feedback Loop** | Adapts based on uploaded admission documents |
| 📂 **Document-Aware Input** | Supports PDFs, certificates, mark sheets, and rank cards |
| 📤 **Submission Support** | Assists with SOP writing, college shortlisting, and applications |
| 🏢 **Scalable & Enterprise-Ready** | Built on IBM watsonx.ai with IBM Granite models |

---

## 🚀 Future Scope

1. **Integration with University ERP Systems** — Real-time seat availability, cut-off updates, and automated eligibility checks via IBM Cloud Functions and IBM Event Streams

2. **Multilingual Support & Extended Document Types** — Support for mark sheets, rank cards, certificates across multiple languages, making it accessible for national and international admissions

---

## 📁 Repository Structure

```
IBM-internships-/
├── README.md                          # This file
├── app.json                           # LangFlow application config
├── College_Admission_RAG_Niranjan_FINAL.pptx   # Project presentation
├── IBM_Internship_Problem_Statement.pdf         # Problem statement PDF
├── langflow_workflow.json             # LangFlow workflow export
└── assets/
    ├── langflow_workflow_screenshot.png
    └── architecture_blueprint.png
```

---

## ⚙️ Setup & Installation

### Prerequisites
- IBM Cloud Account
- IBM watsonx.ai access
- LangFlow installed (`pip install langflow`)
- Python 3.9+

### Steps

```bash
# Clone the repository
git clone https://github.com/Niranjan-js/IBM-internships-.git
cd IBM-internships-

# Install dependencies
pip install langflow langchain ibm-watsonx-ai chromadb

# Run LangFlow
langflow run

# Import the workflow
# Open LangFlow UI → Import → Select langflow_workflow.json
```

### Environment Variables
```env
WATSONX_API_KEY=your_ibm_watsonx_api_key
WATSONX_PROJECT_ID=your_project_id
IBM_CLOUD_API_KEY=your_ibm_cloud_api_key
COS_BUCKET=admission-bucket
COS_REGION=us-south
```

---

## 📊 Expected Outcome

The **College Admission Agent** acts as an intelligent virtual admission counsellor that:

- ✅ Enables students to access accurate admission information instantly
- ✅ Reduces time spent searching for eligibility and procedure details
- ✅ Provides personalized college and course recommendations
- ✅ Assists in preparing complete and error-free admission applications
- ✅ Successfully guides students through the entire college admission process using IBM AI technologies

---

## 📜 License

This project is submitted as part of the **IBM University Engagement Program**.

---

*Built with ❤️ using IBM Granite Models, LangFlow, and Agentic AI*

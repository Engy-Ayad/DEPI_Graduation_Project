# Chatbot SaaS
### AI-Powered Company Assistant & Analytics Platform

<p align="center">
  <img src="https://img.shields.io/badge/Project-Chatbot%20SaaS-87CEEB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Automation-n8n-orange?style=for-the-badge&logo=n8n" />
  <img src="https://img.shields.io/badge/AI-Powered-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Interface-Telegram-26A5E4?style=for-the-badge&logo=telegram" />
</p>

<p align="center">
  **One intelligent assistant. Connected company knowledge. Smarter decisions.**
</p>

---

##  1. Overview

**Chatbot SaaS** is an AI-powered chatbot platform designed to help companies manage internal knowledge, organize employee ideas, and understand business performance through a unified conversational interface.

Built using **n8n**, the platform connects Telegram, AI models, Google Sheets, Google Drive, and a vector-based knowledge retrieval system.

The system supports two main user roles:

- **Admin:** Manages company information, reviews employee submissions, makes approval decisions, and accesses analytics functions.
- **Employee:** Interacts with the chatbot, submits ideas, and checks the status of submitted ideas.

Chatbot SaaS combines AI-powered information retrieval, idea management, human approval, and analytics reporting in one connected platform.

---

##  2. The Idea Behind the Project

Company information is often scattered across documents, while employee ideas and business performance data are managed separately.

This can make it difficult to find reliable information, organize submissions, and understand performance.

Chatbot SaaS addresses these challenges by bringing the main interactions into one intelligent assistant.

Users can communicate with the system through Telegram instead of manually searching through documents or managing every operation separately.

The AI uses the company's uploaded information as a knowledge source, helps analyze and improve employee ideas, and interprets analytics data.

Administrators remain in control of important decisions through a human approval process.

---

## 3. Core Features

### 3.1. Role-Based Access

The system supports two user roles with different permissions.

| Admin | Employee |
|---|---|
| Manage company information | Submit new ideas |
| View pending ideas | View submitted ideas |
| Accept or reject ideas | Check idea status |
| Keep or delete flagged ideas | Use permitted chatbot functions |
| Upload analytics files | — |
| Ask analytics questions | — |
| Request weekly summaries | — |

The system checks user permissions before allowing access to protected operations.

### 3.2. Company Knowledge Base

Administrators can upload a company information file containing relevant business information, such as:

- Company overview.
- Team members and their roles.
- Available equipment and resources.
- Studios and locations.
- Company capacity.
- Brand guidelines.
- Internal policies.

**Supported file formats:**

`PDF` · `DOCX` · `TXT` · `CSV` · `JSON`

The knowledge processing pipeline:

1. Validates the uploaded file.
2. Extracts its text.
3. Splits the text into smaller chunks.
4. Generates embeddings.
5. Stores the resulting information in an in-memory vector store.
6. Verifies successful indexing before activating the new knowledge base.

The system uses two knowledge storage slots to support safe replacement.

The new file is indexed into the inactive slot first. The active knowledge base is switched only after successful verification.

This prevents an unsuccessful upload from replacing the currently active knowledge base.

### 3.3. AI-Powered Idea Management

Employees can submit their ideas directly through Telegram.

The submission process collects the required information through a guided interaction, including:

- Idea name.
- Idea description.
- Goal.
- Target audience.

The system verifies the submission owner and saves the idea with its initial review status.

The AI can analyze submitted ideas and use relevant company information as context.

Employees can also access their previously submitted ideas and check their statuses.

### 3.4. Human-in-the-Loop Approval

Chatbot SaaS includes an administrative approval process to ensure that important decisions remain under human control.

Administrators can access pending ideas through Telegram and choose an action:

- **Accept:** Approve the submitted idea.
- **Reject:** Reject the submitted idea.
- **Keep:** Retain a flagged idea for further consideration.
- **Delete:** Remove a flagged idea.

The system records the relevant decisions and updates the corresponding idea information.

Administrative actions are restricted to authorized users.

### 3.5. AI Idea Enhancement

After an idea is accepted, the system can use AI to enhance it.

The AI receives the accepted idea together with relevant company information retrieved from the knowledge base.

It then generates an improved production plan based on the available context.

The generated result is parsed and stored in Google Sheets, and the administrator receives a Telegram notification.

This feature helps transform an initial employee idea into a more organized and actionable plan.

### 3.6. Analytics Upload & Processing

Administrators can upload company analytics files through Telegram.

**Supported formats:**

`CSV` · `XLSX`

The analytics workflow:

1. Receives the uploaded file.
2. Identifies its format.
3. Extracts the available records.
4. Normalizes the data.
5. Validates the resulting records.
6. Stores valid analytics data in Google Sheets.

The system processes analytics files provided by the administrator instead of depending on a paid automatic analytics data-fetching service.

### 3.7. AI Analytics Assistant

The analytics assistant helps administrators understand performance through conversational questions.

The analytics engine processes the available data and calculates performance indicators.

The AI analyst interprets the calculated results and presents them in understandable language.

It can help identify:

- Overall performance.
- Engagement metrics.
- Best-performing records.
- Lowest-performing records.
- Performance comparisons.
- Weekly performance summaries.

Administrators can use two main analytics functions through Telegram:

**Ask Analytics:** Ask questions about the available analytics data and receive AI-assisted answers.

**Weekly Summary:** Request a summary of the available weekly performance information.

---

## 4. System Architecture

The system uses n8n as its central automation engine.

Each workflow handles a specific responsibility, while Telegram provides a unified interaction channel.

### Architecture Overview

```mermaid
flowchart TB
    U["Admin & Employees"]
    T["Telegram Bot"]
    N["n8n Automation Engine"]

    U --> T
    T --> N

    N --> R["Role & Permission Management"]
    N --> K["Company Knowledge Base"]
    N --> I["Idea Management"]
    N --> A["Analytics Processing"]

    K --> V["Embeddings & Vector Store"]
    I --> S[("Google Sheets")]
    A --> S

    N --> AI["AI Models"]
    N --> D["Google Drive"]

    V --> AI
    AI --> I
    AI --> A

    I --> T
    K --> T
    A --> T
```

### Main System Components

| Component | Responsibility |
|---|---|
| Telegram Bot | Main user interaction interface |
| n8n | Workflow orchestration and automation |
| AI Models | Idea enhancement and analytics interpretation |
| Knowledge Base | Company information retrieval |
| Vector Store | Stores and retrieves embedded knowledge |
| Google Sheets | Structured operational data |
| Google Drive | Company file and upload-related storage |

---

## 5. Main Workflows

### Idea Management Workflow

```mermaid
flowchart TD
    A["Employee Submits an Idea"] --> B["Telegram Trigger"]
    B --> C["Collect Idea Information"]
    C --> D["Verify Submission Owner"]
    D --> E["Save Idea as Pending Review"]
    E --> F["Confirm Submission to Employee"]

    F --> G["Admin Opens Pending Ideas"]
    G --> H{"Admin Decision"}

    H -->|"Accept"| I["Update Idea Status"]
    H -->|"Reject"| J["Update Idea Status"]
    H -->|"Keep"| K["Retain Flagged Idea"]
    H -->|"Delete"| L["Delete Flagged Idea"]

    I --> M["AI Idea Enhancement"]
```

### Knowledge Base Workflow

```mermaid
flowchart TD
    A["Admin Uploads Company File"] --> B["File Validation"]
    B --> C{"Valid File?"}

    C -->|"No"| D["Return Validation Error"]
    C -->|"Yes"| E["Extract Text"]

    E --> F["Split into Chunks"]
    F --> G["Generate Embeddings"]
    G --> H["Store in Inactive Vector Slot"]
    H --> I["Verify Indexing"]

    I --> J{"Successful?"}
    J -->|"No"| K["Keep Previous Active Knowledge"]
    J -->|"Yes"| L["Activate New Knowledge Base"]
    L --> M["Notify Administrator"]
```

### AI Enhancement Workflow

```mermaid
flowchart TD
    A["Accepted Idea"] --> B["Prepare AI Input"]
    B --> C["Retrieve Relevant Company Information"]
    C --> D["Build Company Context"]
    D --> E["Check Knowledge Base Status"]

    E --> F{"Knowledge Base Ready?"}
    F -->|"No"| G["Flag or Handle the Idea"]
    F -->|"Yes"| H["AI Enhances Idea"]

    H --> I["Parse AI Result"]
    I --> J["Save Enhanced Plan in Google Sheets"]
    J --> K["Notify Administrator"]
```

### Analytics Workflow

```mermaid
flowchart TD
    A["Admin Uploads Analytics File"] --> B["Identify File Format"]
    B --> C["Extract CSV / XLSX Data"]
    C --> D["Normalize Records"]
    D --> E["Validate Data"]

    E --> F{"Valid Data?"}
    F -->|"No"| G["Return Validation Result"]
    F -->|"Yes"| H["Save to Google Sheets"]

    H --> I["Analytics Engine"]
    I --> J["Calculate Metrics"]
    J --> K["AI Analyst"]

    K --> L["Generate Insights"]
    L --> M["Send Results Through Telegram"]
```

---

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation and system orchestration |
| **Telegram Bot API** | User interaction and notifications |
| **Google Sheets** | Structured data storage |
| **Google Drive** | Company file and upload-related storage |
| **OpenRouter** | Access to AI language models |
| **Google Gemini Embeddings** | Embedding generation for knowledge retrieval |
| **In-Memory Vector Store** | Company knowledge storage and retrieval |
| **JavaScript** | Data processing, validation, and workflow logic |

---

## 7. Data Management

Google Sheets is used as the main structured data storage layer.

The project organizes information into separate sheets according to its purpose.

| Sheet | Purpose |
|---|---|
| Projects | Company and project-related information |
| Sheet1 | Submitted ideas and their statuses |
| Sheet2 | Enhanced idea information and related decisions |
| Analytics Data | Processed analytics records |

Google Drive is also integrated into the company information workflow for storing company files and upload-related records.

---

## 8. Security & Reliability

Chatbot SaaS includes several mechanisms designed to improve reliability and protect its operations.

| Mechanism | Description |
|---|---|
| Role-Based Permissions | Restricts administrative operations to authorized users |
| Ownership Verification | Checks the owner of an employee submission |
| Input Validation | Checks uploaded files and user submissions |
| File Restrictions | Validates supported formats, content, and file size |
| Knowledge Verification | Verifies indexing before activating new company information |
| Safe Knowledge Replacement | Keeps the previous active knowledge base if a new upload fails |
| Human Approval | Keeps administrators responsible for important decisions |
| Error Handling | Detects failed executions and notifies the administrator |
| Structured Records | Maintains organized operational data in Google Sheets |

---

## 9. Getting Started

### Prerequisites

Before running the project, prepare:

- An n8n instance.
- A Telegram Bot Token.
- A Google account with Google Sheets and Google Drive access.
- An OpenRouter API key.
- Google Gemini API access for embeddings.

### Installation

**1. Set up n8n**

Install and run n8n locally or on a server.

**2. Import the workflows**

Import the provided n8n workflow JSON file into your n8n instance.

**3. Configure credentials**

Connect the required credentials for:

- Telegram.
- Google Sheets.
- Google Drive.
- OpenRouter.
- Google Gemini.

**4. Configure workflow settings**

Review the configuration nodes and update the required values, including:

- Telegram administrator information.
- Google Sheets document IDs.
- Google Drive settings.
- AI model configuration.

**5. Activate the workflows**

Check that the required credentials and workflow configurations are correct, then activate the workflows.

**6. Start using Chatbot SaaS**

Open the Telegram bot and begin interacting with the system.

The administrator can start by uploading company information, while employees can use the available functions to submit ideas.

---

## 10. Important Notes

- Telegram is the main interaction channel for administrators and employees.
- The uploaded company file is the knowledge source for relevant AI operations.
- The knowledge base uses an in-memory vector store.
- Google Sheets stores structured operational information.
- Analytics data is provided through administrator-uploaded CSV or XLSX files.
- The AI analyst interprets calculated analytics results.
- Administrative approval is required for idea decisions.
- API credentials and sensitive configuration values should never be published in a public repository.

---

## 11. Project Information

| Field | Details |
|---|---|
| **Project Name** | Chatbot SaaS |
| **Project Type** | AI-Powered Chatbot & Automation Platform |
| **Main Platform** | n8n |
| **User Interface** | Telegram Bot |
| **Data Storage** | Google Sheets & Google Drive |
| **AI Integration** | OpenRouter & Google Gemini Embeddings |
| **Knowledge Retrieval** | In-Memory Vector Store |
| **Developed As Part Of** | Digital Egypt Pioneers Initiative (DEPI) |

### Key Capabilities

- Role-based chatbot interaction.
- Company knowledge base.
- AI-powered information retrieval.
- Employee idea submission and tracking.
- Administrative idea review and approval.
- AI-powered idea enhancement.
- Analytics file processing.
- AI-powered performance analysis.
- Weekly summaries and conversational reporting.
- Telegram notifications and error alerts.

---

<p align="center">
  **Chatbot SaaS**
  <br/>
  Turning company knowledge and data into intelligent conversations.
  <br/><br/>
  <img src="https://img.shields.io/badge/Built%20with-n8n-orange?style=flat-square&logo=n8n" />
  <img src="https://img.shields.io/badge/Powered%20by-AI-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Interface-Telegram-26A5E4?style=flat-square&logo=telegram" />
</p>

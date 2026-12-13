# DEPI Graduation Project

# &#x20;SocialFlow AI

### Intelligent Social Media Management & Analytics Automation

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Powered%20by-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white](https://img.shields.io/badge/Powered%20by-n8n-FF6D5A?style=for-the-badge\&logo=n8n\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/AI-Powered-8B7CF6?style=for-the-badge](https://img.shields.io/badge/AI-Powered-8B7CF6?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Automation-Workflow-91C9E8?style=for-the-badge](https://img.shields.io/badge/Automation-Workflow-91C9E8?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Project-DEPI-171717?style=for-the-badge](https://img.shields.io/badge/Project-DEPI-171717?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<b>From ideas to insights — one intelligent workflow.\</b>
&#x20; \<br/>
&#x20; An AI-powered automation system designed to simplify content management, streamline team collaboration, and transform social media data into actionable insights.
\</p>

---

## ◈ Overview

**SocialFlow AI** is an intelligent social media management and analytics automation system built using **n8n**.

It connects employees, administrators, AI services, and social media platforms through a unified automated workflow.

The system allows employees to submit content ideas, uses AI to evaluate and enhance them based on the company's actual information, and gives administrators full control over approval and publishing decisions.

It also processes uploaded social media analytics files, calculates performance metrics, compares reporting periods, and provides AI-assisted insights and recommendations through Telegram.

Rather than treating content management and analytics as separate tasks, SocialFlow AI brings them together into one connected workflow.

## ✧ The Idea Behind the Project

Managing social media involves more than simply creating posts.

Teams need to:

- Collect and organize ideas from different employees.
- Make sure proposed content matches the company's identity and resources.
- Review and approve ideas before production.
- Coordinate content across multiple platforms.
- Track performance and understand what works.
- Turn raw analytics into meaningful decisions.

These processes can become repetitive, disconnected, and time-consuming.

**SocialFlow AI addresses these challenges by combining workflow automation, AI-powered assistance, structured data processing, and human decision-making.**

---

## ✦ Core Features

### 01. Team Collaboration & Idea Management

A Telegram-based interface provides separate experiences for administrators and employees.

**Employee capabilities:**

- Submit new content ideas.
- Provide project descriptions, campaign goals, and target audiences.
- View previously submitted ideas.
- Track submission status.

**Administrator capabilities:**

- View pending ideas.
- Access the ideas database.
- Review submissions.
- Accept, reject, keep, or delete ideas.
- Manage company information.
- Access analytics and publishing features.

### 02. AI-Powered Idea Enhancement

Once an idea is accepted for enhancement, the AI workflow:

1. Retrieves relevant company information from the knowledge base.
2. Combines the original idea with the retrieved information.
3. Evaluates the idea in the context of the company's resources.
4. Produces an enhanced content and production plan.
5. Identifies the target audience and suitable content format.
6. Recommends suitable platforms.
7. Suggests shooting locations, equipment, and crew requirements.
8. Estimates production effort.
9. Highlights missing information when necessary.

The generated plan is saved for review before proceeding.

### 03. Company Knowledge Base

The system allows administrators to upload company documents containing information such as:

- Company and project information.
- Team members and responsibilities.
- Available equipment.
- Studios and shooting locations.
- Production capabilities.
- Company guidelines and policies.

Supported document formats include PDF, DOCX, and TXT.

The uploaded information is processed and converted into embeddings for semantic retrieval.

**Safe Knowledge Base Replacement**

The system uses two knowledge storage slots:

- `company_knowledge_a`
- `company_knowledge_b`

A new document is indexed in the inactive slot first. The system verifies the indexing result before activating the new knowledge base.

This prevents an unsuccessful upload from replacing the currently active company information.

### 04. Human-in-the-Loop Approval

AI-generated results are not automatically treated as final decisions.

Administrators receive Telegram notifications with interactive approval buttons.

The workflow supports:

- Accept.
- Reject.
- Keep.
- Delete.

Administrator decisions are recorded in Google Sheets, including the decision maker and decision timestamp.

This ensures that important actions remain under human control.

### 05. Content Organization & Publishing

After a production plan receives administrator approval, the workflow creates structured content records for the supported platforms.

The system organizes:

- Project information.
- Content hooks and captions.
- Platform assignments.
- Publishing dates.
- Image URLs.
- Publishing statuses.

Administrators can use the **Publish Now** action to process approved and scheduled posts that are due.

The publishing workflow supports:

- Facebook text posts.
- Facebook image posts.
- Instagram image posts.

Publishing results and errors are collected and recorded.

### 06. Social Media Analytics

Administrators can upload social media analytics exports in CSV or Excel format.

The workflow:

1. Extracts the uploaded data.
2. Identifies and maps supported column names.
3. Normalizes the data.
4. Validates available fields.
5. Detects duplicate records.
6. Matches analytics records with projects or generated content when possible.
7. Stores the processed results in Google Sheets.

The analytics engine supports metrics including:

| Metric          | Description                                 |
| --------------- | ------------------------------------------- |
| Reach           | Number of accounts reached                  |
| Impressions     | Total content impressions                   |
| Likes           | Likes and reactions                         |
| Comments        | Comments and replies                        |
| Shares          | Shares and reposts                          |
| Saves           | Saved content                               |
| Clicks          | Content and link clicks                     |
| Engagement      | Likes + comments + shares + saves           |
| Engagement Rate | Engagement relative to reach or impressions |

The system also handles missing fields and unmatched records through warnings and fallback handling.

### 07. Analytics Assistant & Weekly Reports

The analytics engine performs the numerical calculations using JavaScript rather than relying on AI to calculate metrics.

It supports analytical requests such as:

- Performance summaries.
- Platform comparisons.
- Project rankings.
- Content-type analysis.
- Top-performing posts.
- Worst-performing posts.
- Engagement decline analysis.
- Period comparisons.
- Post counts.
- Performance recommendations.

The AI assistant interprets calculated results and turns them into readable insights.

**Weekly Summary** provides:

- Performance highlights.
- Areas that need attention.
- Comparisons with previous periods when sufficient data exists.
- Actionable recommendations for the following week.

The system avoids inventing numerical results when data is missing or insufficient.

### 08. Automated Error Notifications

A dedicated error-handling workflow uses n8n's Error Trigger.

When a workflow execution fails, an alert is sent to the administrator through Telegram.

This makes failures easier to identify and troubleshoot.

---

## ◈ System Architecture

The following diagram illustrates the main logical flow of the system.

```mermaid
flowchart TD
    A["Telegram Interface"] --> B["Role & Access Control"]
    B --> C["Employee Idea Submission"]
    B --> D["Admin Dashboard & Actions"]

    C --> E["Google Sheets"]
    D --> E

    E --> F["AI Idea Enhancement"]
    G["Company Knowledge Base"] --> F

    F --> H["Human Approval"]
    H --> I["Content Organization"]
    I --> J["Facebook & Instagram Publishing"]

    K["Analytics CSV / Excel"] --> L["Data Extraction & Validation"]
    L --> M["Analytics Engine"]
    M --> N["AI Analytics Assistant"]
    N --> O["Telegram Reports & Insights"]

    P["Error Trigger"] --> Q["Admin Notifications"]
```

## ◈ Technology Stack

| Technology                   | Purpose                                                 |
| ---------------------------- | ------------------------------------------------------- |
| **n8n**                      | Workflow automation and orchestration                   |
| **Telegram Bot API**         | User interface, notifications, and approvals            |
| **Google Sheets**            | Structured data storage                                 |
| **Google Drive**             | Company document backup                                 |
| **AI Language Models**       | Idea enhancement and analytics interpretation           |
| **Google Gemini Embeddings** | Company knowledge representation                        |
| **Vector Store**             | Semantic document retrieval                             |
| **JavaScript**               | Data processing, validation, and analytics calculations |
| **Meta Graph API**           | Facebook and Instagram publishing                       |
| **CSV / Excel**              | Analytics data input                                    |

---

## ◈ Workflow Data Structure

The system uses Google Sheets to organize its operational data.

| Sheet             | Purpose                                       |
| ----------------- | --------------------------------------------- |
| Sheet1            | Original employee submissions and idea status |
| Sheet2            | AI-enhanced ideas and production plans        |
| Generated Content | Approved platform-specific content            |
| Publishing Log    | Publishing results and execution records      |
| Analytics Data    | Normalized social media analytics             |

The workflow also uses Google Drive for company-document backup and knowledge-base management.

---

## ◈ How It Works

```mermaid
flowchart LR
    A["Submit Idea"] --> B["Initial Review"]
    B --> C["AI Enhancement"]
    C --> D["Production Plan"]
    D --> E["Admin Approval"]
    E --> F["Content Records"]
    F --> G["Scheduled Publishing"]
    G --> H["Analytics Collection"]
    H --> I["Performance Insights"]
```

Each stage is connected through automated workflows, reducing repetitive manual tasks while maintaining administrator control.

---

## ◈ Security & Reliability

The project includes several mechanisms designed to improve workflow reliability:

- **Role-based access:** Administrative actions are restricted to authorized users.
- **Owner verification:** Submitted ideas are checked against the configured user identity.
- **Admin-only decisions:** Unauthorized users cannot approve or reject ideas.
- **Safe knowledge replacement:** New company documents are verified before activation.
- **Data validation:** Uploaded analytics files are checked before processing.
- **Duplicate handling:** Repeated analytics records are identified.
- **Missing-data handling:** Incomplete records generate warnings instead of silently producing unreliable results.
- **Error notifications:** Failed executions trigger administrator alerts.
- **Human approval:** AI-generated production plans require administrator review before proceeding.

---

## ◈ Getting Started

### Prerequisites

Before importing the workflow, prepare:

- An n8n instance.
- A Telegram Bot created through BotFather.
- A Google account with access to Google Sheets and Google Drive.
- The required AI model and embedding credentials.
- A Meta developer setup with the required Facebook and Instagram permissions if publishing is enabled.

### Installation

**1. Import the workflow**

1. Open your n8n instance.
2. Create or open a workflow.
3. Import the provided JSON workflow file.

**2. Configure credentials**

Connect the required services through n8n Credentials:

- Telegram API.
- Google Sheets OAuth2.
- Google Drive.
- Google Gemini Embeddings.
- AI language model.
- Facebook Graph API.

**3. Configure workflow settings**

Review the configuration nodes and replace the example or account-specific values with your own:

- Google Spreadsheet ID.
- Telegram administrator Chat ID.
- Employee IDs.
- Timezone.
- Company document and storage settings.
- Facebook and Instagram publishing configuration.

**4. Prepare Google Sheets**

Create the required spreadsheet and configure the sheet names and columns expected by the workflow.

**5. Activate and test**

Test each major flow independently before enabling the complete workflow.

---

## ◈ Important Notes

- This repository contains an n8n workflow export, not a standalone application.
- External services require their own accounts, credentials, and permissions.
- Publishing depends on valid Meta API configuration and platform eligibility.
- Instagram image publishing requires a publicly accessible image URL.
- Analytics accuracy depends on the quality and availability of uploaded data.
- The AI assistant works with calculated analytics facts and available company information; it does not replace human judgment.
- Some features may require additional configuration before they can run successfully in a new environment.

---

## ◈ Project Information

**Program:** Digital Egypt Pioneers Initiative (DEPI)

**Project Type:** AI & Workflow Automation

**Main Focus Areas:**

- Intelligent Workflow Automation
- AI Integration
- Semantic Search & Retrieval
- Data Processing & Validation
- Social Media Analytics
- Human-in-the-Loop Systems
- API Integration

---

\<p align="center">
&#x20; \<b>Built with logic. Powered by automation. Enhanced by AI.\</b>
&#x20; \<br/>\<br/>
&#x20; \<i>Turning scattered workflows into connected intelligence.\</i>
\</p>


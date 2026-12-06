# 🤖 AI-Powered Lead Scoring Automation

An intelligent lead qualification and scoring system built using **n8n, OpenAI, and Google Sheets**. This project automates the process of understanding customer enquiries, evaluating potential leads, assigning scores, classifying lead priority, and storing lead information in Google Sheets.

The AI agent analyzes customer requirements based on urgency, budget flexibility, purchase intent, and requirement clarity to help sales teams identify and prioritize promising leads.

🔗 **Live Demo:** [Try the AI Lead Scoring Chatbot](https://kittykattz45.app.n8n.cloud/webhook/623d552d-eb4b-4903-948c-da19b3093e78/chat)

---

## 📌 Project Overview

Managing customer enquiries manually can be time-consuming, especially when a business receives multiple leads with different requirements and priorities.

This project uses an AI-powered agent to automate the initial lead qualification process.

Customers interact with the chatbot and provide three primary details:

- Customer Name
- Email Address
- Requirement

The AI agent understands the customer's requirement, evaluates the lead using a structured scoring system, calculates a score out of 100, assigns a lead category, and records the result in Google Sheets.

It also generates a customer-facing acknowledgement based on the final lead score.

## 🎯 Project Objectives

- Automate customer enquiry analysis.
- Identify urgent and high-potential leads.
- Evaluate budget flexibility and purchase intent.
- Assign consistent lead scores using predefined criteria.
- Classify leads based on their scores.
- Store lead information and scoring results in Google Sheets.
- Generate personalized customer acknowledgements.
- Reduce manual effort in the initial lead qualification process.

---

## ⚙️ Workflow Architecture

```text
             CUSTOMER
                 |
                 v
          n8n Chat Trigger
                 |
                 v
             AI AGENT
                 |
       +---------+---------+
       |         |         |
       v         v         v
   OpenAI     Simple    Google Sheets
   Model      Memory       Tool
       |         |         |
       +---------+---------+
                 |
                 v
       REQUIREMENT ANALYSIS
                 |
                 v
          LEAD SCORING
                 |
                 v
        LEAD CLASSIFICATION
                 |
          +------+------+
          |             |
          v             v
       Score > 85    Score ≤ 85
          |             |
          v             v
      Priority       Standard
      Response       Response
          |             |
          +------+------+
                 |
                 v
       CUSTOMER ACKNOWLEDGEMENT
```

---

## ✨ Key Features

### 1. AI-Based Customer Requirement Analysis

The AI agent understands customer enquiries and extracts useful information from the customer's message.

It evaluates:

- What the customer is looking for.
- How urgently the solution is required.
- Whether a budget has been mentioned.
- Whether the customer has budget flexibility.
- The customer's willingness to purchase.
- How clearly the requirement is explained.

### 2. Automated Lead Scoring (0–100)

The system evaluates each lead using four predefined criteria.

| Scoring Criteria | Maximum Points |
|---|---:|
| Urgency | 30 |
| Budget & Spending Capacity | 30 |
| Purchase Intent | 25 |
| Requirement Clarity | 15 |
| **Total** | **100** |

#### A. Urgency – 30 Points

| Customer Requirement | Points |
|---|---:|
| Immediate requirement / ASAP / Today | 30 |
| Within a week | 25 |
| Within a month | 15 |
| No specific timeline | 8 |
| Just exploring | 3 |

#### B. Budget & Spending Capacity – 30 Points

| Budget Situation | Points |
|---|---:|
| No budget constraints / Flexible budget | 30 |
| Clearly defined and sufficient budget | 25 |
| Has a budget but is price-sensitive | 15 |
| Budget not mentioned | 10 |
| Very limited budget | 5 |

**Special Scoring Rule:** If a customer explicitly mentions that there are no budget constraints or that their budget is flexible, the agent assigns the maximum 30 points for this criterion.

#### C. Purchase Intent – 25 Points

| Customer Intent | Points |
|---|---:|
| Ready to purchase / Start immediately | 25 |
| Requests a proposal, quotation, or demo | 20 |
| Shows clear interest in a solution | 15 |
| Requests general information | 8 |
| Casual enquiry without clear intent | 3 |

#### D. Requirement Clarity – 15 Points

| Requirement Description | Points |
|---|---:|
| Clearly defined with specific details | 15 |
| Mostly clear | 10 |
| Vague requirement | 5 |
| No meaningful requirement | 0 |

**Final Lead Score = Urgency + Budget + Purchase Intent + Requirement Clarity**

---

## 📊 Lead Classification

After calculating the final score, the AI agent categorizes the lead.

| Lead Score | Classification | Priority |
|---|---|---|
| 86–100 | 🔥 Hot Lead | Highest |
| 70–85 | 🟠 Warm Lead | High |
| 40–69 | 🟡 Potential Lead | Medium |
| 0–39 | ❄️ Cold Lead | Low |

This classification helps the sales team understand which enquiries may require faster attention.

---

## 💬 Automated Customer Response

The AI agent generates a short and professional acknowledgement based on the lead score.

**High-Priority Leads – Score Above 85**

The customer receives:

> Hi [Customer Name], thank you for reaching out and sharing your requirement. Our team will connect with you in a minute to discuss this further.

**Other Leads – Score 85 or Below**

The customer receives:

> Hi [Customer Name], thank you for reaching out and sharing your requirement. Our team will connect with you as soon as possible to assist you further.

The customer-facing response does not reveal the internal lead score or classification.

---

## 📑 Google Sheets Integration

The workflow uses the Google Sheets Tool to store lead qualification results.

The current workflow maps the following four fields:

| Google Sheets Column | Description |
|---|---|
| Name | Customer's name |
| Email ID | Customer's email address |
| Score | Calculated lead score |
| Reason | Explanation behind the assigned score |

This creates a structured record of customer enquiries and their qualification results.

**Note:** The current exported workflow uses an append operation. Duplicate checking and updating existing records are not implemented in this version.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| OpenAI GPT-5.5 | AI reasoning and requirement analysis |
| n8n AI Agent | Lead qualification and scoring |
| Google Sheets | Lead information storage |
| Simple Memory | Conversational context |

---

## 🔄 Workflow Execution

The automation follows this process:

1. A customer opens the chatbot.
2. The chatbot collects the customer's name, email address, and requirement.
3. The AI agent analyzes the customer's enquiry.
4. The agent evaluates urgency, budget, purchase intent, and requirement clarity.
5. A lead score is calculated out of 100.
6. The lead is classified as Hot, Warm, Potential, or Cold.
7. The AI agent uses the Google Sheets Tool to append the customer's name, email, score, and scoring reason.
8. The agent generates a customer acknowledgement according to the score threshold.

---

## 🧪 Example Customer Enquiry

**Customer Details**

- Name: Alex
- Email: alex@example.com
- Requirement: "I need a solution as soon as possible. I am ready to proceed this week, and budget is not an issue. Please share a proposal."

**AI Agent Analysis**

| Criterion | Score |
|---|---:|
| Urgency | 25/30 |
| Budget | 30/30 |
| Purchase Intent | 20/25 |
| Requirement Clarity | 15/15 |
| **Total** | **90/100** |

**Lead Classification:** Hot Lead

**Customer Response:**

> Hi Alex, thank you for reaching out and sharing your requirement. Our team will connect with you in a minute to discuss this further.

*This is an illustrative example showing how the scoring framework works, not a recorded execution result.*

---

## 🚀 How to Set Up the Workflow

To run this project in your own n8n workspace:

1. Download the `AI-Lead-Scoring-Automation.json` workflow file from this repository.
2. Open your n8n workspace.
3. Import the workflow JSON.
4. Configure your OpenAI credentials.
5. Connect your Google Sheets account.
6. Select your own Google Spreadsheet.
7. Create a sheet with the columns `Name`, `Email ID`, `Score`, and `Reason`.
8. Verify the Google Sheets column mappings.
9. Review the AI agent's system prompt and scoring rules.
10. Activate the workflow and test it with sample customer enquiries.

**Important:** The shared workflow export has been sanitized. You must configure your own credentials and Google Sheets connection before running it.

---

## 🔮 Future Enhancements

Some improvements that can make this automation more powerful:

- Add duplicate lead detection using customer email addresses.
- Update existing lead records instead of always appending new rows.
- Store additional information such as urgency, budget status, purchase intent, and lead category.
- Integrate Gmail or another messaging platform for external customer communication.
- Add automated notifications for high-priority leads.
- Introduce error handling and duplicate-submission protection.
- Build a Power BI dashboard to monitor lead quality, categories, and scoring trends.

---

## 🎓 What I Learned

Through this project, I gained practical experience in:

- Building AI-powered automation workflows using n8n.
- Designing structured prompts for AI agents.
- Applying rule-based lead scoring techniques.
- Understanding customer requirements using AI.
- Integrating AI agents with Google Sheets.
- Managing conversational context using memory.
- Designing automated customer acknowledgement workflows.
- Translating a business requirement into an automated solution.

---

## 👩‍💻 Author

**Ramya Achar**

Data Science & Analytics | AI Automation | Business Analytics

- GitHub: [RamyaAchar34](https://github.com/RamyaAchar34)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/ramya-achar-916b8b327)

---

⭐ If you find this project interesting, feel free to explore the workflow and share your feedback!

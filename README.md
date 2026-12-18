# Customer Support AI Agent 🤖

## 📌 About the Project

I built this Customer Support AI Agent using **n8n and Google Gemini** to make customer support faster and easier.

The chatbot can answer common customer questions by referring to FAQs stored in Google Sheets. If it cannot find the right answer or a customer needs additional help, it sends an email notification to the support team through Gmail.

The main idea behind this project is to reduce repetitive support work and make it easier for customers to get help.

## 🎯 What I Wanted to Achieve

- Build a chatbot that can respond to customer questions automatically.
- Use FAQs to provide relevant answers.
- Reduce the amount of repetitive manual work.
- Identify questions that need human support.
- Notify the support team through email when necessary.

## 🛠️ Tools and Technologies

- **n8n** – To build and automate the workflows.
- **Google Gemini** – To understand customer questions and generate responses.
- **Google Sheets** – To store customer support FAQs.
- **Simple Vector Store** – To store and retrieve FAQ information.
- **Gmail** – To notify the support team when human assistance is needed.

## ⚙️ How I Built It

I created two separate workflows for this project.

### 1. FAQ Storage Workflow

This workflow prepares the FAQ information so the AI agent can use it.

- First, I stored frequently asked questions and answers in Google Sheets.
- Then, I connected Google Sheets to the Default Data Loader.
- I used Gemini Embeddings to convert the FAQ information into embeddings.
- Finally, I stored the information in the Simple Vector Store.

### 2. Customer Support Chatbot Workflow

This workflow handles customer conversations.

- The Chat Trigger receives the customer's message.
- The AI Agent processes the question using Google Gemini.
- The agent retrieves relevant information from the FAQ knowledge base.
- It generates a response based on the available information.
- An IF node checks whether the query needs human assistance.
- If human support is required, Gmail sends a notification to the support team.

## 🔄 How the Workflow Works

**Customer Message → AI Agent → FAQ Retrieval → Response / Human Escalation**

- **When an answer is available:** The chatbot responds to the customer.
- **When human assistance is needed:** An email notification is sent to the support team.

## 🧪 Some Questions I Used for Testing

| Customer Question | Expected Result |
|---|---|
| What is your return policy? | Answer from the FAQ |
| How many days do I have to return a product? | Retrieve the return policy |
| I received a damaged product. | Escalate to support |
| I want to speak to a human. | Send an email notification |
| My refund has not arrived. | Escalate if human assistance is needed |

## 🚀 Key Features

- AI-powered customer conversations.
- Automatic FAQ-based responses.
- Knowledge retrieval using a vector store.
- Human support escalation.
- Email notifications through Gmail.
- Automated workflows using n8n.

## 📚 What I Learned

While building this project, I got practical experience with:

- Creating AI-powered workflows in n8n.
- Connecting Google Gemini with AI agents.
- Building a simple FAQ knowledge base.
- Working with embeddings and vector databases.
- Using IF conditions to control workflow execution.
- Integrating Gmail for email notifications.

## 📸 Workflow Screenshots

### 1. FAQ Storage Workflow

![FAQ Storage Workflow](faq-storage-workflow.png)

### 2. Customer Support Chatbot Workflow

![Customer Support Chatbot](customer-support-chatbot.png)

## 👨‍💻 Final Thoughts

This project helped me understand how AI agents can be used to solve real-world customer support problems.

It was a great learning experience because I got to work with AI, workflow automation, knowledge retrieval, and email integration in one project.

I'm looking forward to building more AI-powered automation projects and improving my skills!

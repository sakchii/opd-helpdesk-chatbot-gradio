# opd-helpdesk-chatbot-gradio
 Multilingual OPD help-desk chatbot built only with prompts (Gemini + Gradio in Google Colab).
# 🤖 OPD Help-Desk Chatbot | AI-Powered Hospital Assistant

📚 **Course:** Prompt Engineering, AI & ML  
🎓 **Programme:** MBA Healthcare – Chitkara Business School  
📅 **Day:** 1  
✍️ **Author:** [Your Name]

---

## 🎯 Project Overview

This project focuses on building an AI-powered **OPD Help-Desk Chatbot** for a fictional hospital named *Sunrise Multispeciality Hospital*.

The chatbot is designed to assist patients and visitors by providing basic hospital-related information, reducing repetitive help-desk queries, and improving access to information.

It supports three languages: **English, Hindi, and Punjabi**, making hospital information more accessible to different users.

## 🏥 Key Features

- 🕒 **OPD Timings:** Provides information about outpatient department timings.
- 💰 **Consultation Fees:** Answers basic queries related to consultation charges.
- 🛡️ **Insurance Information:** Responds to general insurance-related questions.
- 🌐 **Multilingual Support:** Communicates in English, Hindi, and Punjabi.
- 🚫 **Medical Safety Guardrails:** Refuses to provide medical diagnoses, prescriptions, or treatment advice.
- 🚨 **Emergency Handling:** Directs users to call India's emergency ambulance number **108** in emergencies.

## ⚙️ How I Built It

The chatbot was developed using prompt engineering and AI tools rather than writing the chatbot logic from scratch.

### Development Process

1. **System Prompt Design:** Created a system prompt defining the chatbot's role, hospital knowledge, response format, and safety guardrails.
2. **Environment Setup:** Ran the chatbot in Google Colab using the Gemini API and a Gradio chat interface (Prompt Studio).
3. **Prompt Testing:** Modified the system prompt and observed changes in chatbot responses.
4. **A/B Testing:** Compared weak and strong prompts to evaluate response quality and consistency.
5. **NotebookLM Analysis:** Uploaded the testing session to NotebookLM to identify which prompts performed better.

## 🧠 My System Prompt

The final system prompt defines the chatbot's behaviour, responsibilities, and limitations.

> [Paste your final system prompt here.]

## 📸 Screenshots & Demo

The following screenshot demonstrates the chatbot responding to a user query in Hindi.

![Hindi Chatbot Response](screenshots/day1-chatbot-hindi-answer.png)

## 💡 What I Learned

- System prompts play an important role in defining an AI chatbot's behaviour and responses.
- Guardrails help prevent AI from providing inappropriate or unsafe medical advice.
- Multilingual AI chatbots can make basic hospital information more accessible to diverse patient populations.
- Prompt testing and A/B comparison help improve chatbot performance.

## 📁 Project Files

| File | Description |
|---|---|
| 📓 `Day1_Your_First_Hospital_Chatbot.ipynb` | Google Colab notebook containing the chatbot implementation |
| 📊 `prompt_log_day1.csv` | Record of prompts tested during the project |
| 📝 `notebooklm_source_pack_day1.md` | Source material uploaded to NotebookLM |
| 📄 `Day1_Lab_Report.docx` | Project documentation and lab report |
| 📸 `screenshots/` | Chatbot screenshots and response examples |

## 🛠️ Technologies & Skills Demonstrated

**Technologies:**
- Google Gemini API
- Google Colab
- Gradio
- NotebookLM

**Skills:**
- 🤖 System Prompt Engineering
- 🛡️ AI Safety & Guardrails
- 🌐 Multilingual Chatbot Design
- ⚖️ A/B Prompt Testing
- 📊 AI Output Evaluation
- 🏥 Healthcare AI Applications

**Course Learning Outcomes:** CLO01–CLO03

## 🤝 AI Usage & Transparency

- **AI Model:** Google Gemini
- **Interface:** Gradio
- **Hospital:** Sunrise Multispeciality Hospital (fictional).
- No real patient information or confidential healthcare data was used.
- Prompt design, testing, evaluation, and final conclusions are my own.

---

⭐ **Key Takeaway:** AI chatbots can simplify routine hospital communication, but healthcare applications must prioritise patient safety, accurate information, and clear boundaries between administrative assistance and medical advice.

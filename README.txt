
# 🚀 GitHub Lead Generation Workflow (n8n)

## 📌 Overview
This project is an automated lead generation workflow built using n8n. It extracts GitHub stargazers, enriches user data, filters high-value leads, generates an AI-based pitch, and sends the results to Discord.

---

## ⚙️ Workflow Logic

1. Fetch stargazers using GitHub API  
2. Extract usernames (login)  
3. Fetch user profile via `/users/{username}` endpoint  
4. Apply filter:
   - Followers > 100 OR Public Repos > 50  
   - Others are ignored  
5. Use AI to analyze Bio & Company  
6. Generate 1-line sales pitch  
7. Send formatted output to Discord  

---

## 📊 Output Format

High Value Lead
Name: <username>
Bio: <bio>
Pitch: <AI generated message>

---

## ⚠️ API Handling

GitHub API rate limits were handled using:
- Proper request structure  
- Controlled workflow execution  
(No excessive parallel requests)

---

## 📸 Proof

- Workflow executed successfully  
- Discord message received  

---

## 📂 Submission Files

- workflow.json  
- screenshot.png  
- demo video  

---

## ✅ Status

✔ Completed  
✔ Workflow running  
✔ Output generated  

---

## 👨‍💻 Author

Kandula Manikanta

 Demo Video Recorder link(https://drive.google.com/file/d/1dpxH8iMZ1tt6AZEcvda9oYeLBZGhuBU-/view?usp=sharing)
---

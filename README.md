# API / SSO Basics Demo

This project is a simple **Python script** created to practice making API calls and understanding authentication tokens.  
It demonstrates the basics of **APIs and SSO (Single Sign-On)**, both commonly used in SaaS and enterprise support.  

---

## 🔹 Features
- Fetches **GitHub user data** using public API  
- Demonstrates **token-based authentication** (similar to SSO)  
- Shows how APIs return data in **JSON format**  
- Explains difference between **API authentication and SSO login**  

---

## 🔹 Files
- `api_demo.py` → Python script to call GitHub API  

---

## 🔹 How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com/beingralph/api-sso-demo.git
   cd api-sso-demo
2. Run the script:
   ```bash
   python api_demo.py
3. Output:
-  GitHub user name
-  Public repositories count
-  Followers count   

---

## 🔹 Debugging Steps
1. Try running without authentication → works with public data.
2. Add a **GitHub token** in headers → allows access to private or higher-rate data.
3. Compare **401 Unauthorized** errors → learn how token authentication fixes it.

---

## 🔹 Why This Project Matters
Support engineers often deal with issues related to **APIs and authentication failures**.
This demo simulates real-world scenarios where:
- A user cannot authenticate due to **expired token**.
- API calls fail with **401/403 errors**.
- SSO integration requires understanding **tokens and identity providers**.
By practicing this, one gains confidence in **API troubleshooting** and **authentication basics**.

---

## 🔹 Example Screenshot

![API SSO Demo screenshot](screenshot.png)
---

👨‍💻 Author: **Raghav Yadav**  
📌 GitHub: [beingralph](https://github.com/beingralph)
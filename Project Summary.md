**Project Summary & Technology Stack**

The project is a **Private, AI-Powered Mail Manager** designed to run on a local workstation. Its goal is to automatically sort incoming emails from multiple accounts (Gmail, iCloud) into user-defined categories, provide regular reports, and allow for continuous improvement through a "human-in-the-loop" workflow.

* **Main Functionality:**  
  1. **Hybrid Classification:** It uses a powerful local **LLM** (Large Language Model) to perform a one-time, high-quality labeling of existing emails to create a training dataset. A lightweight and fast **Classic ML** model is then trained on this data to handle real-time, 24/7 email sorting with minimal resource usage.  
  2. **Automated Reporting:** A scheduled script generates a daily HTML digest of all sorting actions and emails it to the user for review.  
  3. **Correction & Retraining:** The report contains links to a local web UI where the user can correct any misclassifications. A separate script allows for retraining the Classic ML model with this corrected data, continuously improving its accuracy.  
* **Technology Stack:**  
  * **Core Language:** Python  
  * **Email Handling:** google-api-python-client (for Gmail), imaplib & smtplib (for iCloud & sending reports).  
  * **AI & ML:** Ollama with a Llama 3 8B model for labeling; Scikit-learn for the real-time classifier.  
  * **Database:** SQLite for logging actions and storing labeled data.  
  * **Web UI & API:** FastAPI for the correction API and Jinja2 for HTML templating.  
  * **Configuration:** .env files for secure storage of credentials and settings.  
  * **Task Automation:** Makefile for streamlined development commands (install, run, test, etc.).  
  * **Scheduling:** cron (Linux/macOS) or Windows Task Scheduler.
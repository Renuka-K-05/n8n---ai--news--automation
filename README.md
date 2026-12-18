# n8n---ai--news--automation
# n8n AI News Automation 📰🤖

An automated **n8n** workflow that fetches top global tech and AI news daily, summarizes the top headlines using **Google Gemini**, and delivers a clean morning briefing straight to your **Gmail** inbox.

![Workflow Screenshot](workflow-preview.png)

## ⚙️ How It Works

This workflow runs automatically on a daily schedule using the following pipeline:

1. **Schedule Trigger:** Wakes up the workflow automatically every day at a scheduled time (e.g., 7:00 AM).
2. **RSS Read:** Fetches the latest tech and AI articles from a configured RSS feed.
3. **Limit:** Filters the incoming feed down to the **top 10 newest articles** to keep the digest concise.
4. **Aggregate:** Bundles all 10 news items into a single data package so the AI can summarize them together in one pass.
5. **Basic LLM Chain + Google Gemini:** Sends the aggregated headlines and summaries to Google Gemini to generate a structured, easy-to-read morning briefing.
6. **Gmail (Send a message):** Emails the final AI-generated summary directly to your inbox.

## 🛠️ Prerequisites

Before importing this workflow, make sure you have:
* An **n8n** account (n8n Cloud or self-hosted)
* A **Google Gemini API Key** (from Google AI Studio)
* A **Gmail** account connected via OAuth2 in n8n

## 🚀 Setup & Installation

1. **Download the Workflow:** Download the `n8n-ai-news-automation.json` file from this repository.
2. **Import into n8n:** 
   * Open your n8n workspace and create a new workflow.
   * Click the **three dots (`...`)** next to the workflow name and select **Import from File**.
   * Upload the `.json` file.
3. **Connect Your Credentials:**
   * Open the **Google Gemini** node and select/add your Google AI API credentials.
   * Open the **Gmail (Send a message)** node, connect your Google account, and enter your recipient email address.
4. **Customize Your Feed & Schedule:**
   * Update the **Schedule Trigger** to your preferred delivery time and timezone.
   * *(Optional)* Swap the URL in the **RSS Read** node with any tech or news RSS feed you prefer.
5. **Publish:** Click **Publish** in the top-right corner of the n8n editor to activate your daily schedule.

## 📄 License

This project is open-source and free to use or modify for personal and educational automation workflows.


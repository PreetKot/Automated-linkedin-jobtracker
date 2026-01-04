# 🚀 Automated LinkedIn Job Tracker with AI

![LinkedIn Job Tracker Banner](./Ai-linkedin-apply.jpeg)

An intelligent automation workflow built with n8n that automatically tracks LinkedIn job postings, analyzes them using Google Gemini AI, and organizes everything in Google Sheets with personalized cover letters.

## ✨ Features

- **🔄 Automated Job Monitoring**: Scheduled RSS feed reader that checks for new LinkedIn job postings daily
- **🤖 AI-Powered Analysis**: Uses Google Gemini to extract technical skills and analyze job descriptions
- **📝 Auto-Generated Cover Letters**: Creates personalized cover letters based on job requirements
- **📊 Smart Organization**: Automatically updates Google Sheets with structured job data
- **⏰ Daily Schedule**: Runs automatically every day at 10:00 AM

## 🏗️ Workflow Architecture

The workflow consists of 5 main components:

1. **Schedule Trigger**: Initiates the workflow daily at 10:00 AM
2. **RSS Feed Reader**: Fetches new job postings from LinkedIn via RSS
3. **LLM Chain**: Processes job data with AI to extract insights
4. **Google Gemini AI**: Powers the intelligent analysis and content generation
5. **Google Sheets Integration**: Stores and organizes all job application data

## 📋 Data Extracted

The workflow extracts and structures the following information:

- **Job Title**: Position name from the listing
- **Job Link**: Direct URL to the LinkedIn posting
- **Published Date**: When the job was posted
- **Company & Description**: Detailed information about the company and role
- **Required Skills**: Technical skills extracted from the job description
- **Cover Letter**: AI-generated personalized cover letter

## 🛠️ Setup Instructions

### Prerequisites

- [n8n](https://n8n.io/) installed (self-hosted or cloud)
- Google Sheets API access
- Google Gemini API key
- LinkedIn job search RSS feed URL

### Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/PreetKot/Automated-linkedin-jobtracker.git
   cd Automated-linkedin-jobtracker
   ```

2. **Import the workflow into n8n**
   - Open your n8n instance
   - Go to **Workflows** → **Import from File**
   - Select `Automated LinkedIn Job Tracker with AI.json`

3. **Configure the RSS Feed**
   - Update the RSS feed URL in the "RSS Feed LinkedIn" node
   - Replace with your custom LinkedIn job search RSS feed from [FetchRSS](https://fetchrss.com/)

4. **Set up Google Gemini API**
   - Add your Google Gemini API credentials in n8n
   - Configure the "Google Gemini Chat Model" node

5. **Connect Google Sheets**
   - Create a new Google Sheet or use an existing one
   - Add columns: `Title`, `Link`, `Published Date`, `About Company and job description`, `skills`, `Cover letter`
   - Update the Google Sheets node with your spreadsheet ID
   - Authorize n8n to access your Google Sheets

6. **Customize the Schedule** (Optional)
   - Modify the "Schedule Trigger" node to run at your preferred time
   - Default: Daily at 10:00 AM

7. **Activate the workflow**
   - Click the toggle to activate the workflow
   - The workflow will now run automatically based on your schedule

## 🎯 How It Works

```mermaid
graph LR
    A[Schedule Trigger<br/>Daily at 10 AM] --> B[RSS Feed Reader<br/>LinkedIn Jobs]
    B --> C[AI Analysis<br/>Google Gemini]
    C --> D[Extract Skills &<br/>Generate Cover Letter]
    D --> E[Update<br/>Google Sheets]
```

1. The workflow triggers automatically at the scheduled time
2. Fetches new job postings from the LinkedIn RSS feed
3. Sends job data to Google Gemini for AI analysis
4. Extracts technical skills and generates a personalized cover letter
5. Appends or updates the data in Google Sheets

## 📊 Google Sheets Structure

Your Google Sheet will be automatically populated with:

| Title | Link | Published Date | About Company and job description | skills | Cover letter |
|-------|------|----------------|-----------------------------------|--------|--------------|
| Software Engineer | [link] | 2026-01-04 | Company info and role details | Python, JavaScript, React | Dear Hiring Manager... |

## 🔧 Customization

### Modify AI Prompt

Edit the "Basic LLM Chain" node to customize how the AI analyzes job postings and generates cover letters. The current prompt instructs the AI to act as a professional career advisor.

### Change Schedule

Adjust the trigger frequency in the "Schedule Trigger" node:
- Hourly
- Daily at specific time
- Weekly
- Custom cron expression

### Add More Data Fields

Extend the structured output parser to extract additional information like:
- Salary range
- Experience level
- Location
- Company size

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Report bugs
- Suggest new features
- Submit pull requests

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**PreetKot**
- GitHub: [@PreetKot](https://github.com/PreetKot)

## ⭐ Support

If you find this project helpful, please consider giving it a star on GitHub!

## 🔗 Related Resources

- [n8n Documentation](https://docs.n8n.io/)
- [Google Gemini API](https://ai.google.dev/)
- [FetchRSS - Convert any site to RSS](https://fetchrss.com/)
- [Google Sheets API](https://developers.google.com/sheets/api)

---

**Note**: Make sure to keep your API keys and credentials secure. Never commit them to version control.
# Send pre-meeting Slack briefings using Google Calendar, Notion, GitHub, and Jira

Automatically pull context from Google Calendar, Notion, GitHub, and Jira ahead of a scheduled meeting and post a briefing to Slack. Walk in prepared, every time.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/13224-send-pre-meeting-slack-briefings-using-google-calendar-notion-github-and-jira/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Send pre-meeting Slack briefings using Google Calendar, Notion, GitHub, and Jira workflow in the n8n editor](workflow-canvas.png)

This n8n template from Intuz provides a complete and automated solution for preparing and delivering context-rich briefings directly to attendees before every meeting.

It acts as an AI-powered executive assistant, gathering relevant information from all your key work tools to ensure everyone arrives prepared and aligned.

## Who's this workflow for?

* Engineering Managers & Team Leads
* Product Managers & Project Managers
* Scrum Masters & Agile Coaches
* Any team that holds regular status, planning, or technical meetings.

## How it works

### 1. Trigger on New Calendar Event

The workflow starts automatically whenever a new meeting is created in a designated Google Calendar.

### 2. Fetch Previous Context

It immediately connects to Notion to retrieve the notes from the most recent past meeting, ensuring continuity.

### 3. Wait for the Right Moment

The workflow calculates a time 15 minutes before the meeting's scheduled start and pauses its execution until then.

### 4. Gather Real-Time Project Data

Just before the meeting, the workflow wakes up and:

* Extracts keywords from the meeting title.
* Searches GitHub for recent Pull Requests (PRs) relevant to those keywords.
* Searches Jira for any tickets or issues that match the meeting's topic.

### 5. Build the Intelligent Briefing

It assembles all the gathered information—previous notes from Notion, current PRs from GitHub, and relevant tickets from Jira—into a single, beautifully formatted Slack message.

### 6. Deliver to Each Attendee

The workflow identifies all attendees from the Google Calendar invite, finds their corresponding Slack profiles via email, and sends the personalized briefing as a Direct Message (DM) to each one, ensuring everyone is prepared just in time.

## Key Requirements to Use This Template

1. **n8n Instance:** An active n8n account (Cloud or self-hosted).
2. **Google Calendar Account:** To trigger the workflow on new events.
3. **Notion Account:** With a dedicated database for storing meeting notes.
4. **GitHub Account:** To search for relevant pull requests.
5. **Jira Cloud Account:** To search for relevant project tickets.
6. **Slack Workspace & App:** A Slack workspace where you have permission to install an app. You will need a Bot Token with the necessary permissions.

## Setup Instructions

### Google Calendar Trigger

In the **"Capture New Google Calendar Event"** node, connect your Google Calendar account and select the calendar you want to monitor.

### Notion Connection

* In the **"Get Last Meeting Notes"** node, connect your Notion account.
* Select the Notion Database ID that contains your meeting notes.

### GitHub & Jira Connections

* In the **"Get PRs from Repo"** node, connect your GitHub account and select the repository to search.
* In the **"Get Jira Issues Related to Meeting"** node, connect your Jira Cloud account. You can customize the JQL query if needed.

### Slack Configuration (Crucial Step)

1. **Create a Slack App:** Go to [api.slack.com/apps](https://api.slack.com/apps), create a new app, and install it to your workspace.
2. **Set Permissions:** In your app's **"OAuth & Permissions"** settings, add the following Bot Token Scopes:

   * `chat:write` — to send messages
   * `users:read.email` — this is critical for looking up attendees
3. Reinstall the app to your workspace.
4. **Get Bot Token:** Copy the **"Bot User OAuth Token"** (it starts with `xoxb-`).
5. **Connect in n8n:**

   * In the **"Get User Slack Info from Email"** node, click **"Header Parameters"** and replace `{{ slack oauth token }}` with your actual Bot Token.
   * In the **"Send Meeting Context in Slack DM"** node, connect your Slack credentials using the same Bot Token.

### Activate the Workflow

Save the workflow and toggle the **"Active"** switch to ON. Your automated pre-meeting bot is now live!

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**Does it summarize the meeting afterward, or prepare beforehand?**
Beforehand — it's a pre-meeting briefing tool. It pulls context from Google Calendar, Notion, GitHub, and Jira ahead of a scheduled meeting and posts a Slack briefing so you walk in prepared.

## Related n8n templates from Intuz

- [Automate GitHub Pull Requests and JIRA Updates from Git Commits](https://github.com/Intuz-production/Automate-GitHub-PRs-Jira-Updates-from-Git-Commits)
- [Automate GitHub, JIRA release notes with Google Gemini & notification over email](https://github.com/Intuz-production/Automate-GitHub-Jira-Release-Notes-with-AI)
- [Route Gmail Emails to Slack Channels Using AI](https://github.com/Intuz-production/AI-Powered-Gmail-to-Slack-Email-Routing)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)

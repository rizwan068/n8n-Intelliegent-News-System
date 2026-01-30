# 📰 Intelligent News System

An automated news intelligence workflow built with n8n that collects, analyzes, and delivers tech news insights using AI-powered categorization and impact assessment.
## Watch Demo Video 
**Here Is the Link:** [AI Intelligent News System](https://youtu.be/LzP8ouowUV8)
## 🌟 Overview

This workflow automates the entire news intelligence pipeline: it fetches the latest tech articles from TechCrunch, uses GPT-4 Mini to analyze each article, categorizes them into business-relevant topics, assesses their impact, and automatically notifies your team about high-priority news.

## ✨ Key Features

- **📡 Automated News Collection**: Daily RSS feed monitoring from TechCrunch
- **🤖 AI-Powered Analysis**: GPT-4 Mini analyzes each article for relevance and impact
- **📊 Smart Categorization**: Automatically categorizes news into 8 key business areas
- **💾 Persistent Storage**: Saves all analyzed articles to Google Sheets for historical tracking
- **🚨 Priority Alerts**: Email notifications for high-impact news only
- **⚡ Zero Manual Work**: Fully automated daily execution

## 🔧 How It Works

### Workflow Architecture

```
Schedule Trigger (8 AM Daily)
    ↓
RSS Feed Reader (TechCrunch)
    ↓
AI Agent (GPT-4 Mini Analysis)
    ↓
Data Merge (RSS + AI Insights)
    ↓
├── Google Sheets (Save All Articles)
└── Impact Filter (High Impact Only)
        ↓
    Email Formatter
        ↓
    Gmail Alert
```

### Node Breakdown

#### 1. **Schedule Trigger - Daily 8 AM Kickoff**
- Runs automatically every day at 8:00 AM
- No manual intervention required
- Initiates the entire workflow

#### 2. **RSS Read - Fetch TechCrunch News**
- Connects to TechCrunch RSS feed
- Extracts latest articles with title, date, content, URL, and categories
- Passes articles to AI for analysis

#### 3. **AI Agent - Intelligent Article Analysis**
- Uses GPT-4 Mini for cost-effective, fast analysis
- Categorizes articles into one of 8 approved categories
- Generates structured intelligence for each article

#### 4. **Output Parser - Validate Data Quality**
- Ensures AI responses are properly formatted
- Validates all required fields are present
- Prevents malformed data from entering the system

#### 5. **Merge - Combine RSS + AI Data**
- Combines original article data with AI analysis
- Creates enriched records with complete information

#### 6. **Google Sheets - Save All Articles**
- Stores every analyzed article in a central database
- Creates permanent, searchable records
- Enables trend analysis and historical tracking

#### 7. **If Filter - High Impact Only**
- Filters articles by impact score
- Only "High" impact articles proceed to email
- Reduces notification noise

#### 8. **Code - Format Email HTML**
- Converts articles into professional HTML email
- Creates dynamic subject lines
- Formats multiple articles into a digest

#### 9. **Gmail - Send Email Alert**
- Delivers formatted digest to your team
- Only sends when high-impact news is detected
- Professional, executive-ready formatting

## 📋 Categories

The AI categorizes articles into these business intelligence areas:

1. **Startups** - New companies, funding rounds, startup ecosystem
2. **Venture Capital** - VC trends, investment strategies, funding news
3. **Artificial Intelligence** - AI breakthroughs, applications, research
4. **SaaS** - Software as a Service products, platforms, trends
5. **FinTech** - Financial technology innovations, digital payments
6. **Cybersecurity** - Security threats, protection technologies
7. **Web3 & Crypto** - Blockchain, cryptocurrency, decentralized tech
8. **Climate Tech** - Environmental technology, sustainability solutions

If an article doesn't fit any category, it's marked as "Needs Review" for manual assessment.

## 📊 AI Analysis Output

For each article, the AI generates:

- **Headline**: Concise 1-2 sentence summary
- **Key Trend**: Single most relevant category
- **Intelligence Briefing**: 2-3 sentence business impact analysis
- **Impact Score**: High, Medium, or Low business impact rating
- **Recommended Actions**: List of actionable next steps for teams

## 🚀 Setup Instructions

### Prerequisites

- n8n instance (self-hosted or cloud)
- OpenAI API key (for GPT-4 Mini)
- Google account with Sheets API access
- Gmail account for sending notifications

### Installation Steps

1. **Import the Workflow**
   - Download `Intelligent_News_System.json`
   - In n8n, go to Workflows → Import from File
   - Select the downloaded JSON file

2. **Configure OpenAI Credentials**
   - Create an OpenAI API account and get your API key
   - In n8n, add OpenAI credentials to the "OpenAI Chat Model" node
   - Model is set to `gpt-4.1-mini` for optimal cost/performance

3. **Set Up Google Sheets**
   - Create a new Google Sheet named "News Intelligence"
   - Add a sheet tab named "Data Feed"
   - Add these column headers: `Date`, `Headline`, `Key Trend`, `Intelligence Briefing`, `Impact`, `Recommended Actions`, `Source`
   - Connect Google Sheets OAuth2 credentials in n8n
   - Update the Document ID in the Google Sheets node

4. **Configure Gmail**
   - Connect Gmail OAuth2 credentials in n8n
   - Update the email address in the "Gmail - Send Email Alert" node
   - Set Your`gmail.com`

5. **Customize (Optional)**
   - Change the RSS feed URL to monitor different sources
   - Adjust the schedule trigger time (default: 8 AM)
   - Modify categories in the AI Agent prompt
   - Change impact filter threshold

6. **Activate the Workflow**
   - Click "Active" toggle in the top right
   - The workflow will now run automatically every day at 8 AM

## 🎯 Use Cases

- **Investment Firms**: Track market trends and startup activity
- **Corporate Strategy**: Monitor competitive intelligence
- **Research Teams**: Aggregate industry developments
- **Executive Briefings**: Daily digest of relevant news
- **Trend Analysis**: Historical tracking of technology shifts

## 📈 Data Storage

All analyzed articles are saved to Google Sheets with these fields:

| Field | Description |
|-------|-------------|
| Source | Original article URL |
| Date | Publication date |
| Headline | AI-generated summary |
| Key Trend | Assigned category |
| Intelligence Briefing | Business impact analysis |
| Impact | High/Medium/Low score |
| Recommended Actions | Actionable next steps |

## 🔔 Email Notifications

**When**: Only when high-impact articles are detected  
**Format**: Professional HTML digest  
**Contents**: 
- Dynamic subject line with article count
- Headline for each high-impact article
- Intelligence briefing
- "Read More" link to original source

## 🛠️ Customization Options

### Change News Source
Replace the RSS feed URL in the "RSS Read" node:
```
https://techcrunch.com/feed/
```

### Adjust Categories
Edit the prompt in the "AI Agent" node to add/remove categories:
```
Approved Categories:
- Your Category 1
- Your Category 2
...
```

### Modify Schedule
Change the trigger time in the "Schedule Trigger" node:
```json
"triggerAtHour": 8  // 24-hour format
```

### Update Email Recipients
Change the email address in the "Gmail" node:
```json
"sendTo": "your-email@example.com"
```

## 💰 Cost Considerations

- **OpenAI API**: ~$0.00015 per article (GPT-4 Mini)
- **n8n**: Free (self-hosted) or cloud pricing
- **Google Sheets**: Free
- **Gmail**: Free

For 50 articles/day: approximately **$0.0075/day** or **$2.25/month** in OpenAI costs.

## 🐛 Troubleshooting

### Articles not being saved to Google Sheets
- Verify Google Sheets credentials are connected
- Check that the Document ID matches your sheet
- Ensure the sheet name is "Data Feed"

### No email alerts received
- Confirm Gmail credentials are properly configured
- Check that at least one article has "High" impact score
- Verify recipient email address is correct

### AI analysis failing
- Verify OpenAI API key is valid and has credits
- Check API rate limits haven't been exceeded
- Review error logs in n8n execution history

### Workflow not triggering
- Ensure workflow is set to "Active"
- Check schedule trigger settings
- Review timezone configuration

## 📝 Best Practices

1. **Monitor Google Sheets**: Regularly check for articles marked "Needs Review"
2. **Review Impact Scores**: Adjust filter threshold based on email volume
3. **Update Categories**: Refine categories based on business needs
4. **Track Costs**: Monitor OpenAI API usage monthly
5. **Test Changes**: Use manual execution before deploying modifications

## 🔒 Security Notes

- Keep API keys secure and never commit to public repositories
- Use OAuth2 for Google services (more secure than API keys)
- Regularly rotate credentials
- Monitor workflow execution logs for anomalies

## 🤝 Contributing

To improve this workflow:
1. Fork the repository
2. Make your changes
3. Test thoroughly with manual execution
4. Submit a pull request with clear description of improvements

## 📄 License

This workflow is provided as-is for educational and commercial use.

## 🆘 Support

For issues or questions:
- Review the n8n documentation: https://docs.n8n.io
- Check OpenAI API status: https://status.openai.com
- Open an issue in this repository

## 🔄 Version History

- **v1.0**: Initial release with TechCrunch integration, GPT-4 Mini analysis, and email alerts

## 🙏 Acknowledgments

- Built with [n8n](https://n8n.io) - Free and open-source workflow automation
- Powered by [OpenAI GPT-4 Mini](https://openai.com) - Cost-effective AI analysis
- Data storage via [Google Sheets](https://sheets.google.com)

---



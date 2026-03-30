# Python File & Report Automation

## Overview
A Python automation script that organises client files by category and sends scheduled email summary reports — reducing manual admin time significantly.

## Problem
In campaign and event coordination roles, large volumes of files (assets, briefs, reports) accumulate quickly. Sorting them manually and sending status updates wastes hours every week.

## Solution
This script automatically:
- Sorts files into categorised folders based on file type and metadata
- Generates a summary report (CSV)
- Sends the report via Gmail API to a specified recipient list on a schedule

## Tech Stack
- Python 3.x
- Pandas
- OS / Shutil
- SMTP / Gmail API
- Schedule

## Features
- Automated file organisation by type (images, docs, data)
- Weekly email report with summary statistics
- Configurable folder paths and recipient list via `.env`
- Logs all actions to `activity_log.txt`

## How to Run
```bash
# Clone the repo
git clone https://github.com/HermonAsmerom/python-automation

# Install dependencies
pip install -r requirements.txt

# Add your Gmail credentials to .env
cp .env.example .env

# Run the script
python automation.py
```

## Screenshots
*(Add screenshots of sorted folders and sample email output here)*

## Key Learnings
- How to authenticate with the Gmail API using OAuth2
- Using Pandas to generate summary DataFrames from file metadata
- Scheduling recurring tasks without a server using the `schedule` library

## Next Steps
- Add Slack notification support
- Deploy as a cloud function on AWS Lambda
- Build a simple dashboard to visualise file activity over time

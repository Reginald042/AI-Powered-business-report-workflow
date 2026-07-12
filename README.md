# AI-Powered Business Reporting Workflow

An AI-powered business reporting workflow built with n8n that automates data collection, analysis, and report generation. Instead of manually compiling reports from multiple departments, the workflow gathers the latest business data, analyzes it using AI, and emails actionable insights directly to stakeholders.

## Features

- Automated scheduled execution every 2 days
- Retrieves data from multiple Google Sheets
- Standardizes date formats for accurate filtering
- Processes only newly added records
- Merges Sales, Marketing, and Customer Support data
- Aggregates data into a single business dataset
- Uses AI to generate business insights and recommendations
- Automatically emails a comprehensive business report

## Workflow Overview

1. Schedule Trigger starts the workflow every 2 days.
2. Retrieves business data from:
   - Sales
   - Marketing
   - Customer Support
3. Standardizes dates using a Date & Time node.
4. Filters records from the latest reporting window.
5. Merges all department data.
6. Aggregates records into one dataset.
7. Converts the data into structured JSON.
8. Sends the dataset to an AI model for analysis.
9. AI generates:
   - Sales performance analysis
   - Marketing performance insights
   - Customer support trend analysis
   - Actionable business recommendations
10. Emails the completed report to stakeholders.

## Technologies

- n8n
- Google Sheets
- OpenAI
- Gmail
- JSON
- Workflow Automation

## Benefits

- Eliminates repetitive manual reporting
- Saves time through automation
- Produces consistent AI-generated business insights
- Scales reporting with minimal human intervention

## What I Learned

Building this workflow reinforced that AI is only as effective as the data it receives. Properly filtering, merging, aggregating, and structuring data is just as important as selecting the AI model. Effective data preparation significantly improves the quality and reliability of AI-generated insights.

## License

This project is licensed under the MIT License.

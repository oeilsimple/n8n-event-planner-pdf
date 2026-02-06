# n8n Event Planner PDF Automation

An intelligent automation workflow that transforms event form submissions into beautifully formatted PDF planners using n8n, Google APIs, and AI-powered data processing.

## Overview

This project automates the complete lifecycle of event planning documentation. When users submit event details through a web form, the system processes their responses through an intelligent workflow that generates personalized PDF planners with organized timelines, vendor information, locations, and special notes.

The workflow leverages webhook triggers, Google Sheets for data storage, OpenAI GPT-5 for intelligent data parsing, and Google Slides API for dynamic PDF generation. The final documents are automatically stored in Google Drive and delivered via email.

## Features

- Webhook-based form submission handling with flexible integration support
- Automated data extraction and validation from Google Sheets
- AI-powered data processing using OpenAI GPT-5 for intelligent parsing and structuring
- Dynamic PDF generation with customizable templates via Google Slides API
- Intelligent text formatting and layout optimization for multi-column designs
- Automatic vendor categorization and contact information extraction
- Timeline organization with event sequencing and time-based sorting
- Automated file storage to Google Drive with organized folder structure
- Email delivery system with personalized messages and PDF attachments
- Support for multiple event types and custom template layouts

## Technology Stack

- **n8n** - Workflow automation engine and orchestration platform
- **Node.js** - Runtime environment for n8n execution
- **OpenAI GPT-5** - AI model for intelligent data parsing and JSON structuring
- **Google Sheets API** - Data storage and retrieval
- **Google Slides API** - Dynamic presentation generation and PDF export
- **Google Drive API** - File storage and management
- **Gmail API** - Automated email delivery
- **JavaScript** - Custom code nodes for data transformation and API request formatting
- **Wix Automations** - Optional form submission trigger (any webhook-compatible form works)

## Project Structure

```
.
├── workflows/
│   └── Wix Integration - n8n.json    # Complete n8n workflow configuration
├── public/
│   ├── n8n_screenshot.png            # Workflow visualization
│   ├── wedding-planner_template.png  # Sample PDF output
│   ├── suggestion-page_template.png  # Additional suggestions template
│   └── email_template.png            # Email delivery preview
├── README.md                          # Project documentation
└── LICENSE                            # MIT License
```

## Workflow Architecture

The automation follows a sequential processing pipeline:

1. **Webhook Trigger** - Receives form submission with unique submission ID
2. **Google Sheets Lookup** - Retrieves complete form data using submission ID
3. **AI Data Processing** - GPT-5 parses responses into structured JSON with categories:
   - Timeline events with timestamps
   - Vendor details with contact information
   - Location addresses and venue details
   - Special notes and requirements
   - Event metadata (names, date, time)
4. **Data Formatting** - Custom JavaScript nodes transform JSON into formatted text:
   - Multi-column layout generation
   - Text segmentation for optimal display
   - Vendor information splitting (left/right columns)
   - Timeline alignment (left/middle/right format)
5. **Slides Generation** - Google Slides API populates template with formatted data
6. **PDF Export** - Converts finalized slides to PDF format
7. **Storage & Delivery** - Uploads to Google Drive and sends via Gmail

## AI-Powered Data Processing

The workflow uses OpenAI GPT-5 to intelligently transform raw form responses into structured JSON. The AI agent handles:

- Natural language parsing of free-text responses
- Extraction of time-based information for timeline sequencing
- Vendor contact detail separation (name, phone, email)
- Location address formatting and venue consolidation
- Special request categorization and prioritization

Example structured output:

```json
{
  "timeline": [
    { "time": "09:00 AM", "data": ["Bride gets ready"] },
    { "time": "10:30 AM", "data": ["First look with groom"] }
  ],
  "vendors": [
    { 
      "header": "DJ or Band", 
      "name": "DJ Megladon", 
      "phone": "+1234567890", 
      "email": "djmegladon@gmail.com" 
    }
  ],
  "notes_details": [
    "Outdoor setup with floral arch",
    "Private dining for couple before reception"
  ],
  "locations": [
    { 
      "header": "Ceremony Location", 
      "address": "Al Qasr Ballroom, Dubai" 
    }
  ],
  "event_name_time": {
    "names": "John & Doe",
    "date": "12/13/2025",
    "time": "09:00 PM"
  }
}
```

## Setup and Installation

1. Install Node.js on your system
2. Run n8n locally:
   ```bash
   npx n8n
   ```
3. Import the workflow file from `workflows/Wix Integration - n8n.json`
4. Configure API credentials:
   - OpenAI API key for GPT-5 access
   - Google OAuth2 credentials for Sheets, Slides, Drive, and Gmail APIs
   - Webhook URL configuration
5. Update Google Sheets document ID in the workflow
6. Configure Google Slides template ID
7. Set up Google Drive folder for PDF storage
8. Test the workflow using Postman or form submission

## Configuration Requirements

Before running the workflow, you need to obtain and configure:

- OpenAI API key with GPT-5 access
- Google Cloud Project with enabled APIs (Sheets, Slides, Drive, Gmail)
- OAuth2 credentials (Client ID, Client Secret, Refresh Token)
- Google Sheets template with proper column structure
- Google Slides template with named text boxes for data insertion
- Webhook endpoint URL for form submissions

## Usage Notes

- The system works with any form platform that supports webhook triggers
- Manual testing is possible by adding data directly to Google Sheets
- Submission ID is the only required webhook parameter
- PDF output quality depends on form response completeness
- Template customization is supported through Google Slides modifications
- Multiple event types can use different template configurations

## Previews

**n8n Workflow Visualization:**

<img src="./public/n8n_screenshot.png" alt="n8n workflow" width="980" height="282" />

**Generated Event Planner PDF:**

<img src="./public/wedding-planner_template.png" alt="Event Planner Template Preview" width="300" height="400" />

**Event Suggestions Page:**

<img src="./public/suggestion-page_template.png" alt="Event Suggestions Preview" width="300" height="400" />

**Email Delivery Template:**

<img src="./public/email_template.png" alt="Email Preview" width="406" height="311" />

## Resources

- [Google Sheets Sample Template](https://docs.google.com/spreadsheets/d/1nLz-K7kj8Bp5IFjLjLgvLj8cLC-r2pkrV-yChMPfJaPs/view)
- [Suggestion Page Template](https://www.canva.com/design/DAG2Pp99ak8/3WrDB1LZoeQSrnFIzeDFGw/edit)

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this workflow for personal or commercial purposes.

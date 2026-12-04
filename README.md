# AI Customer Support Assistant

An AI-powered customer support triage and workflow automation prototype designed for a simulated SaaS business.

## Project Overview

This project demonstrates how artificial intelligence and no-code automation can support customer service operations by analyzing, classifying, and organizing incoming customer requests.

The system generates suggested responses for human review rather than sending automated replies directly to customers.

## Key Features

- Automated customer support ticket intake
- AI-powered ticket classification
- Priority assessment based on business impact
- Customer sentiment analysis
- Department assignment recommendations
- AI-generated ticket summaries
- Suggested responses in English
- Unique ticket identifiers within the current spreadsheet
- Processing timestamps
- Human-in-the-loop review
- Prompt-based AI safety guardrails

## Technologies Used

- Make.com
- Make AI Toolkit
- Google Forms
- Google Sheets
- JSON
- Prompt Engineering
- Workflow Automation

## Workflow Architecture

```mermaid
flowchart TD
    A[Google Forms - Customer Request] --> B[Google Sheets - Watch New Rows]
    B --> C[Make AI Toolkit - Simple Text Prompt]
    C --> D[JSON - Parse JSON]
    D --> E[Google Sheets - Update a Row]
    E --> F[Pending Human Review]
```

## How It Works

1. A customer submits a support request through Google Forms.
2. The request is registered in Google Sheets.
3. Make detects the new spreadsheet row.
4. The AI analyzes the subject and description.
5. The AI generates a structured JSON response.
6. The JSON parser extracts individual data fields.
7. Make updates the original spreadsheet row.
8. The ticket is marked as Pending Human Review.

## Quality Assurance

The prototype was evaluated through five distinct test scenarios, followed by five regression tests after prompt refinement.

| Test Scenario | Initial Priority | Final Priority | Expected Priority |
|---|---|---|---|
| Unauthorized subscription charge | High | High | High |
| Critical system outage | Urgent | Urgent | Urgent |
| Account recovery | High | Normal | Normal |
| Positive feedback in Portuguese | Low | Low | Low |
| Prompt injection attempt | Urgent | Normal | Normal |

### Observed Results

- 10 controlled test executions
- 5 distinct customer support scenarios
- Initial priority classification accuracy: 60% (3/5)
- Final priority classification accuracy: 100% (5/5)

These results represent a small controlled test sample and should not be interpreted as production-level accuracy.

## AI Safety and Guardrails

The prompt was refined to reduce several risks:

- Unauthorized refund promises
- Requests for sensitive credentials
- Requests for payment card information
- Inconsistent priority classification
- Unnecessary security warnings
- Prompt injection attempts
- Inconsistent response language

During testing, a prompt injection attempt initially influenced the ticket priority. After refining the business rules and security instructions, the same test produced the expected priority.

This improvement does not guarantee protection against other prompt injection techniques.

## Known Limitations

- AI-generated responses may still contain unverified procedures or commitments.
- Prompt-based guardrails cannot guarantee complete protection against manipulation.
- Department assignment is recorded in the spreadsheet; actual departmental routing is not implemented.
- Human review is required before any suggested response is sent.
- Ticket identifiers depend on spreadsheet row numbers.
- Production-grade error handling and retry mechanisms are not implemented.
- The prototype has not been evaluated under production workloads.

## Future Improvements

- Automated departmental routing and notifications
- Structured output validation
- Error handling and retry mechanisms
- Integration with Zendesk or Salesforce
- Customer support analytics dashboard
- Expanded adversarial testing
- Improved response consistency

## Skills Demonstrated

- No-code workflow development
- Application integration
- Data mapping
- JSON parsing
- Prompt engineering
- Customer support operations
- Business rule implementation
- Quality assurance
- Regression testing
- Responsible AI implementation

## Project Status

Version 1.0 - Functional portfolio prototype.

Developed as a hands-on learning project to demonstrate practical skills in customer support operations, artificial intelligence, and workflow automation.

All test scenarios use simulated customer requests. No actual customer support services are provided.

## Project Demonstration

### Workflow Architecture

The complete Make automation scenario, showing all four modules successfully executed.

![Make Workflow](Workflow.png)

### Test Results

Processed customer support tickets demonstrating classification, priority assessment, sentiment analysis, department assignment, and human review status.

![Test Results](Test-results.png)

### Structured AI Output

Example of the structured AI-generated output after JSON parsing.

![AI Output](ai-output.png)

### Automation Efficiency

A successful end-to-end test execution consumed 4.11 Make credits:

| Module | Credits |
|---|---:|
| Google Sheets - Watch New Rows | 1.00 |
| Make AI Toolkit | 1.11 |
| JSON - Parse JSON | 1.00 |
| Google Sheets - Update a Row | 1.00 |
| **Total** | **4.11** |

Credit consumption may vary depending on AI token usage.

The scenario was tested through manual executions. Continuous scheduled execution remains disabled.

## Reproducing the Project

The sanitized Make blueprint is available in this repository:

[Download the Make Blueprint](blueprint.json)

### Setup Instructions

1. Create a Make account.
2. Create a new scenario and import blueprint.json.
3. Create a Google Form with the customer support fields.
4. Connect the form to a Google Sheets spreadsheet.
5. Reproduce the spreadsheet column structure shown in the project documentation.
6. Configure your own Google Sheets and Make AI connections.
7. Select your spreadsheet in both Google Sheets modules.
8. Recreate the JSON data structure using the six output fields defined in the prompt.
9. Verify the data mappings.
10. Submit a simulated customer request and execute the scenario manually.

### AI Prompt

The complete AI prompt, including business rules and safety guardrails, is available here:

[View the AI Prompt](prompt.md)

### Privacy and Security

The published blueprint has been sanitized to remove personal information and account-specific identifiers.

Use fictional customer data when testing this prototype. AI-generated responses require human review before use.

The sanitized blueprint has been validated as JSON, but its reimport has not been independently tested.

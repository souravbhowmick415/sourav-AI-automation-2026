# AI-Powered Gmail PDF Data Extraction & Automation

## Project Overview

This project demonstrates a workflow that takes customer information
from PDF attachments received through Gmail, uses a Large Language Model
(LLM) to convert extracted content into structured JSON, separates the
customer records, and prepares them for insertion into Airtable.

The objective is to reduce manual data-entry effort and demonstrate how
AI can be combined with workflow automation for document processing.

## Workflow

**Gmail → Loop Over Items → PDF Extraction → Data Pre-processing → LLM →
JSON Parsing → Split Customer Records → Airtable**

## How the Workflow Works

1.  **Gmail trigger / retrieval** --- Retrieves emails and their
    attachments from Gmail.
2.  **Loop Over Items** --- Iterates through retrieved items so each
    item can be processed.
3.  **PDF data extraction** --- Extracts text and tabular customer
    information from the PDF attachment.
4.  **Data pre-processing** --- Prepares the extracted content for AI
    processing.
5.  **LLM processing with OpenRouter** --- A Basic LLM Chain uses an
    OpenRouter model to identify customer fields and produce structured
    JSON.
6.  **Output parsing and fixing** --- An Output Parser and Auto-Fixing
    Output Parser help format the model response into the expected JSON
    structure.
7.  **Split customer records** --- Splits parsed customer data into
    individual records for downstream processing.
8.  **Airtable integration** --- The Airtable Create Record step is
    configured to receive individual customer records. Verify a
    successful test insertion before describing the workflow as fully
    completed end to end.

## Example JSON Structure

This illustrates the expected field names and data types. Values are
examples, not real customer information.

``` json
{
  "customer_id": "string",
  "company_name": "string",
  "contact_name": "string",
  "contact_title": "string",
  "address": ["string", "null"],
  "city": ["string", "null"],
  "region": ["string", "null"],
  "postal_code": ["string", "null"],
  "country": ["string", "null"],
  "phone": ["string", "null"]
}
```

## Technologies and Concepts

-   Gmail integration
-   Workflow automation
-   PDF text extraction
-   Large Language Models (LLMs)
-   OpenRouter
-   Structured JSON output
-   Output parsing
-   Airtable integration

## Project Learning Outcomes

-   Connecting an email source to an automation workflow
-   Extracting information from PDF documents
-   Using an LLM to transform extracted text into structured JSON
-   Handling nullable fields and structured data
-   Splitting multiple records for individual processing
-   Connecting workflow automation to a database-style service

## Suggested Repository Contents

-   `README.md` --- project documentation
-   `workflow.json` --- exported workflow definition, after removing
    credentials and secrets
-   `workflow.png` --- workflow screenshot
-   `sample_input.pdf` --- sanitized sample PDF, if redistribution is
    permitted
-   `sample_output.json` --- sanitized example output

## Security and Privacy

Before publishing this project:

-   Remove API keys, access tokens, passwords, and credential data from
    workflow exports.
-   Do not publish private Gmail messages or email addresses.
-   Use synthetic or anonymized customer data in screenshots and sample
    files.
-   Check that any sample PDF can legally be shared.

## Current Status

Personal learning project / proof of concept. Confirm successful
Airtable record creation with a test run before claiming that end-to-end
database insertion is complete.

## Future Improvements

-   Add validation for required customer fields and data types.
-   Detect and handle duplicate customer records.
-   Add retry and error-handling paths.
-   Add execution logging and failure notifications.
-   Extend processing to other document formats.

## Author

**Sourav Bhowmick**

*Learning by building practical AI and workflow automation projects.*

# 📚 Books Web Scraping Automation Using n8n

## Project Overview

An automated web scraping workflow built using n8n to extract book information, clean and transform data, and export structured results to an Excel file.

## Features

- Automated web scraping
- Multi-page pagination
- Extraction of up to 1,000 books
- Missing data handling
- Data cleaning and transformation
- Excel file generation
- Webhook integration

## Extracted Data

- Book Title
- Price
- Rating
- Availability
- Book URL

## Technologies Used

- n8n
- HTTP Requests
- HTML Extraction
- CSS Selectors
- JavaScript Expressions
- REST Webhooks
- Microsoft Excel

## Workflow Architecture

Webhook → HTTP Request → HTML Extraction → Split Out → HTML Extraction → Edit Fields → Convert to Excel → Respond to Webhook
![Workflow Diagram](books_workflow.png)

## How to Use

1. Download the workflow JSON file.
2. Import it into your n8n instance.
3. Configure webhook authentication.
4. Execute the workflow.
5. Retrieve the generated Excel file.

## Data Source

https://books.toscrape.com/

## Project Purpose

Demonstrating practical skills in web scraping, workflow automation, data extraction, and data transformation using n8n.

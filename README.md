# Coffee Shop Manager Agent

An AI-powered coffee shop management assistant that uses business data from a Google Spreadsheet to provide data-driven insights, analysis, and recommendations through a conversational web application.

## Live Application

**App:**
https://coffee-mgr-agent-116487421529.us-east1.run.app/

## Data Source

The agent uses a Google Spreadsheet as its primary data source. The spreadsheet contains structured coffee shop business data that the agent retrieves and analyzes when responding to user queries.

**Spreadsheet:**
https://docs.google.com/spreadsheets/d/174HsMUmKIISHUWXa87aagakaTciZq_f2zAtrMabN_ZY/edit?gid=0#gid=0

## Overview

The Coffee Shop Manager Agent demonstrates how Generative AI can be connected to structured business data to assist with coffee shop management and decision-making.

Users can interact with the agent through a web-based interface and ask questions related to the available coffee shop data. The agent retrieves relevant information from the connected spreadsheet, analyzes the data, and generates a natural-language response.

### Workflow

```text
Google Spreadsheet
        ↓
Coffee Shop Business Data
        ↓
Data Retrieval
        ↓
AI Agent
        ↓
Analysis & Reasoning
        ↓
Insights / Recommendations
        ↓
Web Application
```

## Key Features

* Conversational AI interface
* Integration with Google Spreadsheet data
* Retrieval of relevant business information
* Analysis of coffee shop operational data
* Data-driven insights
* Operational recommendations
* Natural-language responses
* Cloud-hosted web application
* Containerized application deployment

## Example Use Cases

The agent can assist with questions such as:

* What are the current coffee shop sales trends?
* Which products are performing well?
* What operational issues can be identified from the available data?
* Which areas of the business may require attention?
* What recommendations can be made based on the available data?
* How can the coffee shop improve its operations based on the data?

The responses depend on the information available in the connected Google Spreadsheet.

## Technology Stack

* **Python** — Application and agent logic
* **Generative AI** — Natural-language understanding and response generation
* **Google Spreadsheet** — Structured business data source
* **Docker** — Application containerization
* **Google Cloud Run** — Application deployment and hosting
* **Web Application** — User interface for interacting with the agent

## Screenshots

### Application Interface

![Coffee Shop Manager Agent](screenshots/ss1.png)

### Data Analysis

![Data Analysis](screenshots/ss2.png)

### Agent Recommendation

![Agent Recommendation](screenshots/ss3.png)

## How It Works

### 1. Business Data

Coffee shop information is maintained in a Google Spreadsheet.

The spreadsheet acts as the structured data source for the AI agent.

### 2. Data Retrieval

When a user submits a query, the application identifies and retrieves the relevant information from the available business data.

### 3. AI Processing

The AI agent interprets the user's request and analyzes the retrieved information to determine the appropriate response.

### 4. Response Generation

The agent generates a natural-language response based on the available data and presents the result through the web application.

### 5. Decision Support

The generated insights and recommendations can help users understand coffee shop performance and identify potential operational improvements.

## Data Source

The project uses the following Google Spreadsheet:

**Google Spreadsheet:**
https://docs.google.com/spreadsheets/d/174HsMUmKIISHUWXa87aagakaTciZq_f2zAtrMabN_ZY/edit?gid=0#gid=0

The spreadsheet provides the structured business information used by the agent during data retrieval and analysis.

## Deployment

The application is containerized using Docker and deployed on Google Cloud Run.

### Live Application

https://coffee-mgr-agent-116487421529.us-east1.run.app/

The deployed application provides a browser-based interface for interacting with the Coffee Shop Manager Agent.

## Project Objectives

The project aims to demonstrate:

* Integration of Generative AI with structured business data
* Development of an AI-powered management assistant
* Natural-language interaction with business information
* Data retrieval and analysis using an AI agent
* Generation of data-driven recommendations
* Containerization of an AI application using Docker
* Deployment of an AI application using Google Cloud Run

## Acknowledgement

This project was developed based on the Google Cloud Codelabs Coffee Shop Manager Agent tutorial and implemented as an AI-powered coffee shop management application.


### Live Application

https://coffee-mgr-agent-116487421529.us-east1.run.app/

### Google Spreadsheet

https://docs.google.com/spreadsheets/d/174HsMUmKIISHUWXa87aagakaTciZq_f2zAtrMabN_ZY/edit?gid=0#gid=0

### Google Cloud Codelab

https://codelabs.developers.google.com/codelabs/cloud-run/cloud-run-personal-agent-coffee-shop

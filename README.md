# Part 4 – AI Solution Design for a Business Problem

This folder contains the deliverables for Part 4 of the assignment: an AI solution design using neural networks and NLP.

## Business Domain and Use Case

- **Domain:** Telecom – Customer Support and Service Operations  
- **Use case:** Automatically triage and prioritize customer support tickets based on the text of the customer’s message, predicting sentiment, issue category, and urgency to route tickets to the right teams.

## Dataset

The design is based on historical customer support ticket data similar to the dataset used in Part 3.

> **Dataset link (Part 3 support tickets):**  
> https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing

## Contents

- `solution_report.md` – full write-up covering Tasks 1–8:
  - Business problem and stakeholders  
  - AI task type and data requirements  
  - Model recommendation and architecture  
  - Evaluation plan, business KPIs, and responsible AI considerations  
  - Final one-page solution summary
- `diagrams/solution_architecture.png` – high-level architecture diagram showing data flow from support channels through preprocessing and NLP models into routing and the agent UI.

## Reference Data

The following reference files from the assignment support the design:

- `ai_usecase_reference_catalog.csv` – confirms that “Customer Support: Ticket sentiment routing” is a valid AI use case using text classification models (LSTM or Transformer).  
- `business_kpi_sample.csv` – provides example KPIs such as manual processing hours, average resolution time, error rate, and customer satisfaction, which are used in the evaluation and impact sections of the report.
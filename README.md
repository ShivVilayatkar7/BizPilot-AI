# BizPilot AI
### Intelligent Small Business Operations and Customer Support Agent

BizPilot AI is an AI-powered business assistant designed to simplify everyday operations for small businesses. It helps customers get product information, assists with order-related enquiries, monitors inventory information, and provides business insights through an intelligent conversational interface.

The project uses IBM watsonx Orchestrate to build and manage the AI agent, with Claude Sonnet as the currently configured language model and IBM Cloud as the cloud platform.

---

## Project Overview

Small businesses often handle customer enquiries, product information, order tracking, inventory management and business reporting manually. These activities can consume time, increase operational complexity and affect customer satisfaction.

BizPilot AI aims to address these challenges by providing a centralized intelligent assistant that supports customers and helps business owners manage their daily activities more efficiently.

The initial implementation uses SmartMart, a fictional retail business, as its demonstration business.

---

## Key Features

### 1. Intelligent Customer Support
- Answers customer questions about products and services.
- Provides product prices and availability information.
- Explains delivery, payment, return and refund policies.
- Provides responses using business knowledge stored in the RAG knowledge base.

### 2. Order Management
- Assists customers with the ordering process.
- Helps calculate order totals.
- Explains different order statuses.
- Provides order-related guidance.

### 3. Inventory Monitoring
- Provides product stock information from the available business knowledge.
- Identifies low-stock products.
- Highlights products that require restocking.
- Helps business owners understand inventory requirements.

### 4. Business Analytics
- Helps analyse business performance.
- Provides business insights and recommendations.
- Supports questions related to sales and product demand.
- Helps business owners understand important business metrics when relevant data is available.

### 5. Business Management Dashboard
- Provides business overview summaries.
- Highlights inventory concerns.
- Summarises operational activities.
- Helps identify pending business tasks and priorities.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| IBM watsonx Orchestrate | AI agent development and orchestration |
| Claude Sonnet | Configured AI language model |
| IBM Cloud | Cloud platform |
| MySQL | Business database connection |
| RAG (Retrieval-Augmented Generation) | Business knowledge retrieval |

**Note:** IBM Granite is part of the original mandatory project specification but is not currently configured because it is unavailable in the present Orchestrate environment. Claude Sonnet is being used for the current implementation.

---

## System Architecture

```text
              Customers
                  |
                  |
           Business Owner
                  |
                  v
          +---------------+
          |   BizPilot AI |
          |  AI Assistant |
          +---------------+
                  |
                  v
       +----------------------+
       | IBM watsonx          |
       | Orchestrate          |
       +----------------------+
                  |
                  v
       +----------------------+
       | Claude Sonnet        |
       | Language Model       |
       +----------------------+
                  |
                  v
       +----------------------+
       | RAG Knowledge Base   |
       | SmartMart Information|
       +----------------------+
                  |
                  v
       +----------------------+
       | Connected MySQL      |
       | Database             |
       +----------------------+
```

*The diagram represents the planned integration architecture. Not all database operations or live data workflows are currently implemented.*

---

## Demonstration Business: SmartMart

SmartMart is a fictional retail store used to demonstrate BizPilot AI.

It offers electronics and computer accessories.

### Sample Product Catalogue

| Product | Price | Stock |
|---|---:|---:|
| Wireless Mouse | ₹499 | 25 |
| Mechanical Keyboard | ₹1,499 | 8 |
| USB-C Cable | ₹199 | 40 |
| Bluetooth Headphones | ₹1,299 | 4 |
| Laptop Stand | ₹799 | 12 |
| Power Bank | ₹999 | 3 |

The product catalogue and business policies are maintained as demonstration knowledge for the AI assistant.

---

## Example Questions

Customers can ask:

- What products are available at SmartMart?
- What is the price of a wireless mouse?
- Do you have Bluetooth headphones in stock?
- What are your delivery charges?
- Can I return a purchased product?
- How long does a refund take?

Business owners can ask:

- Which products have low stock?
- Which products should I restock?
- Give me a business overview.
- What are the important pending activities?
- Suggest ways to improve business operations.
- Analyse available sales information.

---

## Getting Started

### Prerequisites

- IBM Cloud account.
- Access to IBM watsonx Orchestrate.
- Configured AI model access.
- Connected MySQL database service.
- Access to the agent builder.

### Initial Setup

1. Open IBM watsonx Orchestrate.
2. Create a new AI agent named `BizPilot_AI`.
3. Configure the agent instructions and behaviour.
4. Select the available AI language model.
5. Connect the required business data source.
6. Configure the SmartMart knowledge base using RAG.
7. Test the agent using customer and business-owner queries.

---

## Project Objectives

- Reduce manual business operations.
- Improve customer support efficiency.
- Provide centralized access to business information.
- Assist with inventory monitoring.
- Support business decision-making through AI-powered insights.
- Explore agentic AI capabilities using IBM watsonx Orchestrate.

---

## Future Enhancements

- Live product and inventory synchronization.
- Automated order creation and tracking.
- Low-stock notifications.
- Real-time sales analytics.
- Interactive web-based business dashboard.
- Customer enquiry management.
- Automated customer follow-ups.
- Role-based access for customers and business owners.
- Integration of IBM Granite when available in the supported environment.

---

## Current Project Status

| Component | Status |
|---|---|
| watsonx Orchestrate setup | Completed |
| AI agent creation | Completed |
| Language model configuration | Completed |
| MySQL connection | Connected |
| Agent instructions | Configured |
| SmartMart RAG knowledge | Prepared |
| Customer support testing | Initial testing |
| Operational tool integration | Pending |
| Automated order management | Pending |
| Live inventory monitoring | Pending |
| Business analytics integration | Pending |
| Web dashboard | Planned |

---

## Project Domain

**Business & Entrepreneurship**

## Project Name

**Intelligent Small Business Operations and Customer Support Agent**

## Developed Using

IBM watsonx Orchestrate, IBM Cloud and AI-powered business automation.

---

*BizPilot AI — Making small business operations smarter, simpler and more efficient.*
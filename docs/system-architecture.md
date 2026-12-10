# System Architecture

## Overview

ChopNest is an AI-powered WhatsApp food ordering system built with n8n. It connects WhatsApp, an AI agent, Google Sheets, and Flutterwave to automate the customer ordering and payment process.

## Architecture Diagram

```mermaid
flowchart TD
    A[Customer] --> B[WhatsApp Business Cloud API]
    B --> C[n8n Workflow]
    C --> D[AI Agent - OpenAI]
    D --> E[Menu Retrieval]
    D --> F[Delivery Fee Calculation]
    D --> G[Order Creation]
    G --> H[Google Sheets]
    G --> I[Flutterwave Payment]
    I --> J[Payment Webhook]
    J --> H
    J --> K[WhatsApp Notification]
    D --> B
```

## Main Components

### 1. WhatsApp Business Cloud API
Receives customer messages and delivers automated responses throughout the ordering process.

### 2. n8n Automation
Coordinates the different services and manages the workflow logic, including customer interactions, order processing, and payment updates.

### 3. AI Agent
Powered by OpenAI, the agent handles customer conversations, understands ordering requests, retrieves menu information, and guides customers through the ordering process.

### 4. Menu and Delivery Tools
The workflow uses dedicated tools to retrieve menu information and calculate delivery fees based on the delivery distance.

### 5. Order Management
An order reference is generated, and order information is recorded in Google Sheets for tracking and retrieval.

### 6. Flutterwave Integration
Flutterwave handles payment initiation. A webhook receives payment events and triggers the relevant workflow actions.

### 7. Customer Notifications
WhatsApp messages provide customers with relevant order and payment updates.

## Workflow Sequence

1. Customer sends a WhatsApp message.
2. The AI agent processes the request.
3. Menu information and delivery fees are retrieved when needed.
4. Customer provides the required order details.
5. Customer reviews and confirms the order.
6. The system generates an order reference and records the order.
7. A payment is initiated through Flutterwave.
8. Payment events are received through a webhook.
9. The workflow updates the order record and sends the appropriate notification.

## Data Flow

Google Sheets serves as the order data store. It supports order recording, updates, and retrieval using order references.

## Integrations

- WhatsApp Business Cloud API
- OpenAI
- n8n
- Google Sheets
- Flutterwave

## Security Considerations

Credentials and API keys should be configured through secure n8n credentials. Sensitive customer information and private integration identifiers should not be exposed in the public repository.

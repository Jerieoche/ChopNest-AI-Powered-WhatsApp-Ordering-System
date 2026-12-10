# ChopNest – AI-Powered WhatsApp Ordering System

An AI-powered WhatsApp ordering system that helps customers browse a food menu, place orders, calculate delivery fees, and initiate payments directly through WhatsApp.

## Overview

ChopNest uses an AI agent connected to WhatsApp and n8n to automate the food ordering process. Customers can interact with the system conversationally instead of manually contacting an attendant to place an order.

## Key Features

- **AI-powered ordering:** Customers can interact with an AI agent to place food orders.
- **Menu retrieval:** Retrieves available food items and their prices.
- **Delivery fee calculation:** Calculates delivery charges based on delivery distance.
- **Order creation:** Generates an order reference and records order information.
- **Payment initiation:** Integrates with Flutterwave to initiate payments.
- **Payment updates:** Processes payment webhook events and updates order records.
- **Order enquiries:** Supports customers checking existing order information.
- **WhatsApp notifications:** Sends order and payment updates to customers.

## Technology Stack

- n8n – Workflow automation
- WhatsApp Business Cloud API – Customer communication
- OpenAI – AI-powered conversation
- Google Sheets – Order data storage
- Flutterwave – Payment processing

## How It Works

1. A customer sends a message to the ChopNest WhatsApp number.
2. The AI agent receives the message and guides the customer through the ordering process.
3. The system retrieves menu items and calculates delivery fees.
4. The customer reviews and confirms the order.
5. The workflow creates an order reference and records the order.
6. Flutterwave is used to initiate payment.
7. Payment webhook events update the order record and trigger relevant notifications.

## Screenshots

### n8n Workflow Overview
![ChopNest Workflow](screenshots/chopnest-workflow-overview.png)

### WhatsApp Ordering Conversation
![WhatsApp Conversation](screenshots/chopnest-whatsapp-conversation.png)

### Order Confirmation
![Order Confirmation](screenshots/chopnest-order-confirmation.png)

## Project Structure

```text
chopnest-whatsapp-ordering-system/
├── README.md
├── workflows/
│   └── chopnest-ordering-workflow.json
├── docs/
│   ├── system-architecture.md
│   └── workflow-explanation.md
├── screenshots/
│   ├── chopnest-workflow-overview.png
│   ├── chopnest-whatsapp-conversation.png
│   └── chopnest-order-confirmation.png
└── .gitignore
```

## Purpose

This project demonstrates how AI agents and workflow automation can be combined to build practical business systems that reduce manual work and improve customer interactions.

## Security Note

API keys, access tokens, phone numbers, webhook secrets, and private business data should never be committed to this repository. Configure credentials securely in n8n before running the workflow.

## Disclaimer

This repository is intended for demonstration and educational purposes. Additional configuration and testing may be required before production use.

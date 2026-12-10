# Workflow Explanation

## Overview

The ChopNest workflow is built in n8n. It connects WhatsApp messaging to an AI agent that manages customer conversations and coordinates menu retrieval, delivery fee information, order creation, payment initiation, and order record updates.

## 1. WhatsApp Trigger

The workflow starts when a customer sends a message through WhatsApp.

The WhatsApp Trigger node receives incoming messages and passes the data into the workflow.

## 2. Edit Fields

This node extracts and organizes the customer's information into fields used by the AI Agent:

- Customer phone number
- Session ID
- Message content
- Customer name

The session ID is based on the customer's WhatsApp number.

## 3. AI Agent

The AI Agent is the main conversational component of the system.

It uses OpenAI's GPT-4.1 model and a memory node configured with a context window of 10 messages.

Its responsibilities include:

- Greeting customers.
- Answering questions about the business.
- Retrieving menu information.
- Collecting order details.
- Calculating order totals.
- Requesting explicit order confirmation.
- Handling existing order enquiries and complaints.

The agent follows a set of business instructions to guide customer interactions and control when its connected tools should be used.

## 4. Connected AI Tools

The AI Agent has access to dedicated tools for specific tasks.

### get_menu

Returns the configured food and drink menu with prices.

### calculate_delivery_fee

Provides the configured delivery fee bands:

- 0–3 km: ₦500
- 3–7 km: ₦800
- Above 7 km: ₦1,200
- Unknown distance: ₦700

### create_order

Generates a unique order reference and returns the order information.

The tool is intended to be called only after the customer has reviewed and explicitly confirmed the complete order summary.

### Order Lookup

A Google Sheets lookup tool retrieves existing order records using the order reference.

## 5. Order Processing

After the AI Agent completes the customer interaction, the workflow processes the order information.

The payment preparation stage builds the data required for payment initiation, including the order reference, customer details, and order amount.

The order is then recorded in Google Sheets with details such as:

- Order reference
- Customer name and phone number
- Items and quantities
- Fulfilment method
- Delivery address
- Delivery fee
- Total amount
- Payment status

New orders are initially recorded with a pending payment status.

## 6. Flutterwave Payment Integration

The workflow sends a payment request to Flutterwave through its payment API.

The payment request includes the transaction reference, amount, currency, customer details, and redirect URL.

Flutterwave returns a payment response containing the payment information and link used to complete the transaction.

## 7. Payment Webhook

A separate webhook receives payment events from Flutterwave.

The workflow checks the payment status returned in the event.

When the status is successful, the workflow updates the corresponding Google Sheets order record with the payment status and Flutterwave reference.

When the payment is unsuccessful, a separate WhatsApp notification is sent.

## 8. WhatsApp Notifications

The workflow uses WhatsApp to communicate relevant updates to customers.

These include payment confirmation and unsuccessful payment notifications.

## 9. Data Storage

Google Sheets acts as the order record store. It supports order creation, payment updates, and retrieval of existing orders.

## Workflow Summary

The overall process follows this sequence:

1. Customer sends a WhatsApp message.
2. WhatsApp Trigger receives the message.
3. Customer information is extracted.
4. AI Agent processes the request.
5. Connected tools retrieve menu and delivery information.
6. Customer confirms the order.
7. Order reference is generated.
8. Payment is initiated through Flutterwave.
9. Order information is stored in Google Sheets.
10. Payment events trigger the relevant update and notification.

## Important Notes

- The workflow requires separate configuration of WhatsApp, OpenAI, Google Sheets, and Flutterwave credentials.
- The delivery fee tool returns configured fee bands rather than independently calculating geographical distance.
- The payment webhook branch checks the returned payment status. Additional production security checks, including webhook signature validation and transaction verification, should be implemented before relying on it for live payments.

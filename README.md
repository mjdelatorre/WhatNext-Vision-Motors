# WhatsNext Vision Motors
Shaping the Future of Mobility with Innovation and Excellence

WhatsNext Vision Motors, a pioneering force in the automotive industry, is dedicated to transforming the mobility sector through innovative technology and customer-focused solutions. This Salesforce project aims to enhance customer experience, streamline the ordering process, and strengthen operational efficiency across the organization.

## Project Overview

This Salesforce solution enhances the customer ordering workflow by automatically recommending the nearest dealer based on a customer’s address. This functionality streamlines the ordering experience, making it faster and more convenient for customers to place vehicle orders.

The system also restricts customers from ordering vehicles that are currently out of stock. By ensuring that only available units can be ordered, the process becomes clearer and more reliable.

Additionally, a scheduled automation updates multiple order records at once. When a vehicle is unavailable, the order is marked as **Pending**, and when stock is available, it is marked as **Confirmed**. This ensures consistent communication and accurate status tracking.

Overall, the project improves operational efficiency, reduces manual tasks, minimizes errors, and delivers a better experience for customers.

---

## Requirements

### 1. Salesforce CRM Implementation
- Store and manage vehicle details, stock availability, and dealer information.
- Track customer orders, test drives, and service requests.
- Automatically assign orders to the nearest dealer based on customer location.

### 2. Process Automation
- Prevent order placement for out-of-stock vehicles.
- Auto-assign orders to the nearest dealer.
- Send automated email reminders for scheduled test drives.

### 3. Apex and Triggers
- Implement Apex triggers for stock validation and dealer assignment.
- Use a trigger handler framework for modular and maintainable code.

### 4. Batch Jobs
- Create a Batch Apex job to periodically check and update stock availability.
- Send scheduled email notifications for stock replenishment and order processing.

---

## What You'll Learn
- Data Modelling
- Fields and Relationships
- Lightning App Builder
- Record-Triggered Flows
- Apex and Apex Triggers
- Batch Apex
- Scheduled Apex

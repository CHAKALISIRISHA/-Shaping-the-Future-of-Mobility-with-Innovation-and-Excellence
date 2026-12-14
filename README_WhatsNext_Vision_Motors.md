# WhatsNext Vision Motors — Salesforce CRM Project

> **Project type:** Individual Salesforce CRM project  
> **Industry:** Automotive  
> **Platform:** Salesforce Lightning / Salesforce CRM

## 1. Project Overview

WhatsNext Vision Motors is a Salesforce CRM solution designed to improve the vehicle ordering experience and streamline dealership operations. The application manages vehicle information, stock availability, dealer details, customer orders, test drives, and service requests.

The solution helps customers get directed to a nearby dealer, prevents orders for vehicles that are unavailable, and keeps order statuses aligned with stock availability.

## 2. Problem Statement

Automotive businesses need an efficient way to manage vehicle inventory, customer orders, and dealership assignments. Manual processes can lead to orders being placed for unavailable vehicles, delays in assigning orders to dealers, and unclear order statuses.

This project uses Salesforce CRM and automation to centralize vehicle and dealer information, validate stock before order creation, assign orders to the nearest dealer based on customer location, and update order statuses according to stock availability.

## 3. Project Objectives

- Maintain vehicle, dealer, customer, and inventory information in Salesforce.
- Track customer orders, test drives, and service requests.
- Assign orders to the nearest suitable dealer using customer location.
- Prevent order placement when the selected vehicle is out of stock.
- Automatically maintain order status based on stock availability.
- Reduce manual work and improve order-processing accuracy.

## 4. Key Features

### Vehicle and Inventory Management
- Store vehicle details and stock information.
- Track whether a vehicle is available.
- Keep inventory information accessible to the relevant users.

### Nearest Dealer Assignment
- Use the customer's address/location to identify a nearby dealer.
- Automatically associate the order with the selected dealer.

### Stock Validation
- Validate vehicle stock during order processing.
- Prevent an order from proceeding when the vehicle is out of stock.

### Order Status Automation
- Set an order to **Pending** when the vehicle is unavailable.
- Set an order to **Confirmed** when the vehicle is in stock.
- Use scheduled automation to review bulk order records and update statuses.

### Customer Activity Management
- Track test-drive appointments.
- Manage service requests.
- Support automated reminders for scheduled test drives.

## 5. Salesforce Concepts and Technologies

The project uses Salesforce development and administration concepts such as:

- Salesforce CRM and Lightning Experience
- Custom objects, fields, and relationships
- Data modelling
- Lightning App Builder
- Record-Triggered Flows
- Apex and Apex Triggers
- Trigger-handler pattern
- Batch Apex
- Scheduled Apex
- Email notifications and process automation

> Update this list if any item was planned but not implemented in your final org.

## 6. High-Level Process

1. Create or maintain vehicle, dealer, and customer records.
2. A customer order is submitted for a selected vehicle.
3. Salesforce checks the vehicle's stock availability.
4. If stock is unavailable, the order is prevented from proceeding or marked **Pending**, according to the configured process.
5. If stock is available, the order is processed and marked **Confirmed**.
6. Salesforce identifies and assigns the nearest dealer using the customer's location.
7. Scheduled processing reviews bulk orders and refreshes statuses based on stock availability.
8. Test-drive reminders and other configured email notifications are sent automatically.

## 7. Main Salesforce Components

| Area | Purpose |
|---|---|
| Custom objects and fields | Store vehicle, dealer, customer, order, test-drive, and service data |
| Relationships | Connect related CRM records |
| Lightning App Builder | Provide the application interface |
| Record-Triggered Flow | Automate actions when records are created or updated |
| Apex Trigger | Enforce stock validation and dealer-assignment rules |
| Trigger Handler | Keep trigger logic modular and maintainable |
| Batch Apex | Process multiple order or inventory records |
| Scheduled Apex | Run periodic processing |
| Email Alerts / Apex email | Notify users or customers about configured events |

## 8. Setup and Usage

This project is intended to run in a Salesforce Developer Edition or another Salesforce org with the required permissions.

1. Sign in to the Salesforce org.
2. Open the WhatsNext Vision Motors Lightning application.
3. Create or review dealer and vehicle records.
4. Enter the available stock information for each vehicle.
5. Create or review customer records.
6. Create a test order and verify the stock-validation behaviour.
7. Verify that the nearest dealer is assigned according to the configured location logic.
8. Review the order status and confirm that scheduled processing works as expected.
9. Test the configured test-drive reminders and service-request process.

**Deployment note:** Add your actual metadata files, Apex classes, triggers, flows, and any required configuration to this repository before using it as a deployment source. The exact deployment steps depend on how your Salesforce project was exported.

## 9. Testing Checklist

- [ ] Vehicle and dealer records can be created and viewed.
- [ ] Customer orders can be created when stock is available.
- [ ] Out-of-stock vehicles are handled according to the stock-validation rule.
- [ ] Orders are associated with the nearest dealer according to the configured logic.
- [ ] In-stock orders receive the expected status.
- [ ] Out-of-stock orders receive the expected status.
- [ ] Bulk processing updates the relevant order records.
- [ ] Test-drive reminder notifications work.
- [ ] Service requests can be tracked.

## 10. Project Links

- **Demo video:** `ADD_YOUR_DEMO_VIDEO_LINK_HERE`
- **Salesforce project / workspace:** `ADD_LINK_IF_AVAILABLE`

## 11. Repository Contents

Add your actual Salesforce source files to the repository. A typical Salesforce DX project may use a structure like:

```text
WhatsNext-Vision-Motors/
├── README.md
├── force-app/
│   └── main/
│       └── default/
│           ├── applications/
│           ├── classes/
│           ├── objects/
│           ├── triggers/
│           └── flows/
└── sfdx-project.json
```

Only include folders and files that exist in your exported project. Do not upload passwords, access tokens, session IDs, private customer data, or other credentials.

## 12. Expected Benefits

- A more organized vehicle and dealer information system.
- Fewer invalid orders caused by unavailable stock.
- Faster and more consistent dealer assignment.
- Clearer order-status tracking.
- Reduced repetitive administrative work.
- Better visibility into customer orders, test drives, and service requests.

## 13. Author

**Project:** WhatsNext Vision Motors — Salesforce CRM Implementation  
**Project type:** Individual  
**Author:** Add your name here  
**Year:** Add your project year here

# Industrial Inventory & Production Management

Intelligent production scheduling based on customer orders, built on ServiceNow by **Team Bugslayers** (GITAM University, Bengaluru) for the LTM HackNow hackathon (ServiceNow University HackNow India, 2026). The team placed in the **Top 50**.

**[Watch the demo video (about 10 minutes)](https://drive.google.com/file/d/1nVqTQ6u_Zce-52pLRryB1TQyn3Tv0nhR/view)**

## Problem

Manufacturers often plan production in disconnected tools, so planners cannot easily tell whether a customer order can be delivered on time given stock, machines and capacity.

## What the demo shows

- **Customer portal:** catalogue, orders, delivery-feasibility check and feedback surveys
- **Operations dashboard:** customer orders, production and machines, shift planning
- **Inventory and sourcing:** stock and safety buffers, procurement, suppliers, shortage alerts
- **Planning:** demand forecasting and a digital-twin view with what-if simulation
- **Mobile view:** production progress, inventory and traceability

The data shown in the demo is sample data.

| | |
|---|---|
| ![Customer portal](screenshots/customer-portal.jpg) | ![Delivery feasibility](screenshots/delivery-feasibility.jpg) |
| ![Operations dashboard](screenshots/operations-dashboard.jpg) | ![Production](screenshots/production.jpg) |
| ![Demand forecasting](screenshots/demand-forecasting.jpg) | ![Digital twin](screenshots/digital-twin.jpg) |

## Team

| Member | Role |
|---|---|
| Penumaru Rohith Kumar Reddy | Team Lead and Solution Architect |
| **Palukuri Revanth Naidu** | **ServiceNow Application and Data Developer** (application development, tables, data modelling, data management) |
| Singamsetty Akash | AI, Scheduling and Digital Twin |
| Kudumula Purna Sai | Workflow and Execution |
| Sirigireddy Siva Reddy | UX, Analytics and QA |

## Repository contents

- `servicenow/`: update set export (17 September 2026) of the inventory part of the scoped application: tables, a business rule and Flow Designer flows. It is not the complete platform shown in the demo.
- `docs/`: the idea submission (the plan at proposal stage, including projected benefits that were not measured) and the future-enhancements slide.
- `screenshots/`: frames from the demo video.

To load the update set: in a ServiceNow instance, open **Retrieved Update Sets**, choose **Import Update Set from XML**, then preview and commit it.

## Future enhancements (not built yet)

1. Real-time digital twin
2. IoT-based monitoring and alerts
3. AI chatbot for production updates

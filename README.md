# Smart Waste Monitoring System – Web Application

<p align="center">
  <strong>A Digital Platform for Household Management and Municipal Waste Collection Monitoring</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=flat&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Vite-Build_Tool-646CFF?style=flat&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=flat&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-API-000000?style=flat&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=flat&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Deployment-Vercel-000000?style=flat&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Backend_Hosting-Render-46E3B7?style=flat&logo=render&logoColor=black" />
</p>

---

## 1. Project Overview

The **Smart Waste Monitoring System Web Application** is a centralized digital platform developed to improve household waste collection management and monitoring.

The application provides two dedicated interfaces: an **Admin Portal** for managing household information and monitoring overall activities, and a **Municipal Officer Portal** for handling field-level household identification and waste collection records.

Built using React.js, Node.js, Express.js, and MongoDB, the platform provides an organized approach to household registration, ward-wise monitoring, QR-based identification, digital collection records, and reward and penalty management.

## 2. Project Objectives

- Digitize household waste collection records.
- Simplify household registration and information management.
- Provide ward-wise household monitoring.
- Enable QR-based household identification.
- Maintain daily waste collection records.
- Automate reward and penalty point calculations.
- Provide access to household collection history.
- Improve transparency and organization in municipal waste management.

## 3. Application Modules

### 3.1 Admin Portal

The Admin Portal provides centralized management of household information and monitoring of waste collection activities.

**Dashboard**
- Displays household statistics and collection information.
- Provides ward-wise monitoring.
- Presents an overview of household and collection activities.
- Displays waste collection analytics.

**Household Management**
- Register new households.
- View and update household details.
- Delete household records.
- Search households using household information.
- Filter households by ward.
- Manage household QR codes.
- View household reward and penalty points.

**Ward Monitoring**
- Organize households according to their assigned wards.
- Filter household information by ward.
- Monitor household records through a centralized interface.

### 3.2 Municipal Officer Portal

The Municipal Officer Portal is designed to support daily household waste collection operations.

**Officer Dashboard**
- Displays collection-related statistics.
- Provides an overview of collection activities.
- Supports access to operational information.

**Household Identification**
- Search households using household IDs.
- Filter household records by ward.
- Scan household QR codes to identify registered households.

**Waste Collection Management**
- Record household waste collection activities.
- Select the appropriate collection status.
- Add collection remarks.
- Associate collection records with household IDs and dates.
- View previously recorded collection activities.

**Collection History**
- Retrieve household-specific collection records.
- Review previous collection statuses.
- Track reward and penalty point records.

## 4. Waste Collection and Point Management

The application maintains six collection statuses to record household waste collection activities.

| Collection Status | Reward Points | Penalty Points |
|---|---:|---:|
| Properly Segregated | +5 | 0 |
| Mixed Waste | 0 | +2 |
| Wet Waste Only | +2 | 0 |
| Dry Waste Only | +2 | 0 |
| House Locked | 0 | 0 |
| No Waste Given | 0 | 0 |

**Point Calculation Logic**

- Properly Segregated: 5 reward points.
- Mixed Waste: 2 penalty points.
- Wet Waste Only: 2 reward points.
- Dry Waste Only: 2 reward points.
- House Locked: No points awarded or deducted.
- No Waste Given: No points awarded or deducted.

The backend calculates the applicable points when a collection record is submitted and updates the corresponding household's point totals.

**Data Validation**
- Collection records are associated with registered household IDs.
- Duplicate collection entries for the same household and collection date are prevented.
- Collection history is maintained for individual households.

## 5. Application Screenshots

The following section documents the main interfaces of the application.

### Admin Portal

**Admin Dashboard**

![Admin Dashboard](screenshots/admin-dashboard.png)

**Household Management**

![Household Management](screenshots/household-management.png)

**Household QR Code**

![Household QR Code](screenshots/household-qr.png)

### Municipal Officer Portal

**Officer Dashboard**

![Officer Dashboard](screenshots/officer-dashboard.png)

**Household Management**

![Officer Household Management](screenshots/officer-households.png)

**Waste Collection Management**

![Waste Collection Management](screenshots/waste-collection.png)

**QR Code Scanner**

![QR Code Scanner](screenshots/qr-scanner.png)

*Replace the image paths with screenshots captured from the actual application. Store the images in the repository's `screenshots` directory.*

## 6. Technology Stack

| Component | Technology |
|---|---|
| Frontend Framework | React.js |
| Build Tool | Vite |
| Programming Language | JavaScript |
| UI Styling | Tailwind CSS |
| Icons | Lucide React |
| Client-side Routing | React Router |
| HTTP Requests | Axios |
| QR Code Generation | react-qr-code |
| QR Code Scanning | @yudiel/react-qr-scanner |
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| API Architecture | REST API |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## 7. System Architecture

The application follows a client-server architecture in which both portals communicate with the backend through REST APIs.

```text
                  SWMS WEB APPLICATION
                           |
              +------------+------------+
              |                         |
         ADMIN PORTAL             OFFICER PORTAL
              |                         |
       Admin Dashboard           Officer Dashboard
       Household Management      Household Search
       Ward Monitoring            QR Code Scanning
       QR Management              Collection Recording
              |                         |
              +------------+------------+
                           |
                    REACT FRONTEND
                           |
                      AXIOS / HTTP
                           |
                     REST API LAYER
                           |
                  NODE.JS + EXPRESS.JS
                           |
                    MONGODB DATABASE
                           |
              HOUSEHOLDS & COLLECTIONS
```

## 8. Backend and API Structure

The backend is developed using Node.js and Express.js. It provides REST API endpoints for household and collection management.

**Household APIs**

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/households` | Retrieve household records |
| GET | `/api/households/:id` | Retrieve a household by ID |
| POST | `/api/households` | Register a household |
| PUT | `/api/households/:id` | Update household information |
| DELETE | `/api/households/:id` | Delete a household |

**Collection APIs**

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/collections` | Create a collection record |
| GET | `/api/collections/:householdId` | Retrieve household collection history |
| GET | `/api/collections/filter` | Filter collection records by date and ward |

**Dashboard API**

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard` | Retrieve dashboard information |

*The endpoint list describes the application's API structure. Additional query parameters and response formats depend on the implemented backend controllers.*

## 9. Database Design

MongoDB is used to store household information and waste collection records.

**Household Collection**

The household records maintain information such as:

- Household ID
- Household head name
- Family card information
- Contact number
- Email address
- Ward
- Address
- Reward points
- Penalty points
- QR code information

**Waste Collection Records**

Each collection record maintains:

- Household ID
- Collection date
- Waste collection status
- Reward points
- Penalty points
- Municipal officer
- Remarks

The database maintains a relationship between household records and their corresponding collection history through household IDs.

## 10. Local Installation and Setup

### Prerequisites

Install the following before running the application:

- Node.js
- npm
- MongoDB
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### Step 2: Install Dependencies

Navigate to the frontend and backend directories and install their dependencies.

```bash
npm install
```

Run this command separately in each application directory containing a `package.json` file.

### Step 3: Configure Environment Variables

Create a `.env` file in the backend directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Replace the placeholder with your MongoDB connection string. Use the variable names expected by your backend configuration.

### Step 4: Start the Backend Server

```bash
npm run dev
```

The backend server runs on the configured port.

### Step 5: Start the Frontend

Open a separate terminal, navigate to the frontend directory, and execute:

```bash
npm run dev
```

Open the local development URL displayed by Vite in your browser.

*Note: Adjust the directory names and npm scripts according to the actual repository structure.*

## 11. Deployment

The application uses separate hosting services for its frontend and backend.

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB |

**Live Application:** [Smart Waste Monitoring System](https://smart-waste-monitoring-system.vercel.app/)

**Backend Service:** [SWMS Backend API](https://smart-waste-monitoring-system.onrender.com/)

*Ensure the frontend deployment URL is correct and publicly accessible before publishing this README.*

## 12. Key Features and Technical Highlights

- Modular React frontend architecture.
- Separate Admin and Municipal Officer interfaces.
- RESTful backend API integration.
- MongoDB-based persistent data management.
- Household registration and CRUD operations.
- Ward-based household filtering.
- QR-based household identification.
- Digital waste collection record management.
- Automated reward and penalty calculation.
- Duplicate collection record prevention.
- Household-specific collection history.
- Separate frontend and backend deployment.

## 13. Future Enhancements

- Integration with the existing deep learning waste classification application.
- IoT-based waste collection verification.
- Automated household email notifications.
- Advanced ward-wise analytics.
- Enhanced reporting and monitoring features.

## 14. Author

**Monisha Pavendan**

B.E. Electronics and Communication Engineering

---

<p align="center">
  <strong>SMART WASTE MONITORING SYSTEM</strong><br/>
  <sub>Digitizing Household Waste Collection Management</sub>
</p>

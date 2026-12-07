# Trackora — Real-Time Delivery Tracking & Parcel Management System

Trackora is a full-stack parcel delivery, fleet dispatch, and real-time GPS shipment tracking web application built with **React 18 + Vite**, **Node.js + Express**, **MongoDB (Mongoose)**, and **Socket.IO**.

It supports four role-based consoles through a single unified sign-in portal (**Customer**, **Delivery Agent**, **District Admin**, and **Super Admin**), strict same-district parcel delivery enforcement, dynamic distance-based pricing, Customer Delivery OTP verification, live GPS tracking, PhonePe/UPI & COD payment flows, and automated PDF Tax Invoice emails.

---

## Key Features

### 1. Unified Authentication & Onboarding
- **Single Centralized Login (`/login`)**: Users sign in with Email / User ID and Password; the system automatically detects the role (`user`, `agent`, `district_admin`, or `admin`) and opens the matching dashboard.
- **Customer Registration (`/register`)**: Includes Privacy Policy and Terms & Conditions acceptance checkbox validation before account creation.
- **Agent Registration & Approval Workflow**:
  - Delivery Agents register with vehicle type, registration number, driving license, and operating district/state.
  - Newly registered agent accounts display a **"Waiting for Admin Approval"** screen until approved.
  - Automated approval/rejection notification emails are sent via Nodemailer when reviewed by a Super Admin or District Admin.

### 2. Customer Portal (`/user`)
- **Dashboard & Analytics**: Overview of active deliveries, total orders, and live parcel status cards.
- **Place Order (`/user/new`)**:
  - Interactive pickup and drop location selection with geolocation/geocoding and Google Maps (plus built-in fallback map).
  - **Strict Same-District Enforcement**: Ensures pickup and drop locations are within eligible serviceable states/districts and the same district.
  - **Distance-Based Delivery Pricing**: Calculates delivery charges automatically using configurable minimum base distance, flat base fee, extra per-km rate, and active promotional offers.
  - **Payment Options**: Supports Pre-paid UPI/PhonePe QR (`UTR` reference or demo scan page at `/pay/demo`) and Cash on Delivery (`COD`).
- **4-Digit Delivery OTP**: Generated per order and shown exclusively on the customer's tracking view (never exposed to agents or admins).
- **Live Order Tracking (`/user/orders/:id`)**: Real-time courier GPS location on map, journey progress stepper, timeline history, printable Shipment Receipt/Tax Invoice modal, rating/feedback, and order cancellation with configurable cancellation fee.
- **Public Tracking Link (`/track/:id`)**: Shareable tracking page with masked order ID tokens (`encodeOrderSlug`) in URLs.

### 3. Delivery Agent Console (`/agent`)
- **Assigned Deliveries**: View assigned parcels, pickup/drop coordinates, distance, and customer details.
- **Payment Verification & COD Item Value**:
  - Verify or dispute customer pre-paid UTR transactions before pickup.
  - Add/update item description & value for COD shipments or collect PhonePe QR / cash payments.
- **Live GPS Sharing**: Broadcasts live agent coordinates (`agentLocation` via Socket.IO) while `Picked-up` or `In-Transit`.
- **Two-Step Delivery Verification (`🔐 Deliver with OTP`)**:
  - **COD Orders**: Agent must confirm cash collection first, then verify the customer's 4-digit Delivery OTP.
  - **Pre-paid Orders**: Agent verifies the customer's 4-digit Delivery OTP to mark the parcel as `Delivered`.

### 4. District Admin Console (`/district-admin`)
- Scoped strictly to the assigned district:
  - **Manage Orders (`/district-admin/orders`)**: Monitor, assign agents, and manage parcels within the district.
  - **Agent Approvals (`/district-admin/agents`)**: Review, approve, or reject delivery agents registered in that district.
  - **Live Monitoring (`/district-admin/live`)**: Real-time tracking map and status overview restricted to the district.

### 5. Super Admin Dashboard (`/admin`)
- **Operations Overview & Charts (`/admin`)**: Live delivery KPIs (`StatCard`) and Recharts visualizations (7-day order trends, status split pie chart, deliveries by agent bar chart).
- **Distance Boundary & Fee Configuration**:
  - Configure `Minimum Base Distance (km)`, `Minimum Distance Delivery Fee (₹)`, `Extra Distance Rate (₹/km)`, and `Order Cancellation Fee (₹)` with an interactive distance pricing simulator.
- **District Admin Role & Credential Management (`/admin/district-admins`)**: Create, edit, activate/deactivate, view/copy credentials, and delete District Admin accounts.
- **Delivery Offers & Promos (`/admin/offers`)**: Configure minimum-order free delivery or timed promotional windows (`OfferBanner`).
- **Serviceable States & Districts (`/admin/regions`)**: Manage eligible Indian states and districts (`indiaGeoData`).
- **System Settings (`/admin/settings`)**: Upload/reset portal logo (synced via MongoDB & `Settings`), edit Privacy Policy and Terms & Conditions, and configure pricing/regions.
- **Users, Orders, Live Monitoring & Reports**: Full user/agent approval control (`/admin/users`), order management (`/admin/orders`), fleet live map (`/admin/live`), and analytics reports (`/admin/reports`).

### 6. Automated Emails & PDF Tax Invoices
- Built with **PDFKit** (`server/utils/invoicePdf.js`) and **Nodemailer** (`server/utils/emailService.js`).
- Generates structured PDF Tax Invoices (with barcode/QR code, itemized fees, and order summary) and sends confirmation emails on order placement, delivery completion, and agent approval decisions.
- Mobile-responsive UI across Customer, Agent, District Admin, and Super Admin views (`src/index.css`, `src/pages/OrderDetails.css`).

---

## Tech Stack

- **Frontend**: React 18, Vite 5, React Router DOM v6, Axios, Socket.IO Client, Recharts, Custom CSS
- **Backend**: Node.js (ES Modules), Express 4, Socket.IO 4
- **Database**: MongoDB with Mongoose 8 ODM
- **Auth & Security**: JSON Web Tokens (`jsonwebtoken`), `bcryptjs`
- **Documents & Email**: PDFKit, Nodemailer
- **Maps**: Google Maps JavaScript API (with built-in fallback map if no API key is configured)
- **Deployment Ready**: Configured for Vercel (`vercel.json`) and static `dist` serving from Express

---

## Project Structure

```text
delivery-tracker/
├── index.html
├── package.json
├── vite.config.js
├── vercel.json
├── .env.example
├── src/
│   ├── main.jsx
│   ├── App.jsx                        # Lazy-loaded routes & role guards
│   ├── index.css                      # Global & responsive mobile styles
│   ├── context/
│   │   └── AppContext.jsx             # Auth, notifications, toasts, settings, socket
│   ├── hooks/
│   │   ├── useGeoShare.js             # Live GPS sharing hook for agents
│   │   └── useLiveData.js             # Data fetching + live updates hook
│   ├── services/
│   │   ├── api.js                     # Axios client & mock-mode switch
│   │   ├── mock.js                    # In-browser mock database fallback
│   │   └── socket.js                  # Socket.IO client connection
│   ├── utils/
│   │   ├── barcode.js / qrCode.js     # Client-side barcode & QR utilities
│   │   ├── geoHelper.js / routing.js  # Distance & road route helpers
│   │   ├── helpers.js                 # Pricing calculation, validators, slug encoding
│   │   └── indiaGeoData.js            # Indian states & districts directory
│   ├── components/
│   │   ├── Navbar.jsx, Sidebar.jsx, Layout.jsx, Footer.jsx
│   │   ├── MapView.jsx, DataTable.jsx, Modal.jsx, Toast.jsx
│   │   ├── AssignAgentModal.jsx, AgentQRModal.jsx, AgentDisputeModal.jsx
│   │   ├── AddItemValueModal.jsx, DeliveryVerificationModal.jsx
│   │   ├── PaymentGatewayModal.jsx, ShipmentReceiptModal.jsx
│   │   ├── AdminOfferEditor.jsx, AdminRegionManager.jsx, OfferBanner.jsx
│   │   ├── StatusBadge.jsx, Timeline.jsx, DeliveryCelebration.jsx
│   │   └── BrandSplash.jsx, FreightHero.jsx, CodeViews.jsx, ErrorBoundary.jsx, UI.jsx
│   └── pages/
│       ├── auth/Auth.jsx
│       ├── user/UserPages.jsx
│       ├── agent/AgentPages.jsx
│       ├── admin/AdminPages.jsx, AdminOffersPage.jsx, SystemSettings.jsx
│       ├── OrderDetails.jsx & OrderDetails.css
│       ├── PublicTrackingPage.jsx
│       └── CustomerPhonePeScanPage.jsx
└── server/
    ├── server.js                      # Express + HTTP + Socket.IO server entry
    ├── socket.js                      # Socket.IO room & event handlers
    ├── package.json
    ├── config/db.js                   # MongoDB connection setup
    ├── middleware/auth.js             # JWT & role-based route guards
    ├── models/
    │   ├── User.js
    │   ├── Order.js
    │   ├── Pricing.js
    │   ├── Settings.js
    │   └── Sequence.js
    ├── routes/
    │   ├── authRoutes.js
    │   ├── orderRoutes.js
    │   ├── userRoutes.js
    │   ├── pricingRoutes.js
    │   └── settingsRoutes.js
    └── utils/
        ├── seed.js                    # Auto-seeds demo users, pricing & sample orders
        ├── invoicePdf.js              # PDFKit Tax Invoice generator
        ├── emailService.js            # Nodemailer templates & attachments
        ├── geocoder.js, indiaGeoData.js
        └── barcode.js, qrCode.js
```

---

## Installation & Setup

### 1. Clone & Install Dependencies

From the project root directory:
```bash
npm install
```
If installing backend dependencies separately:
```bash
cd server && npm install
```

### 2. Configure Environment Variables

**Frontend (`.env` in root — see `.env.example`):**
```env
VITE_API_URL=http://localhost:5001/api
VITE_SOCKET_URL=http://localhost:5001
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
VITE_USE_MOCK=false
```
> Set `VITE_USE_MOCK=true` to run the frontend in standalone in-browser demo mode without a backend.

**Backend (`server/.env`):**
```env
PORT=5001
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority
JWT_SECRET=your_secure_jwt_secret
CLIENT_ORIGIN=http://localhost:5173
EMAIL_USER=your_gmail_address@gmail.com
EMAIL_PASS=your_gmail_app_password
EMAIL_FROM="Trackora Delivery" <your_gmail_address@gmail.com>
```

### 3. Run the Application

**Start Backend Server:**
```bash
npm run server
# or with nodemon auto-reload:
npm run server:dev
```

**Start Frontend Dev Server:**
```bash
npm run dev
```

**Build for Production:**
```bash
npm run build
```

---

## Default Seeded Demo Accounts

When connected to a fresh database (`server/utils/seed.js`), default demo accounts are seeded automatically:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Super Admin** | `admin@demo.com` | `admin123` |
| **Delivery Agent** | `agent@demo.com` | `agent123` |
| **Customer** | `user@demo.com` | `user123` |

*(District Admin logins can be created and managed directly from the Super Admin Dashboard under **District Admin Role & Credential Management**.)*

---

## Main REST API Endpoints

- **Health & Root**
  - `GET /api/health` — API & MongoDB health status
- **Authentication (`/api/auth`)**
  - `POST /api/auth/login` — Unified role-based login
  - `POST /api/auth/register` — Customer or Agent registration
  - `GET /api/auth/me` — Current authenticated user profile
- **Orders (`/api/orders`)**
  - `GET /api/orders` — List all orders (Admin / District Admin scoped)
  - `GET /api/orders/my` — Customer's orders
  - `GET /api/orders/assigned` — Agent's assigned orders
  - `GET /api/orders/:id` — Single order details
  - `POST /api/orders` — Create parcel order & generate Delivery OTP
  - `PATCH /api/orders/:id/status` — Update parcel status
  - `POST /api/orders/:id/deliver-with-otp` — Verify COD cash (if applicable) & Customer OTP to deliver
  - `PATCH /api/orders/:id/assign` — Assign delivery agent
  - `PATCH /api/orders/:id/location` — Update coordinates
  - `PATCH /api/orders/:id/payment-verification` — Verify/dispute UTR payment
  - `PATCH /api/orders/:id/item-value` — Update COD item description/value
  - `PATCH /api/orders/:id/resubmit-payment` — Resubmit payment UTR
  - `POST /api/orders/:id/collect-payment` — Record COD / PhonePe QR payment
  - `POST /api/orders/:id/cancel` — Cancel order with fee tracking
  - `GET /api/orders/:id/invoice-pdf` — Download PDF Tax Invoice
  - `POST /api/orders/:id/send-invoice` / `send-delivered-email` — Email Tax Invoice / confirmation
  - `POST /api/orders/:id/feedback` — Submit customer delivery rating/review
  - `DELETE /api/orders/:id` / `DELETE /api/orders/all` — Delete order(s)
- **Users (`/api/users`)**
  - `GET /api/users` — List users/agents/district admins
  - `POST /api/users`, `PUT /api/users/:id`, `DELETE /api/users/:id` — User & District Admin CRUD
  - `PATCH /api/users/:id/toggle` — Activate/deactivate user
  - `PATCH /api/users/:id/approval` — Approve or reject pending delivery agent
- **Pricing & Settings (`/api/pricing`, `/api/settings`)**
  - `GET /api/pricing`, `POST /api/pricing`, `POST /api/pricing/offer` — Distance pricing rules & delivery offers
  - `GET /api/settings`, `POST /api/settings` — Serviceable regions, custom logo, privacy policy, and terms

---

## Socket.IO Real-Time Events

- **Server → Client**: `orderCreated`, `orderStatusUpdated`, `orderAssigned`, `pricingUpdated`, `offerUpdated`, `agentLocationUpdated`, `newNotification`
- **Client → Server**: `agentLocation` (streams live agent GPS coordinates during active deliveries)

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite development server (`http://localhost:5173`) |
| `npm run build` | Builds production bundle into `dist/` |
| `npm run preview` | Previews the built production frontend |
| `npm run server` | Starts the Express + Socket.IO backend (`server/server.js`) |
| `npm run server:dev` | Starts the backend with `nodemon` for development |

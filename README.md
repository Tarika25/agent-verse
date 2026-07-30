# AutoGuard AI

An autonomous vehicle intelligence platform that monitors your vehicle in real-time using 9 specialized AI agents. Register your vehicle, and the system immediately begins ECU telemetry monitoring, fault detection, predictive maintenance, and automated notifications — all without manual intervention.

## Features

- **Real-time ECU Monitoring** — Simulates OBD-II / CAN Bus telemetry (engine temp, battery, oil level, brake health, DTC fault codes)
- **9 AI Agents** — Commander, FaultVision, LifePulse, DriveAssist, ServiceSync, CareConnect, ShieldWatch, PartsLink, InsightForge
- **Autonomous Fault Detection** — Detects faults and dispatches all agents automatically
- **Email Notifications** — Sends fault alerts to the vehicle owner and service center via EmailJS
- **Diagnostic Console** — Live log stream of all agent activity
- **Analysis Pipeline** — Visual step-by-step progress tracker
- **Vehicle Registration** — Simple form to onboard a vehicle and activate monitoring

## Running the project

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

## Email Notifications Setup (Optional)

To enable live email alerts:

1. Sign up free at [emailjs.com](https://emailjs.com) and connect your Gmail or SMTP service
2. Create two email templates using these variables: `{{to_name}}`, `{{to_email}}`, `{{vehicle_number}}`, `{{fault_code}}`, `{{severity}}`, `{{engine_temp}}`, `{{battery_level}}`, `{{oil_level}}`, `{{brake_health}}`, `{{fault_description}}`, `{{action_required}}`, `{{appointment_date}}`, `{{estimated_cost}}`
3. Paste your credentials into the constants at the top of `src/app/App.tsx`:

```ts
const EMAILJS_SERVICE_ID     = "your_service_id";
const EMAILJS_FAULT_TEMPLATE = "your_fault_template_id";
const EMAILJS_SVC_TEMPLATE   = "your_service_template_id";
const EMAILJS_PUBLIC_KEY     = "your_public_key";
```

## N8N Webhook (Optional)

The app sends telemetry to an N8N webhook for real AI agent orchestration. Without it, the app falls back to a built-in mock response generator. To connect your own workflow, update `N8N_WEBHOOK_URL` in `src/app/App.tsx`.

## Tech Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS v4
- Motion (Framer Motion)
- EmailJS
- Lucide React icons
- Sonner (toast notifications)

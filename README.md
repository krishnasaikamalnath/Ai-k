# FINDORA AI — Intelligent Lost & Found, Vision & Safety Awareness Platform

FINDORA AI is a full-stack, AI-powered lost-and-found recovery platform built with **Next.js App Router**, **TypeScript**, **Tailwind CSS**, **Supabase (PostgreSQL, Auth, Storage, RLS)**, **TensorFlow.js (COCO-SSD)**, and **Google Gemini API**.

## Key Features

- **Landing Page & Live Stats**: Displays real database counts (or clearly labeled sample data in Demo Mode) with quick actions for Report Lost Item, Report Found Item, Find My Item, Live AI Scanner, and External Sensors.
- **Authentication & RBAC**: Supabase Auth registration, email verification, login, logout, password reset, protected dashboard routes, and `user` / `admin` role-based access control. Includes an optional Demo Mode fallback when `.env.local` keys are not configured.
- **Real-Time AI Camera Object, Colour & Size Scanner (`/scanner`)**:
  - Lazy-loads **TensorFlow.js COCO-SSD** for multi-object real-time detection with configurable inference frequency, pause/resume, fullscreen mode, capture-to-report, and offline edge-segmentation fallback.
  - **White-Balanced Colour Detection**: Identifies 13 colour categories (`Black`, `White`, `Red`, `Blue`, `Green`, `Yellow`, `Orange`, `Purple`, `Brown`, `Grey`, `Silver`, `Gold`, `Multicolour`), secondary colours, and lighting uncertainty warnings.
  - **Approximate Size Estimation**: Reports relative bounding-box proportions by default and computes approximate `cm`/`in` dimensions only when calibrated with a known reference object.
  - **Green Scanning HUD**: Renders neon green bounding boxes and labels as visual detection feedback (not a safety guarantee).
- **Safety Awareness & Intelligent Audio Alerts**:
  - Screens camera frames and report text for uncertain potential hazard indicators (`sharp_object`, `firearm`, `suspicious_package`, `explosive_hazard`, `dangerous_electronics`).
  - Displays non-intervention guidance (keep safe distance, contact emergency/security services), requires explicit user consent to store private `safety_alerts`, and provides volume-controlled audio chimes, optional time-bounded siren, mute toggle, and vibration fallback.
- **8-Signal Weighted AI Matching Engine & Recovery Agent**:
  - Scores matches across Image similarity (25%), Description similarity (20%), Category (15%), Colour (10%), Distinguishing features & brand (10%), Size (5%), Location proximity (10%), and Date/time proximity (5%) with dynamic weight normalization.
  - Supports manual review/dismissal, ownership verification claims, and dual-party handover confirmation.
- **Modular External Sensor Framework (`/sensors`)**:
  - Checks browser API support (Web Bluetooth, Web Serial, WebHID, Network Info) and manages certified external RF, BLE tracker, metal, UV, and X-ray checkpoint gateways.
  - Enforces strict hardware transparency: smartphone cameras cannot perform X-ray, UV, metal detection, or 30-metre object tracking.
- **Admin Control Center (`/admin`)**: Moderate/flag reports, manage user roles, review claims, and monitor scanner events, private safety alerts, and AI analysis logs.

## Local Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Configure environment variables**:
   Copy `.env.example` to `.env.local` and fill in your credentials (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`, `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_DEMO_MODE`).

3. **Run Supabase SQL Migrations**:
   Open your Supabase Dashboard → **SQL Editor**, and run in order:
   1. `supabase/migrations/001_initial_schema.sql`
   2. `supabase/migrations/002_seed_demo.sql` *(optional sample demo items)*
   3. `supabase/migrations/003_advanced_features_upgrade.sql` *(adds colour/size columns & detection/sensor/safety/AI log tables)*

4. **Run the development server**:
   ```bash
   npm run dev
   ```
   Visit `http://localhost:3000`.

5. **Run verification checks**:
   ```bash
   npm run typecheck
   npm run lint
   npm test
   npm run build
   ```

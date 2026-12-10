# AI Lost & Found Platform

A modern, responsive Lost & Found web application built with **React, TypeScript, and Tailwind CSS**.

## Main Pages
1. **Home Page** (`/`) – Hero overview, live platform stats, how-it-works flow, top simulated matches, and recent items.
2. **Login & Registration Page** (`/auth`) – Account sign-in/sign-up plus 1-click Demo User and Demo Admin login buttons.
3. **Report Lost Item Page** (`/report-lost`) – Drag-and-drop photo upload with preview, item details, date, approximate location, and secret ownership verification question.
4. **Report Found Item Page** (`/report-found`) – Photo upload, item details, storage drop-off location, and verification challenge setup.
5. **View All Items Page** (`/items`) – Full-text search, Lost/Found toggle, category and status filters, item inspection modal, and claim workflow.
6. **AI Matching Results Page** (`/matches`) – Side-by-side comparison of lost and found reports with simulated match percentages and 5-factor breakdown bars.
7. **User Dashboard** (`/dashboard`) – Personal reports, simulated match alerts, ownership claim status, and notifications.
8. **Admin Dashboard** (`/admin`) – Ownership verification review queue (Approve/Reject with notes), item status management, and demo data reset.

## Simulated Matching Transparency
Match percentages and answer similarity scores are computed locally using a **simulated heuristic algorithm** (category fit, keyword overlap, location tokens, date window, and color cue) for demonstration purposes rather than a real AI/ML model.

## How to Run
```powershell
cd ai-lost-found-platform
npm.cmd install
npm.cmd run dev
```
Open the local URL printed by Vite (typically `http://localhost:5173`) in your browser.

### Demo Credentials
- **Demo User:** `aarav@campus.edu` / `password123`
- **Demo Admin:** `admin@lostfound.ai` / `admin123`

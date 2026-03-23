# Brew & Apply — Job Search Dashboard

A single-page coffee chat tracker and job application tracker with a warm, coffee-themed UI. All data is stored in your browser's `localStorage` — no server required.

## Getting Started

Open `index.html` in any modern browser. That's it — no build step, no dependencies.

## Features

### Coffee Chat Tracker
- Track networking contacts with name, company, role, LinkedIn profile, email, phone
- Status tracking: Not Reached Out → Reached Out → Scheduled → Completed → Follow-up Needed
- Priority levels (High / Medium / Low)
- Record how you met, referral sources, chat dates, and freeform notes
- Clickable LinkedIn links directly in the table

### Job Application Tracker
- Track applications with company, role, job posting URL, salary range, location
- Contact info per application: recruiter/HM name, LinkedIn profile, email
- Status pipeline: Saved → Applied → Phone Screen → Interview → Offer (or Rejected/Withdrawn)
- Visual progress bar per application
- Deadline tracking with overdue highlighting in red

### Pipeline (Kanban) View
- Drag-free Kanban board showing applications across pipeline stages
- Quick status updates via the detail panel

### Dashboard Sidebar
- Live stats: total coffee chats, applications, interviews, response rate
- Quick filters: All, High Priority, Needs Follow-up, This Week
- Upcoming scheduled chats list

### Data Management
- **Export**: Download all data as a JSON file (header bar → Export)
- **Import**: Load a previously exported JSON file (header bar → Import), merges without duplicating

### Keyboard Shortcuts
| Key | Action |
|-----|--------|
| `1` | Switch to Coffee Chats |
| `2` | Switch to Job Applications |
| `3` | Switch to Pipeline view |
| `n` | Add new record (context-aware) |
| `Esc` | Close detail panel or modal |

## Data Storage

All data lives in `localStorage` under keys `brew-coffee` and `brew-jobs`. Use the Export/Import buttons to back up or transfer data between browsers.

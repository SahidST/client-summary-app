# Client Summary App

A full-stack web application where users can create and manage templates and client entries, then view them together on a summary page.

## How to Install and Run the Application

### Prerequisites
- Node.js 16+ installed
- npm or yarn
- Git

### Installation Steps

```bash
# 1. Clone the repository
git clone https://github.com/SahidST/client-summary-app.git
cd client-summary-app

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
http://localhost:3000
```

The SQLite database (app.db) is created automatically on first run.

## Tech Stack Used

| Component | Technology |
|-----------|------------|
| Frontend | Next.js 16 + React 19 |
| Backend | Next.js API Routes |
| Database | SQLite 3 (better-sqlite3) |
| Authentication | httpOnly Cookies + bcryptjs |
| Styling | Minimal CSS |

**Key Dependencies:**
- **better-sqlite3**: File-based SQL database
- **bcryptjs**: Password hashing (10-round salt)

## Architecture Decisions

### Database: SQLite
Chose SQLite because it requires zero setup, stores data in a file within the project, and needs no paid subscriptions. **Trade-off:** Not suitable for high concurrency, but perfect for this single-user application.

### Authentication: Cookies + Sessions
Used httpOnly cookies for secure, session-based authentication. httpOnly flag prevents XSS attacks, and SameSite=Lax prevents CSRF attacks. **Alternative:** JWT tokens would require more complex refresh logic.

### API Design: REST
Built RESTful endpoints following standard patterns (GET, POST, PUT, DELETE) on `/api/templates`, `/api/clients`, `/api/summary`. Simple, intuitive, and easy to test.

### State Management: React Hooks
Used only `useState` and `useEffect` without external libraries (no Redux). Lightweight, clear data flow, and appropriate for 6-page application. Each page fetches its own data on mount.

## What Would Be Improved With More Time

With 2–3 additional hours, I would:

- **Mobile Responsiveness**: Add CSS media queries and a hamburger menu for better mobile experience
- **Enhanced Features**: Implement email notifications and PDF export functionality for summaries
- **Production Readiness**: Add rate limiting on API endpoints plus automated daily database backups


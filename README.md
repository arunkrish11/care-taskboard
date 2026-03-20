# Care Taskboard (Next.js)

A responsive taskboard for managing patient care tasks in a dialysis center. Focused on clean UI, state management, and handling unreliable APIs.

---

## Tech Stack

- Next.js (React + TypeScript)
- Tailwind CSS
- React Query
- Next.js API Routes (mock backend)

---

## Features

- Taskboard view (patients × task status)
- Filter by role and time
- Create and update tasks
- Optimistic UI updates
- Responsive design
- Error handling with retries and rollback

---

## Architecture

UI → React Query → API Routes → Mock Data

- UI handles interactions  
- React Query manages server state  
- API routes simulate backend  

---

## Data Model

**Patient**
- id, name, age  

**Task**
- id, title  
- status (todo | in-progress | completed)  
- role (nurse | dietician | social_worker)  
- dueDate  
- patientId  

---

## Key Decisions

- Used Next.js for structure and built-in API routes  
- Used React Query for server-state handling  
- Avoided SSR as it’s not needed  

---

## Assumptions

- Tasks belong to one patient  
- Roles are predefined  
- Backend may return incomplete data  

---

## Failure Handling

- Retry on network errors  
- Rollback on failed optimistic updates  
- Fallback UI for missing data  
- Loading states for slow responses  

---

## Setup

```bash
git clone https://github.com/your-username/care-taskboard.git
cd care-taskboard
npm install
npm run dev
```

---

## Project Structure

/app        → pages & API routes  
/components → UI components  
/lib        → API & utilities  
/types      → TypeScript types  

---

## Tests

- Optimistic update logic  
- Error rollback handling  

---

## AI Usage

- Used for structure and debugging  
- Reviewed and simplified manually  
- Avoided over-engineered solutions  

---

## Author

Arun krishnan K

Final Year Project for Samuel Monday

## Full-stack structure

The existing Django application at the repository root is the backend. It owns authentication, student, staff, admin, appointment, report, chat, and database workflows. A modern React + TypeScript + Tailwind CSS frontend is in [`frontend/`](frontend/) and provides the adviser dashboard.

Run the frontend with:

```bash
cd frontend
npm install
npm run dev
```

The frontend currently uses representative appointment data and is ready to connect to the Django routes. This rebuild improves the stack alignment and makes the frontend/backend boundary explicit. It does not change the repository's original creation date or turn bundled vendor assets into user-generated files.

>> Get Started
>> Choose a User Account eg. Adminstrator, Student, Staff.
>> Register and Login
>> Book Appointments and also Join a chat room for video conferencing.

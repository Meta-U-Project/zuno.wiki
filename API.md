# 📡 API Documentation

## Authentication
- `POST /auth/register` – Register with email and password
- `POST /auth/login` – Login and receive JWT token
- `POST /auth/logout` – End user session

## Canvas Integration
- `GET /canvas/courses` – Get list of enrolled courses
- `GET /canvas/assignments` – Sync assignments
- `GET /canvas/discussions` – Sync discussions
- `GET /canvas/calendar` – Sync lecture events from ICS

## Google Integration
- `GET /google/connect` – Start Google OAuth flow
- `GET /google/sync` – Sync lectures to Google Calendar
- `DELETE /google/disconnect` – Disconnect Google Calendar

## Tasks
- `GET /tasks` – Fetch synced and manual tasks
- `POST /tasks` – Create a new task
- `PUT /tasks/:id` – Update task details
- `DELETE /tasks/:id` – Delete a task

## Notes
- `GET /notes/:courseId` – Get notes for a specific course
- `POST /notes` – Create a new note
- `PUT /notes/:id` – Edit an existing note
- `DELETE /notes/:id` – Delete a note

## Notifications
- `POST /notifications/send` – Send notification to user (email/SMS)

## AI Chat
- `POST /chat/message` – Send message to Gemini assistant
- `GET /chat/history` – Fetch stored conversation history
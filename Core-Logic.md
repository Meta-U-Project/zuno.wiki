# ⚙️ Core Logic

## Zuno Score
Zuno Score is calculated using a weighted algorithm based on:
- **Deadline proximity** (normalized to days remaining)
- **Task type** (assignments have higher weight than discussions)
- **Task points** or fallback to default weights
- **Completion status** (binary or decaying trust factor)
- **Cold start logic** to estimate initial behavior for new users

## Smart Scheduler
- Generates study blocks for high-priority tasks
- Avoids conflicts with lectures and existing calendar events
- Supports study session duration customization
- Study blocks are stored and visualized in the calendar view
- Logic lives in `priorityUtils.js` and `schedulerUtils.js`

## AI Chatbot
- Uses Google Gemini API
- All messages are stored in persistent chat history for context
- Current use is limited to Q&A; no direct action on schedules or tasks

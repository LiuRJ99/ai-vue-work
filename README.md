# AI Vue Frontend

This is the Vue frontend for the AI chat application.

## Features

- Real-time chat interface with message history
- Loading indicators during AI processing
- Responsive design for desktop and mobile
- Integration with the Python backend API

## Setup

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

The application will be available at http://localhost:3000

## Configuration

The frontend is configured to proxy API requests to the Python backend running at http://localhost:8000.

## Components

- `App.vue` - Main application component with chat interface
- API calls to `/api/chat` endpoint
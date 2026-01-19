# Hari.ai - AI Chat Application

## Overview

Hari.ai is a full-stack AI chat application built with React frontend and Express backend. It provides a conversational AI interface with real-time streaming responses, persistent conversation history, and markdown rendering for AI responses. The application uses OpenAI-compatible APIs through Replit's AI Integrations for chat, image generation, and audio processing capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack Query (React Query) for server state
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Animations**: Framer Motion for smooth transitions
- **Markdown**: react-markdown for rendering AI responses

The frontend follows a component-based architecture with:
- Pages in `client/src/pages/` (Home, Chat, NotFound)
- Reusable UI components in `client/src/components/ui/` (shadcn/ui)
- Chat-specific components in `client/src/components/chat/`
- Custom hooks in `client/src/hooks/` for data fetching and mutations

### Backend Architecture
- **Framework**: Express 5 with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Build**: Vite for development, esbuild for production bundling
- **API Pattern**: RESTful endpoints with SSE streaming for chat responses

The backend is organized into integration modules:
- `server/replit_integrations/chat/` - Core chat functionality
- `server/replit_integrations/image/` - Image generation via AI
- `server/replit_integrations/audio/` - Speech-to-text and text-to-speech
- `server/replit_integrations/batch/` - Batch processing utilities

### Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: `shared/schema.ts` exports from `shared/models/`
- **Migrations**: Managed via `drizzle-kit push`

Database schema includes:
- `conversations` - Chat conversation metadata with title and timestamps
- `messages` - Individual messages with role (user/assistant), content, and conversation reference

### API Structure
- `GET /api/conversations` - List all conversations
- `POST /api/conversations` - Create new conversation
- `GET /api/conversations/:id` - Get conversation with messages
- `DELETE /api/conversations/:id` - Delete conversation
- `POST /api/conversations/:id/messages` - Send message (SSE streaming response)
- `POST /api/generate-image` - Generate images via AI

### Development vs Production
- Development uses Vite dev server with HMR
- Production builds client with Vite, bundles server with esbuild
- Static files served from `dist/public` in production

## External Dependencies

### AI Services
- **OpenAI-compatible API**: Accessed via Replit AI Integrations
  - Environment variables: `AI_INTEGRATIONS_OPENAI_API_KEY`, `AI_INTEGRATIONS_OPENAI_BASE_URL`
  - Used for chat completions, image generation, and audio processing

### Database
- **PostgreSQL**: Primary database
  - Connection via `DATABASE_URL` environment variable
  - Session storage via `connect-pg-simple`

### Key NPM Packages
- `openai` - OpenAI SDK for AI API calls
- `drizzle-orm` + `drizzle-kit` - Database ORM and migrations
- `@tanstack/react-query` - Data fetching and caching
- `react-markdown` - Markdown rendering in chat
- `framer-motion` - Animations
- `date-fns` - Date formatting
- `zod` + `drizzle-zod` - Schema validation

### Replit-Specific
- `@replit/vite-plugin-runtime-error-modal` - Error overlay
- `@replit/vite-plugin-cartographer` - Development tooling
- `@replit/vite-plugin-dev-banner` - Development banner
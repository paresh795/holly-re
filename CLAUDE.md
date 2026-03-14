# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Plan & Review

### Before starting work
- Always in plan mode to make a plan
- After get the plan, make sure you Write the plan to .claude/tasks/TASK_NAME.md.
- The plan should be a detailed implementation plan and the reasoning behind them, as well as tasks broken down.
- If the task require external knowledge or certain package, also research to get latest knowledge (Use Task tool for research)
- Don't over plan it, always think MVP.
- Once you write the plan, firstly ask me to review it. Do not continue until I approve the plan.

### While implementing
- You should update the plan as you work.
- After you complete tasks in the plan, you should update and append detailed descriptions of the changes you made, so following tasks can be easily hand over to other engineers.


## Development Commands

- **Development server**: `npm run dev` (uses turbopack for faster builds)
- **Build project**: `npm run build`
- **Start production**: `npm start`
- **Lint code**: `npm run lint`
- **Type checking**: `npm run build` (includes TypeScript checking)

## Architecture Overview

Holly Studio is a Next.js 15 application with a sophisticated chat interface that communicates with an n8n backend for AI-powered creative projects. The application uses a hybrid local/cloud state management system.

### Core Technologies

- **Next.js 15** with App Router and React 19
- **TypeScript** for type safety
- **Zustand** for client-side state management
- **Supabase** for persistence and long-operation monitoring
- **TailwindCSS** with custom Holly theme tokens
- **shadcn/ui** components with Radix UI primitives

### State Management Architecture

The application uses a **dual-layer state system**:

1. **Local State (Primary)**: Zustand store (`src/store/index.ts`) manages chat history and UI state
2. **Cloud State (Secondary)**: Supabase serves as backup and enables cross-session persistence

**Critical State Flow**:
- Chat messages are immediately stored in local Zustand store
- State is auto-saved to localStorage for persistence
- Supabase state is refreshed periodically and merged intelligently
- Recent user messages (within 30 seconds) are protected from being overwritten

### Webhook System & Long Operations

The application handles both quick responses and long-running operations (video generation, etc.) through a sophisticated polling system:

**Hybrid Monitoring System** (`src/lib/webhook.ts`):
- **Phase 1** (0-30s): Fast polling at 500ms intervals for immediate responses
- **Phase 2** (30s-2min): Medium polling at 2s intervals for image generation
- **Phase 3** (2min+): Database polling fallback every 15s for long operations

**Operation Store** (`src/lib/operation-store.ts`): In-memory singleton for tracking operation states across API routes.

### Key Components Structure

```
src/
├── app/
│   ├── api/
│   │   ├── webhook/route.ts          # Proxy to n8n webhook
│   │   ├── operation-status/         # Operation polling endpoint
│   │   └── operation-complete/       # Manual completion trigger
│   └── page.tsx                      # Main application entry
├── components/
│   ├── chat/                         # Core chat functionality
│   │   ├── ChatPage.tsx             # Main chat container
│   │   ├── ChatLog.tsx              # Message display
│   │   ├── ChatComposer.tsx         # Message input
│   │   ├── MessageBubble.tsx        # Individual messages
│   │   └── Sidebar.tsx              # Project state sidebar
│   ├── project/
│   │   └── ProjectGate.tsx          # Project loading/creation
│   └── ui/                          # shadcn/ui components
├── lib/
│   ├── webhook.ts                   # Main webhook communication
│   ├── operation-store.ts           # Operation state management
│   ├── supabase.ts                  # Database client
│   ├── media-detection.ts           # URL media type detection
│   └── utils.ts                     # Utilities and cn() helper
├── store/
│   └── index.ts                     # Zustand store definition
└── types/
    └── index.ts                     # TypeScript interfaces
```

### Data Types

**Core Types** (`src/types/index.ts`):
- `Message`: Chat message with role, content, timestamp, mediaUrls
- `ProjectState`: Complete project state including history, assets, phase, checklist
- `WebhookRequest`/`WebhookResponse`: n8n communication interfaces

### Theme System

Custom CSS variables in `src/app/globals.css`:
- `--holly-bg`: Light background
- `--holly-fg`: Text color  
- `--holly-accent`: Primary accent
- `--holly-accent-muted`: Subtle accent

Use Tailwind classes: `bg-holly-bg`, `text-holly-fg`, `bg-holly-accent`, `bg-holly-accent-muted`

### Environment Variables

Required for full functionality:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_key
NEXT_PUBLIC_N8N_WEBHOOK_URL=your_n8n_webhook_url
```

### Database Schema

**Supabase Table**: `project_states`
- `project_id` (text, primary key)
- `state_data` (jsonb) - Contains full ProjectState object
- `updated_at` (timestamp)

**Important**: Row Level Security must be disabled for MVP functionality.

### Development Guidelines

- **State Updates**: Always update Zustand store first, then auto-save to localStorage
- **Message Handling**: Use `addMessage()` and `updateMessage()` store actions
- **Long Operations**: Trust the hybrid polling system - don't implement custom polling
- **Error Handling**: Use toast notifications via `sonner` for user feedback
- **Media Detection**: URLs are automatically detected and rendered inline via `media-detection.ts`

### Testing & Production

- Run `npm run build` to verify TypeScript compilation
- Check browser console for detailed operation monitoring logs
- Use "Debug Mode" in the UI to see detailed polling information
- Long operations can take up to 20 minutes - this is expected behavior

### API Endpoints

- `POST /api/webhook` - Proxy to n8n webhook with intelligent operation handling
- `GET /api/operation-status/[operationId]` - Check operation status
- `POST /api/operation-complete` - Manual operation completion trigger
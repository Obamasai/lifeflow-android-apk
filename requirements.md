# Idea Workflow requirements

## Product
Build a premium personal life-management workspace named Idea Workflow with the philosophy “Design your days. Build your life.” It should help users manage tasks, relationships, growth, discovery, reflection, and AI-assisted planning without feeling like a generic SaaS dashboard.

## UX
- Warm off-white/light and dark themes with forest green as the restrained accent.
- Persistent desktop sidebar; usable mobile layout.
- Overview is the primary experience and should feel immediately useful.
- Every visible action either works, changes state, or communicates its setup state.
- Avoid fake AI output. If AI is not connected, say so clearly.

## First milestone
- Responsive app shell with Overview, My Tasks, Calendar, Relationships, Growth, Discover, Workflow AI, Journal, Settings.
- Local persistence for tasks, habits, journal entries, and theme preference so interactions survive refresh.
- Quick add task, task completion, and add journal entry.
- Daily progress and life-balance overview.
- AI assistant page with truthful connector state and suggested prompts.
- Route manifest and project documentation kept in sync.

## Future-ready
- Supabase or managed database tables for user-specific data and RLS.
- Secure server-side AI endpoint with provider credentials kept off the frontend.
- Authentication, calendar events, relationships, skills, goals, discovery recommendations, reminders, and server-backed persistence.

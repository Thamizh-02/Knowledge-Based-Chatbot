# Source Code Structure

This directory contains the React TypeScript source code for the Knowledge-Based Chatbot application.

## Directory Layout

```
src/
├── lib/
│   ├── auth-context.tsx              # Authentication context, hooks, and types
│   ├── db.ts                         # Database/API client setup
│   ├── types.ts                      # Shared TypeScript types and interfaces
│   └── utils.ts                      # Utility functions
│
├── components/
│   ├── auth/
│   │   ├── login-form.tsx            # Login form component
│   │   ├── register-form.tsx         # User registration form
│   │   └── auth-guard.tsx            # Auth protection wrapper
│   │
│   ├── dashboard/
│   │   ├── dashboard.tsx             # Main dashboard layout
│   │   ├── sidebar.tsx               # Left navigation sidebar
│   │   ├── header.tsx                # Top header with user profile
│   │   ├── chat-interface.tsx        # Q&A chat component
│   │   ├── github-actions.tsx        # GitHub tools interface
│   │   ├── knowledge-sources.tsx     # Document management UI
│   │   └── activity-logs.tsx         # Activity audit trail viewer
│   │
│   ├── common/
│   │   ├── button.tsx                # Reusable button component
│   │   ├── card.tsx                  # Reusable card component
│   │   ├── dialog.tsx                # Dialog/modal component
│   │   ├── tabs.tsx                  # Tabbed interface component
│   │   └── loading.tsx               # Loading spinner component
│   │
│   └── hooks/
│       ├── useAuth.ts                # Auth context hook
│       ├── useChat.ts                # Chat management hook
│       ├── useGitHubTools.ts         # GitHub integration hook
│       └── useKnowledgeBase.ts       # Knowledge base operations hook
│
├── routes/
│   ├── __root.tsx                    # Root layout with AuthProvider
│   ├── index.tsx                     # Main route with auth flow
│   └── dashboard/
│       ├── index.tsx                 # Dashboard layout route
│       ├── chat.tsx                  # Chat page route
│       ├── knowledge.tsx             # Knowledge management page
│       └── activity.tsx              # Activity logs page
│
├── styles/
│   ├── globals.css                   # Global styles and Tailwind imports
│   ├── components.css                # Component-specific styles
│   └── tailwind.config.ts            # Tailwind CSS configuration
│
├── App.tsx                           # Main App component
├── index.html                        # HTML entry point
├── main.tsx                          # Vite/React entry point
└── vite-env.d.ts                     # Vite type definitions
```

## Key Files & Components

### Authentication (`lib/auth-context.tsx`)
- Manages user authentication state
- Handles login, signup, and logout
- Provides JWT token management
- Role-based access control (Admin/User/Manager)
- Session persistence using localStorage

### Dashboard Components

#### chat-interface.tsx
- Real-time chat interface for Q&A
- Message history display
- Auto-scroll to latest messages
- Input validation and error handling
- Integration with knowledge base retrieval

#### github-actions.tsx
- Tabbed interface for GitHub tools
- Create Issues form
- Create Pull Requests form
- Create Milestones form
- Create Deployments form
- Form validation and confirmation dialogs
- Error handling and success feedback

#### knowledge-sources.tsx
- Admin-only document upload interface
- Supports PDF, DOC, CSV, Excel, and URLs
- Document listing with metadata
- CRUD operations for knowledge sources
- Document status tracking
- Search and filter functionality

#### activity-logs.tsx
- Chronological activity display
- User action logging
- Tool execution tracking
- Error and success status indicators
- User-specific filtering
- Export functionality

### Hooks

#### useAuth
```typescript
const { user, login, signup, logout, isAuthenticated, userRole } = useAuth();
```

#### useChat
```typescript
const { messages, sendMessage, clearHistory, conversationId } = useChat();
```

#### useGitHubTools
```typescript
const { createIssue, createPR, createMilestone, createDeployment } = useGitHubTools();
```

#### useKnowledgeBase
```typescript
const { uploadDocument, getSources, deleteSource, searchKnowledge } = useKnowledgeBase();
```

## Data Flow

### User Authentication
1. User submits login/signup form
2. Form validation (client-side)
3. API request to backend
4. Backend validates credentials, generates JWT
5. Token stored in localStorage and AuthContext
6. User redirected to dashboard

### Chat Interaction
1. User enters question in chat input
2. Message sent to backend
3. Backend processes query against knowledge base
4. LLM generates response
5. Response displayed in chat
6. Conversation persisted to database

### GitHub Action Execution
1. User fills GitHub tool form
2. Form validation
3. Permission check via useAuth hook
4. Confirmation dialog shown
5. User confirms action
6. API call to execute tool
7. Status feedback displayed
8. Action logged in activity trail

## Type Definitions

### User
```typescript
interface User {
  id: string;
  name: string;
  email: string;
  role: 'Admin' | 'User' | 'Manager';
  createdAt: Date;
}
```

### Message
```typescript
interface Message {
  id: string;
  conversationId: string;
  userId: string;
  content: string;
  timestamp: Date;
  type: 'user' | 'assistant';
}
```

### KnowledgeSource
```typescript
interface KnowledgeSource {
  id: string;
  title: string;
  type: 'PDF' | 'DOC' | 'CSV' | 'URL';
  status: 'pending' | 'processed' | 'failed';
  createdAt: Date;
  uploadedBy: string;
}
```

## Styling

The project uses Tailwind CSS v4 with shadcn/ui components.

- Global styles in `styles/globals.css`
- Component-specific styles in `styles/components.css`
- Utility classes throughout components
- Dark mode support via Tailwind

## Environment Variables

Required in `.env` file:

```
VITE_API_URL=your_api_endpoint
VITE_GITHUB_TOKEN=your_github_token
VITE_DATABASE_URL=your_database_url
VITE_JWT_SECRET=your_jwt_secret
```

## Building from Creao

This project was originally built using Creao AI Platform. To update the code:

1. Access the Creao project: [Creao Project Link](https://app.creao.ai/share?app=xcrWFe1x)
2. Export code from the Code section in Dashboard
3. Copy component files to respective directories
4. Update imports and paths as needed
5. Run `npm install && npm run dev` to test

## Testing

```bash
# Type checking
npm run check

# Linting
npm run lint
npm run lint:fix

# Development
npm run dev

# Production build
npm run build
```

## Key Dependencies

- **React 19**: UI framework
- **TypeScript**: Type safety
- **TanStack Router**: File-based routing
- **TanStack Query**: Server state management
- **Tailwind CSS**: Styling
- **shadcn/ui**: UI components
- **Axios**: HTTP client
- **Zustand**: State management

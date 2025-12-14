# Knowledge-Based Chatbot with GitHub Integration

A comprehensive knowledge-powered Q&A and action bot built with React, TypeScript, and integrated GitHub tools for user authentication, document management, and automated actions.

## 🎯 Features

### User Authentication & Authorization
- User registration and login with encrypted credentials (bcrypt)
- Role-based access control (Admin/User/Manager)
- Session management using JWT tokens
- Persistent authentication context

### Role-Based Dashboard
- Personalized dashboard based on user role
- User profile display with role badge
- Navigation between Chat, GitHub Actions, Knowledge Sources, and Activity Logs
- Quick stats sidebar with activity overview

### Knowledge Source Management
- Admin-only interface to upload documents (PDF, DOC, CSV, Excel, URLs)
- Document listing with status indicators
- Full CRUD operations for knowledge sources
- Content storage in persistent database
- Document chunking and embedding for RAG (Retrieval Augmented Generation)

### Conversational Q&A Interface
- Real-time chat interface with message history
- User and assistant message differentiation
- Conversation persistence in database
- Context-aware responses
- Auto-scroll to latest messages

### GitHub Action Execution
Integrated GitHub tools for automated actions:
- Create Issues
- Create Pull Requests
- Create Milestones
- Create Deployments

Features:
- Tabbed interface for each tool type
- Form validation and confirmation dialogs
- Real-time success/error feedback
- Permission-based execution

### Activity Logging & Audit Trail
- Complete logging of all user actions
- Tool execution tracking (success/failed)
- Chronological activity display
- User-specific log filtering

## 🏗️ Architecture

### Frontend Stack
- **Framework**: React 19 with TypeScript
- **Routing**: TanStack Router with file-based routing
- **UI Components**: shadcn/ui with Tailwind CSS v4
- **State Management**: TanStack Query + React Context
- **Type Safety**: Auto-generated TypeScript ORM

### Backend Integration
- MCP (Model Context Protocol) hooks for GitHub tools
- Production-ready React hooks for external integrations
- Role-based permission enforcement

## 📂 Project Structure

```
src/
├── lib/
│   └── auth-context.tsx          # Authentication context and hooks
├── components/
│   ├── auth/
│   │   ├── login-form.tsx        # Login interface
│   │   └── register-form.tsx     # Registration interface
│   └── dashboard/
│       ├── dashboard.tsx          # Main dashboard layout
│       ├── chat-interface.tsx     # Q&A chat component
│       ├── github-actions.tsx     # GitHub tools interface
│       ├── knowledge-sources.tsx  # Document management
│       └── activity-logs.tsx      # Audit trail viewer
├── routes/
│   ├── index.tsx                 # Main route with auth flow
│   └── __root.tsx                # Root layout with AuthProvider
└── index.html                     # HTML entry point
```

## 🗄️ Data Models

### Core Models
1. **Users** - User accounts with roles and credentials
2. **KnowledgeSources** - Document metadata and status
3. **Conversations** - Chat session records
4. **Messages** - Individual messages with content and metadata
5. **ToolPermissions** - Role-based tool access configuration
6. **ActivityLogs** - Audit trail of all actions

## 🔐 Security Features

- JWT / OAuth token-based authentication
- Encrypted password storage (bcrypt)
- Role-based authorization
- Tool-level permission checks
- Action confirmation dialogs
- Session timeout management
- Audit trail for compliance

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/Thamizh-02/Knowledge-Based-Chatbot.git
cd Knowledge-Based-Chatbot

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Run type checking
npm run check:safe
```

## 📋 Environment Variables

Create a `.env` file with the following:

```
VITE_API_URL=your_api_url
VITE_GITHUB_TOKEN=your_github_token
VITE_DATABASE_URL=your_database_url
```

## 🧪 Testing

```bash
# Run type checking
npm run check

# Run linting
npm run lint

# Run tests (if configured)
npm test
```

## 🎓 Usage Flows

### User Registration & Login
1. User navigates to app
2. Selects Sign Up or Login
3. For new users: Enter name, email, password, and role
4. System authenticates and generates JWT token
5. User redirected to personalized dashboard

### Asking Questions
1. User enters question in chat interface
2. System detects intent (Q&A vs Action)
3. Knowledge retriever fetches relevant documents
4. LLM generates contextual response
5. Answer displayed with sources

### Executing Actions
1. User requests action (e.g., "Create a GitHub issue")
2. System validates user permissions
3. Shows confirmation dialog with details
4. User confirms action
5. Tool executes and returns status
6. Action logged in activity trail

## 🔗 API Integrations

### GitHub MCP Tools
- Issue creation
- Pull request creation
- Milestone creation
- Deployment creation

### Data Layer
- Full CRUD operations via auto-generated ORM
- Type-safe database interactions
- Relationship management

## 📊 Monitoring & Logging

- User action logging
- Tool execution tracking
- Error logging and debugging
- Knowledge usage analytics
- Activity audit trail

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write/update tests
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Contact

For questions or support, please open an issue on the GitHub repository.

## 🙏 Acknowledgments

- Built with Creao AI Platform
- React and TypeScript communities
- shadcn/ui component library
- TanStack ecosystem

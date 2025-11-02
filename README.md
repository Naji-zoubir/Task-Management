# 📝 Todo List Application

A comprehensive, feature-rich todo list application built with modern web technologies, demonstrating full-stack development capabilities with CRUD operations, task prioritization, and due date management.

## ✨ Features

### 🎯 Core Functionality
- **✅ Complete CRUD Operations** - Create, read, update, and delete tasks
- **🎯 Task Prioritization** - Four priority levels: Low, Medium, High, Urgent
- **📅 Due Date Management** - Set and track task deadlines with calendar picker
- **✏️ In-line Editing** - Edit tasks directly in the interface
- **🗑️ Quick Delete** - Remove tasks with confirmation
- **☑️ Task Completion** - Mark tasks as complete with visual feedback

### 🎨 User Interface
- **📱 Responsive Design** - Works seamlessly on mobile and desktop
- **🌈 Modern UI** - Built with shadcn/ui components and Tailwind CSS
- **🎯 Priority Badges** - Color-coded priority indicators
- **📊 Smart Filtering** - Filter by All, Active, or Completed tasks
- **🔄 Advanced Sorting** - Sort by priority, due date, or creation time
- **✨ Smooth Animations** - Polished transitions and micro-interactions

### 🗄️ Backend & Database
- **🗄️ SQLite Database** - Local data persistence with Prisma ORM
- **🚀 RESTful API** - Clean API design with proper error handling
- **🔒 Type Safety** - End-to-end TypeScript with Prisma schemas
- **⚡ Performance** - Optimized queries and efficient data handling

## 🛠️ Technology Stack

This application showcases modern web development with:

### 🎯 Core Framework
- **⚡ Next.js 15** - React framework with App Router
- **📘 TypeScript 5** - Type-safe development
- **🎨 Tailwind CSS 4** - Utility-first styling
- **🧩 shadcn/ui** - High-quality component library

### 🗄️ Backend & Database
- **🗄️ Prisma ORM** - Type-safe database operations
- **💾 SQLite** - Local file-based database
- **🚀 Next.js API Routes** - Serverless API endpoints

### 🎨 UI & UX
- **🎯 Lucide Icons** - Beautiful icon set
- **📅 Date-fns** - Date manipulation and formatting
- **🔔 Toast Notifications** - User feedback system
- **📱 Responsive Design** - Mobile-first approach

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Set up the database
npm run db:push

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

Open [http://localhost:3000](http://localhost:3000) to see your todo list application running.

## 📁 Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── api/               # API routes
│   │   └── tasks/         # Task CRUD endpoints
│   ├── page.tsx           # Main todo list page
│   └── layout.tsx         # Root layout
├── components/            # Reusable React components
│   └── ui/               # shadcn/ui components
├── hooks/                # Custom React hooks
├── lib/                  # Utility functions and configurations
│   ├── db.ts            # Prisma database client
│   └── utils.ts         # Helper functions
└── prisma/               # Database schema and migrations
    └── schema.prisma     # Task model definition
```

## 🎯 API Endpoints

### Tasks API
- `GET /api/tasks` - Fetch all tasks
- `POST /api/tasks` - Create a new task
- `GET /api/tasks/[id]` - Fetch a specific task
- `PUT /api/tasks/[id]` - Update a task
- `DELETE /api/tasks/[id]` - Delete a task

### Task Schema
```typescript
interface Task {
  id: string
  title: string
  description?: string
  completed: boolean
  priority: 'LOW' | 'MEDIUM' | 'HIGH' | 'URGENT'
  dueDate?: string
  createdAt: string
  updatedAt: string
}
```

## 🎨 Features in Detail

### Priority System
- **🟢 Low** - Non-urgent tasks that can be done anytime
- **🟡 Medium** - Standard priority for regular tasks
- **🟠 High** - Important tasks that should be done soon
- **🔴 Urgent** - Critical tasks requiring immediate attention

### Filtering & Sorting
- **Filter by Status**: All tasks, Active only, or Completed only
- **Sort by Priority**: Urgent tasks appear first
- **Sort by Due Date**: Upcoming deadlines appear first
- **Sort by Creation**: Newest tasks appear first

### User Experience
- **Toast Notifications**: Feedback for all actions
- **Loading States**: Smooth loading indicators
- **Empty States**: Helpful messages when no tasks exist
- **Responsive Design**: Works on all device sizes
- **Keyboard Accessible**: Full keyboard navigation support

## 🚀 Deployment

This application is ready for deployment to various platforms:

### Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Netlify
```bash
# Build the application
npm run build

# Deploy the .next folder to Netlify
```

### Railway/Heroku
```bash
# Set environment variables
# DATABASE_URL=your_database_url

# Deploy
railway deploy
# or
heroku create
git push heroku main
```

## 🤖 Powered by Z.ai

This application was built with [Z.ai](https://chat.z.ai) - your AI assistant for:

- **💻 Code Generation** - Generate components, pages, and features instantly
- **🎨 UI Development** - Create beautiful interfaces with AI assistance  
- **🔧 Bug Fixing** - Identify and resolve issues with intelligent suggestions
- **📝 Documentation** - Auto-generate comprehensive documentation
- **🚀 Optimization** - Performance improvements and best practices

Ready to build something amazing? Start chatting with Z.ai at [chat.z.ai](https://chat.z.ai) and experience the future of AI-powered development!

---

Built with ❤️ for the developer community. Supercharged by [Z.ai](https://chat.z.ai) 🚀

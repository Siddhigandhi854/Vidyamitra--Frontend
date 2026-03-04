# VidyāMitra Frontend

React frontend for the VidyāMitra Intelligent Career Agent.

## 🚀 Features

- Modern React UI with TypeScript
- User authentication and registration
- Resume upload and analysis
- Personalized training plans with role selection
- Mock interview sessions with voice capture
- 10-question quiz system
- Progress tracking
- Responsive design

## 📋 Prerequisites

- Node.js 18+
- npm or yarn

## 🛠️ Installation

```bash
# Install dependencies
npm install

# or with yarn
yarn install
```

## 🔧 Environment Variables

Create a `.env` file in the `web` directory:

```env
VITE_API_BASE_URL=https://vidyamitra-backend.onrender.com
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## 🚀 Development

```bash
# Start development server
npm run dev

# or with yarn
yarn dev
```

Visit `http://localhost:5173` to view the application.

## 📦 Build

```bash
# Build for production
npm run build

# Preview production build
npm run preview

# or with yarn
yarn build
yarn preview
```

## 📚 Tech Stack

- **Framework**: React 18
- **Language**: TypeScript
- **Build Tool**: Vite
- **Routing**: React Router
- **HTTP Client**: Axios
- **UI Components**: Custom components with TailwindCSS
- **Icons**: Lucide React
- **Authentication**: JWT tokens

## 🎨 Features Overview

### **Authentication**
- User registration and login
- JWT token management
- Automatic token refresh

### **Resume Analysis**
- PDF/DOCX file upload
- AI-powered analysis with Gemini
- Skills extraction and recommendations

### **Training Planner**
- Role selection from 11+ career paths
- Custom role input option
- Personalized learning modules
- Duration tracking in weeks

### **Mock Interview**
- AI-generated interview questions
- Voice capture (Chrome/Edge)
- Manual typing fallback
- Performance feedback

### **Quiz System**
- 3 domains: Software Engineering, Data Science, Product Management
- 3 difficulty levels
- Exactly 10 questions per quiz
- Instant scoring and feedback

### **Progress Tracking**
- Skill assessment results
- Learning progress
- Performance analytics

## 🌐 Deployment

### Render Deployment

1. Connect this repository to Render
2. Create a new Web Service
3. Environment: Node
4. Root Directory: `web`
5. Build Command: `npm install && npm run build`
6. Start Command: `npm run start`
7. Add environment variables

### Environment Variables for Render

```
VITE_API_BASE_URL=https://vidyamitra-backend.onrender.com
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## 🐳 Docker Support

```bash
# Build image
docker build -t vidyamitra-frontend .

# Run container
docker run -p 3000:80 vidyamitra-frontend
```

## 📝 License

MIT License

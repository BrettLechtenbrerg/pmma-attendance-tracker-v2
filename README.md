# PMMA Attendance Tracker V2

A comprehensive attendance tracking system for Pacific Martial Arts Academy built with Next.js, TypeScript, and Supabase.

## Features

- **User Management**: Role-based access control (Owner, Manager, Instructor, Parent)
- **Student Management**: Complete student profiles with QR codes
- **Attendance Tracking**: QR code-based check-ins
- **Dashboard**: Real-time analytics and insights
- **Admin Interface**: User creation and management for administrators
- **One-Time Setup**: Automatic setup process for first deployment

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **QR Codes**: @zxing/library
- **Icons**: Lucide React

## Quick Start

### 1. Clone and Install
```bash
git clone <your-repo>
cd pmma-attendance-tracker-v2
npm install
```

### 2. Environment Setup
Create `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. Database Setup
1. Run the provided `database_complete_setup.sql` in your Supabase SQL editor
2. This will create all tables, policies, and sample data

### 4. Start Development
```bash
npm run dev
```

### 5. First Time Setup
- Visit your app - you'll be redirected to `/setup`
- Create your first admin account
- Start managing users and students!

## Database Schema

### Core Tables
- **users**: User accounts with role-based access
- **students**: Student profiles and information
- **classes**: Class schedules and details
- **attendance**: Check-in records
- **parents**: Parent user relationships
- **parent_students**: Parent-child relationships

### User Roles
- **Owner**: Full system access
- **Manager**: User and student management
- **Instructor**: Student and attendance management
- **Parent**: View own children's information

## Key Pages

- `/setup` - One-time admin setup (auto-redirects if no users exist)
- `/login` - User authentication
- `/dashboard` - Main dashboard with stats
- `/admin/users` - User management (Owners/Managers only)
- `/students` - Student management
- `/scanner` - QR code attendance scanning

## Security Features

- Row Level Security (RLS) policies
- Role-based access control
- Content Security Policy headers
- Input validation with Zod

## Development

### Scripts
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run typecheck    # TypeScript type checking
npm run test         # Run unit tests
```

### Project Structure
```
src/
├── app/             # Next.js app directory
├── components/      # React components
├── lib/            # Utility functions
├── types/          # TypeScript definitions
└── utils/          # Helper utilities
```

## Deployment

1. **Supabase Setup**:
   - Create a new Supabase project
   - Run the database setup script
   - Configure CORS origins with your domain

2. **Vercel Deployment**:
   - Connect your repository to Vercel
   - Add environment variables
   - Deploy automatically on push

3. **Environment Variables**:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```

## License

Private - Pacific Martial Arts Academy

## Support

For technical issues or questions, contact the development team.
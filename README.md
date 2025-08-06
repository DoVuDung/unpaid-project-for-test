# Unpaid Test Task - Lovable + Supabase

A simple web interface demonstrating authentication with Supabase and a minimal admin dashboard.

## Features

- ✅ Login page with email + password authentication
- ✅ Admin interface showing success message
- ✅ Supabase authentication integration
- ✅ Responsive design with Tailwind CSS
- ✅ TypeScript support

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Supabase

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to Settings > API to get your project URL and anon key
3. Create a `.env.local` file in the root directory with:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

### 3. Create Test User

In your Supabase dashboard:
1. Go to Authentication > Users
2. Click "Add User"
3. Create a user with:
   - **Email**: `test@example.com`
   - **Password**: `testpassword123`

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## Test Credentials

- **Email**: `test@example.com`
- **Password**: `testpassword123`

## Deployment

This project can be deployed to Vercel, Netlify, or any other hosting platform that supports Next.js.

## Project Structure

```
src/
├── app/
│   ├── layout.tsx          # Root layout with AuthProvider
│   └── page.tsx            # Main page with auth logic
├── components/
│   ├── LoginForm.tsx       # Login form component
│   └── AdminInterface.tsx  # Admin dashboard component
├── contexts/
│   └── AuthContext.tsx     # Authentication context
└── lib/
    └── supabase.ts         # Supabase client configuration
```

## Success Message

When logged in, the admin interface displays:
> "I know how to use Lovable efficiently for website creation, this test project doesn't scare me."

# Smart Bookmark App

A simple bookmark manager built using Next.js (App Router), Supabase, and Tailwind CSS.  
Users can log in with Google, add private bookmarks, view them in real-time, and delete them.

## Live Demo
🔗 https://smart-bookmark-app.vercel.app/

## GitHub Repository
🔗 https://github.com/Payalingle/smart-bookmark-app

---

## Features

1. **Google OAuth Authentication**  
   Users can sign up and log in using Google only (no email/password).

2. **Add Bookmarks**  
   Logged-in users can add bookmarks with a URL and title.

3. **Private Bookmarks**  
   Each user can only see their own bookmarks.  
   (User A cannot access User B’s bookmarks)

4. **Real-time Updates**  
   Bookmark list updates instantly without refreshing the page.  
   If two tabs are open, changes in one tab appear in the other automatically.

5. **Delete Bookmarks**  
   Users can delete only their own bookmarks.

6. **Deployed on Vercel**  
   The application is live and accessible via the Vercel deployment link.

---

## Tech Stack

- **Frontend:** Next.js (App Router)
- **Backend & Database:** Supabase (Auth, PostgreSQL, Realtime)
- **Styling:** Tailwind CSS
- **Deployment:** Vercel

---

## How It Works

1. User opens the app and logs in using Google OAuth.
2. After login, the user can add bookmarks (URL + title).
3. Bookmarks are stored in Supabase database with the user ID.
4. Row-Level Security (RLS) ensures users only access their own bookmarks.
5. Supabase Realtime subscriptions update the UI instantly across multiple tabs.

---

## Problems Faced & Solutions

### 1. Google OAuth Redirect Issues
**Problem:** After deployment, login was not working correctly due to redirect URL mismatch.  
**Solution:** Added the Vercel deployment URL to Supabase Authentication → URL Configuration.

### 2. Environment Variables Missing on Deployment
**Problem:** App was not connecting to Supabase after deployment.  
**Solution:** Added `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in Vercel environment variables.

### 3. Real-time Updates Not Reflecting
**Problem:** Bookmark list was not updating across multiple tabs.  
**Solution:** Implemented Supabase Realtime subscriptions to listen for insert and delete events.

### 4. Data Privacy Between Users
**Problem:** Needed to ensure users cannot see each other’s bookmarks.  
**Solution:** Enabled Supabase Row-Level Security (RLS) and added policies to restrict data access based on `user_id`.

---

## Setup Instructions (Local Development)

1. Clone the repository:
   ```bash
   git clone https://github.com/Payalingle/smart-bookmark-app.git
   cd smart-bookmark-app
Install dependencies:

2. npm install
   Create a .env.local file and add:
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

3. Run the development server:
   npm run dev
   

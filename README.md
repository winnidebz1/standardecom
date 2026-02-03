# StandardStore E-commerce Platform

A modern, full-featured e-commerce platform built with Next.js 15 and Supabase.

## 🚀 Features

- ✅ Full e-commerce functionality (Products, Cart, Checkout, Orders)
- ✅ Admin Dashboard (Product/Category/CMS Management)
- ✅ Supabase Backend (PostgreSQL + Authentication + Storage)
- ✅ Dynamic CMS System
- ✅ Customer Reviews & Ratings
- ✅ Loyalty Points Program
- ✅ Support Ticket System
- ✅ Blog/Content Management
- ✅ Responsive Design

## 📋 Prerequisites

- Node.js 18+ and npm
- Supabase account

## 🛠️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/winnidebz1/standardecom.git
   cd standardecom
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   
   Create a `.env.local` file in the root directory:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
   ```

   Get these values from your [Supabase Dashboard](https://supabase.com/dashboard) → Project Settings → API

4. **Run database migrations:**
   
   Go to your Supabase Dashboard → SQL Editor and run the migration files in order:
   - `supabase/migrations/20260202000001_consolidated_schema.sql`
   - `supabase/migrations/20260202000002_consolidated_logic.sql`

5. **Start the development server:**
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000)

## 🌐 Deployment

### Deploy to Vercel

1. **Push your code to GitHub** (already done!)

2. **Import to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your `winnidebz1/standardecom` repository

3. **Add Environment Variables in Vercel:**
   
   In your Vercel project settings → Environment Variables, add:
   ```
   NEXT_PUBLIC_SUPABASE_URL = your-supabase-project-url
   NEXT_PUBLIC_SUPABASE_ANON_KEY = your-supabase-anon-key
   ```

4. **Deploy!** Vercel will automatically build and deploy your app.

### Important: Environment Variables Required

The build will fail without these environment variables:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Make sure to add them in your deployment platform's settings before building.

## 🔐 Admin Access

- **Admin Login:** `/admin/login`
- **Admin Dashboard:** `/admin`

Default: Any authenticated user can access admin in demo mode. 
For production, update RLS policies to restrict to admin role.

## 📁 Project Structure

```
├── app/                    # Next.js 15 App Router
│   ├── (store)/           # Public storefront pages
│   └── admin/             # Admin dashboard pages
├── components/            # Reusable React components
├── context/              # React Context providers
├── lib/                  # Utilities and Supabase client
├── supabase/             # Database migrations and schema
│   ├── migrations/       # SQL migration files
│   └── consolidated_schema.sql
└── public/              # Static assets
```

## 📊 Database Schema

See `supabase/README.md` for complete database documentation.

**Core Tables:**
- Users & Profiles
- Products & Categories
- Orders & Cart
- Reviews & Ratings
- CMS Content & Banners
- Support Tickets
- Blog Posts
- And more...

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Support

For issues and questions:
- Open an issue on GitHub
- Check the documentation in `/supabase/README.md`

## 🔗 Links

- **Repository:** https://github.com/winnidebz1/standardecom
- **Supabase:** https://supabase.com
- **Next.js:** https://nextjs.org

---

Built with ❤️ using Next.js 15 and Supabase

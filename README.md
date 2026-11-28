# NAVJEEV — AI-Powered Household Reuse & Resale Marketplace

**Tagline:** *Har Cheez Ko Ek Nayi Zindagi.*  
**Secondary Brand Line:** *Your Home. Its Next Home.*

Project built for **Digital Data & AI Literacy**  
- **Team Lead:** Akshat Arvind  
- **Team Members:** Labhansh Soni, Pratik Mehta  

---

## Key Features Implemented

- **Brand & Design System**: Exact NAVJEEV Forest Green (`#064E35`), Deep Green (`#003D2B`), Brand Green (`#15803D`), Bright Green (`#22C55E`), Lime (`#A3E635`), Soft Lime (`#D9F99D`) palette with Framer Motion animations and `prefers-reduced-motion` support.
- **Authentication & Role Access**: Real `scrypt` password hashing, HTTP-only HMAC-signed session cookies, Buyer / Seller / Admin roles, password reset code flow, and profile editing (`/auth/login`, `/auth/signup`, `/auth/reset-password`, `/profile`).
- **Gemini AI Modules (Server-Side)**:
  - `POST /api/ai/identify` — Gemini Vision Product Identifier
  - `POST /api/ai/estimate-price` — AI Smart Price Estimator (with advisory disclaimer)
  - `POST /api/ai/generate-description` — AI Title & Description Generator
  - `POST /api/ai/chat` — Streaming NAVJEEV AI Assistant Chatbot
  - `GET /api/recommendations` — Real search history, wishlist & viewed-category recommendations
- **Marketplace, Seller & Admin Workflows**:
  - Buyer discovery (`/explore`), product details with zoom & audit log (`/products/[id]`), wishlist (`/wishlist`), cart & demo checkout (`/cart`), 7-step delivery tracking & academic logistics simulation (`/orders`, `/orders/[id]`).
  - Seller Studio (`/sell`) with multi-image upload (`/api/upload`) & Seller Dashboard (`/dashboard/seller`).
  - Admin Console (`/dashboard/admin`) with live Recharts analytics, listing verification queue (`verification_records`), user management, and configurable category commissions (5–15%) & delivery charges.

---

## Setup & Environment Variables

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env.local` and configure:
   - `GEMINI_API_KEY`: Required for live Gemini Vision identification, price estimation, description generation, and AI Assistant responses.
   - `AUTH_SECRET`: Secret string for signing session cookies.
   - Optional Supabase (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`): Apply `supabase/schema.sql` in your Supabase SQL Editor and create a public storage bucket named `product-images`. Out of the box, NAVJEEV runs immediately on built-in `node:sqlite` (`data/navjeev.db`) and local upload storage (`public/uploads/`).
3. Start development or production server:
   ```bash
   npm run dev
   ```

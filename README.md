# FreshServe Connect - Core Infrastructure

**FreshServe Connect Core** is a clean, user-authentication-free Next.js foundation ready for building core features.

## ✨ Features

### 🎨 Modern UI/UX Foundation
- Built with Radix UI components
- Tailwind CSS for responsive design
- Dark/Light theme support
- Mobile-first responsive design
- Smooth animations with Framer Motion

## 🚀 Tech Stack

### Frontend
- **Next.js 15.2.4** - React framework with App Router
- **React 19** - Latest React with concurrent features
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives

### UI Components & Libraries
- **Lucide React** - Beautiful icons
- **Recharts** - Data visualization
- **Framer Motion** - Smooth animations
- **React Hook Form** - Form management
- **Zod** - Schema validation
- **Sonner** - Toast notifications

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixes

## 📁 Project Structure

```
freshserve-connect/
├── app/                          # Next.js App Router (ready for features)
├── components/                   # Reusable UI components
├── public/                       # Static assets
├── tailwind.config.ts            # Tailwind configuration
├── tsconfig.json                 # TypeScript configuration
└── package.json                  # Dependencies
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js 18+ 
- npm, yarn, or pnpm

### 1. Clone the Repository
```bash
git clone <repository-url>
cd freshserve-connect
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
# or
pnpm install
```

### 3. Run Development Server
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📜 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## 🎨 Theming

The application supports both light and dark themes:
- Automatic system theme detection
- Manual theme switching
- Persistent theme preferences
- Tailwind CSS custom color schemes

## 📱 Responsive Design

Built mobile-first with breakpoints:
- `sm`: 640px and up
- `md`: 768px and up  
- `lg`: 1024px and up
- `xl`: 1280px and up

## 🚀 Deployment

### Vercel (Recommended)
1. Push code to GitHub/GitLab/Bitbucket
2. Connect repository to Vercel
3. Deploy automatically

### Other Platforms
The app can be deployed to any platform supporting Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 📄 License

This project is licensed under the MIT License.

---

**FreshServe Connect Core** - A clean foundation for building features.

# 🦷 Dental Website - ToothBebe

A modern, secure dental practice website built with React, TypeScript, and Tailwind CSS. Features appointment booking, patient portal, and comprehensive security measures.

## ✨ Features

- 🔒 **Enterprise Security** - XSS protection, rate limiting, input validation
- 📅 **Appointment Booking** - Secure online scheduling system
- 👥 **Patient Portal** - Secure patient authentication and dashboard
- 🔐 **Admin Dashboard** - Practice management interface
- 📱 **Responsive Design** - Mobile-first approach with Tailwind CSS
- ⚡ **Performance** - Built with Vite for fast development and builds
- 🎨 **Modern UI** - shadcn/ui components with beautiful design

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Supabase account (for backend)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/dental-website.git
cd dental-website
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Setup**
```bash
cp .env.example .env.local
# Edit .env.local with your Supabase credentials
```

4. **Start development server**
```bash
npm run dev
```

5. **Open browser**
Visit `http://localhost:5173`

## 🔧 Configuration

### Environment Variables
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Git Hooks Setup
```bash
chmod +x git-hooks/setup-hooks.sh
./git-hooks/setup-hooks.sh
```

## 📦 Build & Deploy

### Build for Production
```bash
npm run build
```

### Deploy to Netlify
- Build command: `npm run build`
- Publish directory: `dist`

### Deploy to Vercel
- Framework: Vite
- Build command: `npm run build`
- Output directory: `dist`

## 🛠️ Development

### Available Scripts
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint issues
npm run format       # Format code with Prettier
npm run type-check   # TypeScript type checking
```

### Code Quality
- **ESLint** - Linting with React/TypeScript rules
- **Prettier** - Code formatting with Tailwind CSS sorting
- **TypeScript** - Type safety and IntelliSense
- **Git Hooks** - Pre-commit quality checks

## 🔐 Security Features

- Input validation and sanitization
- XSS protection with DOMPurify
- Rate limiting for authentication
- Secure session management
- CSRF protection
- Security headers (CSP, X-Frame-Options)

## 📁 Project Structure

```
src/
├── components/          # React components
├── pages/              # Page components
├── lib/                # Utilities and configurations
├── hooks/              # Custom React hooks
├── contexts/           # React contexts
└── styles/             # CSS and styling

public/                 # Static assets
git-hooks/             # Git hooks for code quality
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -m 'feat: add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit pull request

## 📄 License

This project is private and proprietary.

## 📞 Support

For support, email support@toothbebe.com

---

Built with ❤️ for modern dental practices
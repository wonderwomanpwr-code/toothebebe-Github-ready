# GitHub Export Guide

## 🚀 Quick Export to GitHub

### 1. Create GitHub Repository
1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon → **"New repository"**
3. Repository name: `dental-website` or `toothbebe-website`
4. Description: `Modern dental practice website with appointment booking and security features`
5. Choose **Public** or **Private**
6. **DO NOT** check "Add README" (we already have one)
7. Click **"Create repository"**

### 2. Export Your Code
```bash
# Initialize git repository (if not already done)
git init

# Add all files
git add .

# Create initial commit
git commit -m "feat: initial commit with secure dental website"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

### 3. Setup Git Hooks (Recommended)
```bash
# Install professional git hooks
chmod +x git-hooks/setup-hooks.sh
./git-hooks/setup-hooks.sh
```

## 📋 Repository Features

✅ **Complete React/TypeScript Application**
✅ **Security Features** - XSS protection, rate limiting, input validation
✅ **Professional Git Hooks** - Pre-commit, commit-msg, pre-push
✅ **Code Quality Tools** - ESLint, Prettier, TypeScript
✅ **Deployment Ready** - Netlify, Vercel configurations
✅ **Documentation** - README, deployment guides
✅ **CI/CD Ready** - Build scripts and configurations

## 🔧 Environment Setup

### Required Environment Variables
Create `.env.local` file:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Package Installation
```bash
npm install
npm run dev
```

## 🌐 Deployment Options

### Netlify (Recommended)
- Build command: `npm run build`
- Publish directory: `dist`
- Auto-deploy from GitHub

### Vercel
- Framework: Vite
- Build command: `npm run build`
- Output directory: `dist`

## 📝 Commit Guidelines

Use conventional commits:
```bash
git commit -m "feat: add new feature"
git commit -m "fix: resolve bug"
git commit -m "docs: update documentation"
git commit -m "style: format code"
```

Your dental website is now GitHub-ready! 🎉
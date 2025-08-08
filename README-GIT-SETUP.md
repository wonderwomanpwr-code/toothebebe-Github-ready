# Git Repository Setup Guide

## Initialize Git Repository

```bash
# Initialize git repository
git init

# Add all files to staging
git add .

# Create initial commit
git commit -m "Initial commit: Dental website with appointment booking"

# Add remote repository (replace with your GitHub repo URL)
git remote add origin https://github.com/yourusername/dental-website.git

# Push to GitHub
git push -u origin main
```

## Create GitHub Repository

1. Go to [GitHub.com](https://github.com)
2. Click "New Repository"
3. Name: `dental-website` or `toothbebe-website`
4. Description: "Modern dental practice website with appointment booking"
5. Keep it Public or Private
6. Don't initialize with README (we have one)
7. Click "Create Repository"

## Deployment Setup

### Netlify
```bash
# Build command: npm run build
# Publish directory: dist
# Custom domain: toothbebe.com
```

### Vercel
```bash
# Framework: Vite
# Build command: npm run build
# Output directory: dist
```

## Git Workflow

```bash
# Daily workflow
git add .
git commit -m "Description of changes"
git push

# Create feature branch
git checkout -b feature/new-feature
git push -u origin feature/new-feature
```

## 🪝 Git Hooks Setup

Git hooks automatically run scripts at specific Git events to maintain code quality.

### Install Git Hooks
```bash
# Make setup script executable and run it
chmod +x git-hooks/setup-hooks.sh
./git-hooks/setup-hooks.sh
```

### Available Hooks

**Pre-commit Hook** (runs before each commit):
- TypeScript type checking
- ESLint linting (if configured)
- Prettier formatting check (if configured)
- Prevents console.log statements in production code

**Commit Message Hook** (validates commit messages):
- Enforces conventional commit format
- Examples: `feat: add booking form`, `fix: calendar bug`

**Pre-push Hook** (runs before pushing):
- Full project build
- Test suite execution (if available)
- TODO comment detection

### Bypass Hooks (Emergency Only)
```bash
# Skip pre-commit hook
git commit --no-verify -m "emergency fix"

# Skip pre-push hook
git push --no-verify
```

### Code Quality Scripts
Your `package.json` now includes these scripts:
```json
{
  "scripts": {
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "lint:fix": "eslint . --ext ts,tsx --fix",
    "format": "prettier --write \"src/**/*.{ts,tsx,js,jsx,json,css,md}\"",
    "format:check": "prettier --check \"src/**/*.{ts,tsx,js,jsx,json,css,md}\"",
    "type-check": "tsc --noEmit"
  }
}
```

## 🎨 Code Formatting & Linting

### ESLint Configuration
- Enhanced rules for React/TypeScript
- Warns about unused variables and console.log
- Enforces modern JavaScript practices
- Integrates with React hooks

### Prettier Configuration
- Consistent code formatting
- Tailwind CSS class sorting
- Single quotes, semicolons
- 80 character line width

### VS Code Integration
- Auto-format on save
- ESLint error highlighting
- Tailwind CSS IntelliSense
- Import organization

### Manual Commands
```bash
# Check and fix linting issues
npm run lint
npm run lint:fix

# Format code
npm run format
npm run format:check

# Type checking
npm run type-check
```

## 🚀 Best Practices

1. **Always run hooks** - Don't bypass unless absolutely necessary
2. **Use conventional commits** - `feat:`, `fix:`, `docs:`, etc.
3. **Format before committing** - Hooks will check this
4. **Fix TypeScript errors** - Build won't succeed otherwise
5. **Test locally** - Ensure everything works before pushing

Your dental website now has professional-grade code quality automation!
# How to Deploy Your Dental Clinic Website to Your Domain

## Overview
This is a React application built with Vite. Here are the steps to deploy it to your domain:

## Step 1: Build the Application

1. Install dependencies:
```bash
npm install
```

2. Build for production:
```bash
npm run build
```

This creates a `dist` folder with optimized files.

## Step 2: Choose a Hosting Provider

### Option A: Static Hosting (Recommended)
- **Netlify**: Drag & drop the `dist` folder
- **Vercel**: Connect your GitHub repo or upload `dist`
- **GitHub Pages**: Push to GitHub and enable Pages
- **Cloudflare Pages**: Connect repo or upload files

### Option B: Traditional Web Hosting
- Upload contents of `dist` folder to your domain's public_html directory via FTP/cPanel

## Step 3: Configure Your Domain

### For Static Hosts:
1. Add your custom domain in hosting dashboard
2. Update DNS records to point to hosting provider
3. Enable HTTPS (usually automatic)

### For Traditional Hosting:
1. Upload `dist` contents to your web root
2. Ensure your domain points to your hosting server

## Step 4: Environment Variables

If using Supabase features:
1. Set environment variables in your hosting dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

## Step 5: Test Your Site

1. Visit your domain
2. Test all functionality
3. Check mobile responsiveness

## Quick Deploy Commands

```bash
# Build the site
npm run build

# Preview locally before deploying
npm run preview
```

## Troubleshooting

- **404 errors**: Add a `_redirects` file for SPA routing
- **Blank page**: Check browser console for errors
- **Supabase issues**: Verify environment variables

Your site will be live at your domain once deployed!
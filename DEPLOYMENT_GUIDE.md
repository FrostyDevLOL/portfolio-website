# Deployment Guide for Next.js Portfolio Website

## Prerequisites
- A GitHub account
- A Vercel account (you can sign up with GitHub)

## Step 1: Prepare Your Code for Deployment

1. Initialize git in your project directory:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Create a new repository on GitHub:
   - Go to https://github.com/new
   - Name your repository (e.g., "portfolio-website")
   - Make it public or private as desired
   - Don't initialize with a README

3. Push your code to GitHub:
   ```bash
   git remote add origin https://github.com/yourusername/portfolio-website.git
   git branch -M main
   git push -u origin main
   ```

## Step 2: Deploy to Vercel

1. Go to https://vercel.com/dashboard
2. Click "Add New..." and select "Project"
3. Import your GitHub repository
4. Configure your project:
   - Framework Preset: Next.js
   - Root Directory: ./
   - Build Command: `next build`
   - Output Directory: `.next`
   - Install Command: `npm install` (or `yarn install` or `pnpm install`)

5. Click "Deploy"

## Step 3: Configure Environment Variables (if needed)

If your application uses environment variables:
1. In your Vercel project dashboard, go to Settings > Environment Variables
2. Add your environment variables

## Step 4: Custom Domain (Optional)

1. In your Vercel project dashboard, go to Settings > Domains
2. Add your custom domain
3. Follow the DNS configuration instructions

## Auto-deployment

Once deployed, Vercel will automatically redeploy your site whenever you push changes to your GitHub repository.

## Troubleshooting

Common issues:
- If deployment fails, check the build logs in Vercel dashboard
- Make sure all dependencies are in package.json
- Ensure your Next.js configuration is correct

## Optimization Tips

1. Enable Vercel Analytics for insights:
   Already included in your project via `@vercel/analytics`

2. Consider adding ISR (Incremental Static Regeneration) for dynamic content

3. Optimize images using Next.js Image component (already partially implemented)

Your portfolio website is ready for deployment with modern animations, responsive design, and interactive elements!
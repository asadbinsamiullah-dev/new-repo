# Vercel Deployment Guide

## Prerequisites
1. Vercel account (sign up at https://vercel.com)
2. Git repository (your project is already a git repo)
3. MongoDB Atlas account for production database (https://www.mongodb.com/cloud/atlas)

## Step 1: Prepare Your Project

Your project is already configured with:
- ✅ `vercel.json` - Vercel configuration
- ✅ `.vercelignore` - Files to exclude from deployment
- ✅ `package.json` - Dependencies defined

## Step 2: Set Up MongoDB Atlas (Production Database)

1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Create a database user with username and password
4. Get your connection string (looks like: `mongodb+srv://username:password@cluster.mongodb.net/madrassa?retryWrites=true&w=majority`)
5. Keep this connection string safe - you'll need it in Step 4

## Step 3: Deploy to Vercel

### Option A: Using Vercel CLI (Recommended)

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Login to Vercel:
   ```bash
   vercel login
   ```

3. Deploy your project:
   ```bash
   vercel
   ```

4. Follow the prompts:
   - Confirm project name
   - Select framework (choose "Other")
   - Root directory: `.`

### Option B: Using GitHub (If your repo is on GitHub)

1. Push your code to GitHub
2. Go to https://vercel.com/new
3. Import your GitHub repository
4. Configure project settings
5. Add environment variables (see Step 4)
6. Click "Deploy"

## Step 4: Configure Environment Variables

After deployment starts, add these environment variables in Vercel Dashboard:

1. Go to your project settings on Vercel
2. Navigate to "Environment Variables"
3. Add the following:

| Variable | Value |
|----------|-------|
| `MONGODB_URI` | Your MongoDB Atlas connection string |
| `JWT_SECRET` | A strong random secret (generate one: `openssl rand -base64 32`) |
| `NODE_ENV` | `production` |

## Step 5: Verify Deployment

1. Your app will be available at: `https://your-project-name.vercel.app`
2. Test the login page
3. Check the Vercel dashboard for any errors in the logs

## Important Notes

⚠️ **Security:**
- Never commit `.env` file with real secrets
- Always use strong JWT_SECRET in production
- Use MongoDB Atlas IP whitelist to restrict access

⚠️ **Database:**
- Make sure MongoDB Atlas connection string is correct
- Test connection before deploying
- Keep backups of your data

## Troubleshooting

**Build fails:**
- Check Vercel logs: `vercel logs`
- Ensure all dependencies are in `package.json`

**Database connection error:**
- Verify MongoDB URI is correct
- Check IP whitelist in MongoDB Atlas
- Ensure database user has correct permissions

**CORS errors:**
- Your frontend and backend are on the same domain, so CORS should work
- If issues persist, check `server.js` CORS configuration

## Next Steps

1. Set up a custom domain (optional)
2. Configure automatic deployments from GitHub
3. Set up monitoring and error tracking
4. Regular backups of MongoDB data

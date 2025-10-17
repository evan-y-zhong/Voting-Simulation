# 🚀 Deployment Guide

This guide covers multiple deployment options for your voting simulation application.

## 🎯 **Recommended: Railway (Easiest)**

### Step 1: Prepare Your Repository
1. Push your code to GitHub
2. Make sure all files are committed

### Step 2: Deploy on Railway
1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub
3. Click "New Project" → "Deploy from GitHub repo"
4. Select your repository
5. Railway will automatically detect it's a Node.js app

### Step 3: Configure Environment
1. In Railway dashboard, go to your project
2. Click on "Variables" tab
3. Add these environment variables:
   ```
   NODE_ENV=production
   PORT=5001
   ```
4. Railway will automatically provide a `DATABASE_URL` for PostgreSQL

### Step 4: Update Server Configuration
1. Railway will use the `railway.json` configuration
2. The app will automatically build and deploy

### Step 5: Custom Domain (Optional)
1. In Railway dashboard, go to "Settings"
2. Add your custom domain
3. Railway will handle SSL certificates automatically

---

## 🔄 **Alternative: Vercel + Railway**

### Frontend (Vercel)
1. Go to [vercel.com](https://vercel.com)
2. Import your GitHub repository
3. Set build command: `cd client && npm run build`
4. Set output directory: `client/build`
5. Deploy

### Backend (Railway)
1. Deploy backend to Railway (same as above)
2. Update frontend API calls to use Railway URL
3. Add CORS configuration for your domain

---

## 🐳 **Alternative: Docker Deployment**

### Using Docker
1. Build the Docker image:
   ```bash
   docker build -t voter-simulation .
   ```

2. Run the container:
   ```bash
   docker run -p 5001:5001 -e DATABASE_URL=your_postgres_url voter-simulation
   ```

### Deploy to any Docker hosting:
- **DigitalOcean App Platform**
- **Google Cloud Run**
- **AWS ECS**
- **Heroku Container Registry**

---

## 🔧 **Manual Server Deployment**

### Prerequisites
- Ubuntu/Debian server
- Node.js 18+
- PostgreSQL
- Nginx (for reverse proxy)

### Steps
1. **Install dependencies:**
   ```bash
   sudo apt update
   sudo apt install nodejs npm postgresql nginx
   ```

2. **Clone and setup:**
   ```bash
   git clone your-repo-url
   cd voter-simulation
   npm run install-all
   npm run build
   ```

3. **Configure PostgreSQL:**
   ```bash
   sudo -u postgres createdb voting_db
   sudo -u postgres createuser voting_user
   sudo -u postgres psql -c "ALTER USER voting_user PASSWORD 'your_password';"
   sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE voting_db TO voting_user;"
   ```

4. **Set environment variables:**
   ```bash
   export NODE_ENV=production
   export DATABASE_URL=postgresql://voting_user:your_password@localhost:5432/voting_db
   ```

5. **Configure Nginx:**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:5001;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

6. **Start the application:**
   ```bash
   npm run start:prod
   ```

---

## 🔍 **Troubleshooting**

### Common Issues

1. **Database Connection Errors**
   - Check `DATABASE_URL` environment variable
   - Ensure PostgreSQL is running
   - Verify database credentials

2. **Build Failures**
   - Check Node.js version (18+ required)
   - Clear npm cache: `npm cache clean --force`
   - Delete node_modules and reinstall

3. **CORS Issues**
   - Update CORS configuration in server
   - Check frontend API URLs

4. **Port Conflicts**
   - Railway/Vercel handle ports automatically
   - For manual deployment, check port availability

### Health Checks
- API endpoint: `/api/candidates`
- Should return JSON with candidate data
- Database should be accessible

---

## 📊 **Monitoring & Analytics**

### Recommended Tools
- **Railway**: Built-in metrics and logs
- **Vercel**: Analytics dashboard
- **Google Analytics**: For user tracking
- **Sentry**: For error monitoring

### Environment Variables for Production
```bash
NODE_ENV=production
DATABASE_URL=your_postgres_url
PORT=5001
```

---

## 🚀 **Quick Start Commands**

```bash
# Install dependencies
npm run install-all

# Build for production
npm run build

# Start production server
npm run start:prod

# Test locally
curl http://localhost:5001/api/candidates
```

---

## 💡 **Pro Tips**

1. **Use Railway for simplicity** - handles everything automatically
2. **Set up GitHub Actions** for automatic deployments
3. **Monitor your database** - voting data can grow quickly
4. **Use environment variables** for all configuration
5. **Test thoroughly** before deploying to production

---

## 🆘 **Need Help?**

- Railway Docs: https://docs.railway.app
- Vercel Docs: https://vercel.com/docs
- Node.js Deployment: https://nodejs.org/en/docs/guides/nodejs-docker-webapp/

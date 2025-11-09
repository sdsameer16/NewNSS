# Quick Setup Guide - Environment Configuration

## 🚀 Quick Start (Development)

### Step 1: Backend Setup
```bash
cd backend

# Copy example environment file
cp .env.example .env

# Edit .env with your actual credentials:
# - MongoDB URI
# - JWT Secret
# - Brevo SMTP credentials
# - Cloudinary credentials

# Install dependencies
npm install

# Start backend server
npm start
```

### Step 2: Frontend Setup
```bash
cd frontend

# Copy example environment file
cp .env.example .env

# .env should contain:
# REACT_APP_BACKEND_URL=http://localhost:5000

# Install dependencies
npm install

# Start frontend server
npm start
```

### Step 3: Verify Connection
- Backend: http://localhost:5000
- Frontend: http://localhost:3000
- Check browser console for: `🔗 Backend URL: http://localhost:5000`

---

## 🌐 Production Deployment (Render)

### Part 1: Deploy Backend

1. **Create Web Service on Render**
   - Connect GitHub repository
   - Root Directory: `backend`
   - Build Command: `npm install`
   - Start Command: `node server.js`

2. **Add Environment Variables** (in Render dashboard):
   ```
   MONGO_URI=mongodb+srv://...
   JWT_SECRET=your_strong_secret
   EMAIL_HOST=smtp-relay.brevo.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@example.com
   EMAIL_PASS=your_brevo_smtp_key
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   PORT=5000
   NODE_ENV=production
   BACKEND_URL=https://your-backend-name.onrender.com
   GEMINI_API_KEY=your_gemini_key (optional)
   ```

3. **Deploy** and copy the backend URL (e.g., `https://nss-backend-xyz.onrender.com`)

### Part 2: Deploy Frontend

1. **Create Static Site on Render**
   - Connect GitHub repository
   - Root Directory: `frontend`
   - Build Command: `npm install && npm run build`
   - Publish Directory: `build`

2. **Add Environment Variable** (in Render dashboard):
   ```
   REACT_APP_BACKEND_URL=https://nss-backend-xyz.onrender.com
   ```
   (Use the URL from Part 1 - Backend deployment)

3. **Deploy**

### Part 3: Update Backend CORS

After deploying frontend, update backend CORS to allow your frontend domain:

In `backend/server.js`:
```javascript
app.use(cors({
  origin: [
    'http://localhost:3000',
    'https://your-frontend-name.onrender.com'  // Add this
  ],
  credentials: true
}));
```

Commit and push changes to trigger redeployment.

---

## 📋 Environment Variables Checklist

### Backend Environment Variables
- [ ] `MONGO_URI` - MongoDB connection string
- [ ] `JWT_SECRET` - JWT secret key (min 32 chars)
- [ ] `EMAIL_HOST` - smtp-relay.brevo.com
- [ ] `EMAIL_PORT` - 587
- [ ] `EMAIL_USER` - Your Brevo login email
- [ ] `EMAIL_PASS` - Your Brevo SMTP key
- [ ] `CLOUDINARY_CLOUD_NAME` - Cloudinary cloud name
- [ ] `CLOUDINARY_API_KEY` - Cloudinary API key
- [ ] `CLOUDINARY_API_SECRET` - Cloudinary API secret
- [ ] `PORT` - 5000
- [ ] `NODE_ENV` - development/production
- [ ] `BACKEND_URL` - Full backend URL
- [ ] `GEMINI_API_KEY` - (Optional) Gemini AI key

### Frontend Environment Variables
- [ ] `REACT_APP_BACKEND_URL` - Backend API URL

---

## 🔧 Common Setup Issues

### Issue: "Cannot connect to backend"
**Solution**: 
1. Check `frontend/.env` has correct `REACT_APP_BACKEND_URL`
2. Restart frontend dev server: `npm start`
3. Clear browser cache

### Issue: "Environment variable undefined"
**Solution**:
1. Frontend vars MUST start with `REACT_APP_`
2. Restart server after editing .env
3. Check for typos

### Issue: "CORS error"
**Solution**:
1. Add frontend URL to backend CORS config
2. Restart backend server
3. Clear browser cache

---

## 🧪 Testing Deployment

### Test Backend (in browser or Postman)
```
GET https://your-backend.onrender.com/api/health
Expected: 200 OK
```

### Test Frontend Connection (browser console)
```javascript
console.log(process.env.REACT_APP_BACKEND_URL);
// Should show your backend URL
```

### Test Full Flow
1. [ ] Frontend loads without errors
2. [ ] Login/Register works
3. [ ] File uploads work (check Cloudinary dashboard)
4. [ ] Emails send (check Brevo dashboard)
5. [ ] Certificates generate and display
6. [ ] PDF preview works
7. [ ] Downloads work

---

## 📞 Support Services Setup

### MongoDB Atlas
1. Create account at mongodb.com/cloud/atlas
2. Create cluster (free tier available)
3. Create database user
4. Whitelist IP (0.0.0.0/0 for Render)
5. Get connection string

### Brevo (Email)
1. Create account at brevo.com
2. Verify your email domain (optional but recommended)
3. Go to SMTP & API > SMTP
4. Get SMTP credentials:
   - Host: smtp-relay.brevo.com
   - Port: 587
   - Login: Your Brevo email
   - Password: SMTP key (generate in dashboard)

### Cloudinary (File Storage)
1. Create account at cloudinary.com
2. Go to Dashboard
3. Copy credentials:
   - Cloud name
   - API Key
   - API Secret

### Google Gemini AI (Optional)
1. Go to ai.google.dev
2. Create API key
3. Copy key for GEMINI_API_KEY

---

## 🎯 Quick Commands Reference

### Development
```bash
# Start backend
cd backend && npm start

# Start frontend
cd frontend && npm start

# Check backend URL (in browser console)
console.log(process.env.REACT_APP_BACKEND_URL)
```

### Production
```bash
# Build frontend for production
cd frontend && npm run build

# Test production build locally
cd frontend && npx serve -s build -l 3000
```

---

## 📝 File Structure

```
Stack-Hack-master/
├── backend/
│   ├── .env                    # Backend environment variables (DO NOT COMMIT)
│   ├── .env.example            # Example file (safe to commit)
│   └── server.js
├── frontend/
│   ├── .env                    # Frontend dev environment (DO NOT COMMIT)
│   ├── .env.production         # Frontend prod environment (DO NOT COMMIT)
│   ├── .env.example            # Example file (safe to commit)
│   ├── .gitignore              # Ensures .env files not committed
│   └── src/
│       └── utils/
│           └── api.js          # Uses REACT_APP_BACKEND_URL
└── ENVIRONMENT_CONFIG_GUIDE.md # Full documentation
```

---

**Ready to Deploy! 🚀**

1. ✅ Backend environment configured
2. ✅ Frontend environment configured
3. ✅ API connection setup complete
4. ✅ External services integrated (MongoDB, Brevo, Cloudinary)
5. ✅ CORS configured
6. ✅ Production deployment ready

**Last Updated**: November 9, 2025

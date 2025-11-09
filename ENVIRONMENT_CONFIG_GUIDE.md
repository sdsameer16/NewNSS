# Environment Configuration Guide

## Overview
This application uses environment variables to manage configuration for both development and production environments.

## Backend Environment Variables

### Location: `backend/.env`

```env
# MongoDB Connection
MONGO_URI=your_mongodb_connection_string

# JWT Secret
JWT_SECRET=your_super_secret_jwt_key_minimum_32_characters

# Email Configuration (Brevo SMTP - Production Ready)
EMAIL_HOST=smtp-relay.brevo.com
EMAIL_PORT=587
EMAIL_USER=your_brevo_login_email@example.com
EMAIL_PASS=your_brevo_smtp_key

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Server Configuration
PORT=5000
NODE_ENV=development

# Backend URL (for certificate links in emails)
BACKEND_URL=http://localhost:5000

# Gemini AI Configuration (Optional)
GEMINI_API_KEY=your_gemini_api_key
```

### Production Backend Environment (.env on Render)

```env
# MongoDB Connection (MongoDB Atlas)
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/nss-portal

# JWT Secret (Generate strong key)
JWT_SECRET=production_jwt_secret_key_at_least_32_characters_long

# Email Configuration (Brevo SMTP)
EMAIL_HOST=smtp-relay.brevo.com
EMAIL_PORT=587
EMAIL_USER=your_production_email@example.com
EMAIL_PASS=your_production_brevo_smtp_key

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Server Configuration
PORT=5000
NODE_ENV=production

# Backend URL (Your Render backend URL)
BACKEND_URL=https://your-backend-app.onrender.com

# Gemini AI Configuration
GEMINI_API_KEY=your_gemini_api_key
```

---

## Frontend Environment Variables

### Development: `frontend/.env`

```env
# Backend API URL - Development
REACT_APP_BACKEND_URL=http://localhost:5000
```

### Production: `frontend/.env.production`

```env
# Backend API URL - Production
REACT_APP_BACKEND_URL=https://your-backend-app.onrender.com
```

---

## How Frontend Connects to Backend

### API Configuration (`frontend/src/utils/api.js`)

The frontend uses the `REACT_APP_BACKEND_URL` environment variable to connect to the backend:

```javascript
const BACKEND_URL = process.env.REACT_APP_BACKEND_URL || 'http://localhost:5000';
const API_BASE_URL = `${BACKEND_URL}/api`;

const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});
```

### Usage in Components

All API calls use the configured base URL automatically:

```javascript
import api from '../../utils/api';

// This will call: http://localhost:5000/api/auth/login (development)
// Or: https://your-backend.onrender.com/api/auth/login (production)
await api.post('/auth/login', { email, password });
```

---

## Deployment Steps

### 1. Deploy Backend to Render

1. Create a new **Web Service** on Render
2. Connect your GitHub repository
3. Configure build settings:
   - **Build Command**: `cd backend && npm install`
   - **Start Command**: `cd backend && node server.js`
4. Add Environment Variables (from backend .env section above)
5. Deploy and copy the backend URL (e.g., `https://nss-backend-xyz.onrender.com`)

### 2. Deploy Frontend to Render

1. Create a new **Static Site** on Render
2. Connect your GitHub repository
3. Configure build settings:
   - **Build Command**: `cd frontend && npm install && npm run build`
   - **Publish Directory**: `frontend/build`
4. Add Environment Variable:
   - **Key**: `REACT_APP_BACKEND_URL`
   - **Value**: `https://nss-backend-xyz.onrender.com` (your backend URL from step 1)
5. Deploy

### 3. Verify Connections

After deployment, check:

1. Open browser console on your frontend URL
2. Look for: `🔗 Backend URL: https://...`
3. Test login/registration to verify API connection
4. Check that file uploads go to Cloudinary
5. Test certificate generation and email delivery

---

## Environment Variable Naming Convention

### Backend
- Use regular names: `MONGO_URI`, `JWT_SECRET`, `EMAIL_HOST`

### Frontend (React)
- **MUST** start with `REACT_APP_`: `REACT_APP_BACKEND_URL`
- React only exposes variables starting with `REACT_APP_` to the browser

---

## Local Development Setup

### 1. Backend Setup
```bash
cd backend
npm install
# Create .env file with development configuration
npm start
```

### 2. Frontend Setup
```bash
cd frontend
npm install
# Create .env file with REACT_APP_BACKEND_URL=http://localhost:5000
npm start
```

### 3. Verify Connection
- Backend runs on: http://localhost:5000
- Frontend runs on: http://localhost:3000
- Check browser console for connection logs

---

## Common Issues & Solutions

### Issue 1: Frontend Can't Connect to Backend
**Symptoms**: API calls fail, CORS errors, network errors

**Solutions**:
1. Check `frontend/.env` has correct `REACT_APP_BACKEND_URL`
2. Restart frontend development server after changing .env
3. Clear browser cache
4. Check browser console for the logged backend URL

### Issue 2: Environment Variables Not Loading
**Symptoms**: `undefined` values, default URLs being used

**Solutions**:
1. Ensure variable names start with `REACT_APP_` (frontend only)
2. Restart development server after adding/changing .env
3. Check for typos in variable names
4. On Render: Verify environment variables are set in dashboard

### Issue 3: Production API Calls Use localhost
**Symptoms**: Production frontend tries to call localhost:5000

**Solutions**:
1. Create `frontend/.env.production` with production backend URL
2. On Render: Set `REACT_APP_BACKEND_URL` environment variable
3. Rebuild and redeploy frontend

### Issue 4: CORS Errors in Production
**Symptoms**: "Access-Control-Allow-Origin" errors

**Solutions**:
1. Backend must allow frontend domain in CORS
2. Check `backend/server.js` CORS configuration:
```javascript
app.use(cors({
  origin: [
    'http://localhost:3000',
    'https://your-frontend.onrender.com'
  ],
  credentials: true
}));
```

---

## Security Best Practices

### ✅ DO:
- Use strong JWT secrets (min 32 characters)
- Store sensitive keys in environment variables only
- Use HTTPS in production
- Keep `.env` files in `.gitignore`
- Rotate API keys regularly
- Use MongoDB Atlas with IP whitelist

### ❌ DON'T:
- Commit `.env` files to Git
- Hardcode API keys in code
- Use same secrets for dev and production
- Expose backend endpoints without authentication
- Store passwords in plain text

---

## Monitoring & Logging

### Backend Logs
Check console logs for:
- `🔗 Backend URL: ...` - Environment configuration
- `☁️ Cloudinary configured` - Cloudinary connection
- `📧 Email configured with Brevo` - Email service status
- `✅ MongoDB Connected` - Database connection

### Frontend Logs
Check browser console for:
- `🔗 Backend URL: ...` - API endpoint being used
- `🔗 API Base URL: ...` - Full API base path

---

## Testing Checklist

### Development Environment
- [ ] Backend starts without errors
- [ ] Frontend connects to backend
- [ ] Login/Registration works
- [ ] File uploads work (Cloudinary)
- [ ] Emails send (Brevo)
- [ ] Certificates generate

### Production Environment
- [ ] Backend deployed and accessible
- [ ] Frontend deployed and accessible
- [ ] Environment variables set correctly
- [ ] API calls use production backend URL
- [ ] CORS configured properly
- [ ] Database connected (MongoDB Atlas)
- [ ] File uploads work (Cloudinary)
- [ ] Emails send (Brevo)
- [ ] Certificates generate and display

---

## Quick Reference

### Check Current Backend URL (Frontend)
Open browser console on your frontend and look for:
```
🔗 Backend URL: http://localhost:5000
🔗 API Base URL: http://localhost:5000/api
```

### Update Backend URL After Deployment
1. Edit `frontend/.env.production`
2. Set `REACT_APP_BACKEND_URL=https://your-new-backend-url.onrender.com`
3. On Render: Update environment variable
4. Rebuild frontend

### Test API Connection
```javascript
// In browser console
console.log(process.env.REACT_APP_BACKEND_URL);
```

---

**Last Updated**: November 9, 2025  
**Status**: ✅ Ready for Deployment

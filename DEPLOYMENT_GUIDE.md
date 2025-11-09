# Deployment Guide for Render with Brevo SMTP

## 🚨 IMPORTANT: Gmail Won't Work in Production!

Gmail blocks automated emails from cloud platforms like Render. You **MUST** use Brevo (formerly Sendinblue) for production deployments.

## ✅ Step-by-Step Deployment Guide

### 1. Setup Brevo SMTP (Free)

1. **Sign up for Brevo**: https://www.brevo.com/
2. **Verify your email** in Brevo dashboard
3. **Get SMTP credentials**:
   - Go to: Settings → SMTP & API → SMTP
   - Note down:
     - Host: `smtp-relay.brevo.com`
     - Port: `587`
     - Login (your Brevo account email)
     - SMTP Key (like a password)

4. **Free Tier**: 300 emails/day (sufficient for most NSS portals)

### 2. Setup Cloudinary

1. **Sign up**: https://cloudinary.com/
2. **Get credentials** from Dashboard:
   - Cloud Name
   - API Key
   - API Secret
3. All file uploads (PDFs, images, certificates) go through Cloudinary

### 3. Setup MongoDB Atlas

1. **Create cluster**: https://www.mongodb.com/cloud/atlas
2. **Whitelist IP**: Add `0.0.0.0/0` (allow from anywhere) in Network Access
3. **Get connection string**: 
   - Replace `<password>` with your actual password
   - Replace `<dbname>` with your database name

### 4. Deploy Backend to Render

1. **Create Web Service** on Render.com
2. **Connect GitHub repository**
3. **Build settings**:
   ```
   Build Command: npm install
   Start Command: npm start
   ```

4. **Environment Variables** (Add these in Render Dashboard):
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/nss-portal
   JWT_SECRET=your-random-secret-key-minimum-32-characters
   FRONTEND_URL=https://your-frontend-app.onrender.com
   
   # BREVO SMTP (PRODUCTION)
   EMAIL_HOST=smtp-relay.brevo.com
   EMAIL_PORT=587
   EMAIL_SECURE=false
   EMAIL_USER=your-brevo-login@example.com
   EMAIL_PASS=your-brevo-smtp-key
   EMAIL_FROM=NSS Portal <noreply@yourdomain.com>
   
   # CLOUDINARY
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   
   # GEMINI AI
   GEMINI_API_KEY=your_gemini_api_key
   
   NODE_ENV=production
   PORT=5000
   ```

5. **Deploy** and note your backend URL: `https://your-backend.onrender.com`

### 5. Deploy Frontend to Render (or Vercel/Netlify)

#### Option A: Render

1. **Create Static Site** on Render
2. **Build settings**:
   ```
   Build Command: cd frontend && npm install && npm run build
   Publish Directory: frontend/build
   ```

3. **Environment Variables**:
   ```
   REACT_APP_API_URL=https://your-backend.onrender.com/api
   ```

#### Option B: Vercel (Recommended for React)

1. **Deploy frontend folder** to Vercel
2. **Add environment variable**:
   ```
   REACT_APP_API_URL=https://your-backend.onrender.com/api
   ```

### 6. Update Backend CORS and Frontend URL

1. In Render backend environment variables, update:
   ```
   FRONTEND_URL=https://your-actual-frontend-url.com
   ```

2. Redeploy backend if needed

## 📋 Checklist Before Deployment

- [ ] Brevo account created and verified
- [ ] SMTP credentials from Brevo obtained
- [ ] Cloudinary account created with credentials
- [ ] MongoDB Atlas cluster created
- [ ] MongoDB connection string ready
- [ ] JWT_SECRET generated (use: `openssl rand -base64 32`)
- [ ] All environment variables prepared
- [ ] Backend deployed to Render
- [ ] Frontend deployed to Render/Vercel
- [ ] CORS and FRONTEND_URL configured
- [ ] Test email sending from deployed backend
- [ ] Test file upload to Cloudinary
- [ ] Test certificate generation

## 🔧 Testing After Deployment

### Test Email Functionality
```bash
# From your deployed backend URL
curl -X POST https://your-backend.onrender.com/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"Test123!","role":"student"}'
```

Check if welcome email is sent to the test email address.

### Test Certificate Generation

1. Login as admin
2. Create an event
3. Upload certificate template
4. Mark student attendance
5. Generate certificates
6. Check if student receives certificate email

### Test File Uploads

1. Login as student
2. Submit a report with PDF attachment
3. Check if file appears in admin dashboard
4. Try downloading the file

## 🚨 Common Issues and Fixes

### Issue: Emails not sending

**Solutions:**
1. Verify Brevo SMTP credentials are correct
2. Check if sender email is verified in Brevo
3. Check Brevo dashboard for failed emails
4. Ensure `EMAIL_HOST=smtp-relay.brevo.com` (not gmail)

### Issue: Certificates not showing for students

**Solutions:**
1. Ensure certificates are uploaded to Cloudinary (check Cloudinary dashboard)
2. Verify certificate URLs are saved in participation records
3. Check backend logs for certificate generation errors
4. Ensure student has completed/attended status

### Issue: CORS errors

**Solutions:**
1. Set correct `FRONTEND_URL` in backend environment variables
2. Ensure frontend is using correct `REACT_APP_API_URL`
3. Redeploy backend after changing FRONTEND_URL

### Issue: MongoDB connection failed

**Solutions:**
1. Check connection string format
2. Verify password doesn't contain special characters (URL encode if needed)
3. Ensure `0.0.0.0/0` is whitelisted in MongoDB Atlas Network Access
4. Check if cluster is running

### Issue: File uploads failing

**Solutions:**
1. Verify Cloudinary credentials
2. Check Cloudinary quota (free tier: 25GB storage)
3. Ensure files are under 10MB limit
4. Check backend logs for Cloudinary errors

## 📊 Monitoring

### Check Backend Health
```
https://your-backend.onrender.com/api/health
```

### Check Email Configuration
```
https://your-backend.onrender.com/api/debug/email-config
```

### View Backend Logs
- Go to Render Dashboard → Your Service → Logs
- Look for:
  - ✅ Email transporter is ready
  - ✅ MongoDB connected successfully
  - ❌ Any error messages

## 📈 Brevo Limits (Free Tier)

- **Emails per day**: 300
- **Monthly emails**: 9,000
- **Recipients**: Unlimited
- **SMTP access**: Yes
- **Email tracking**: Yes

For larger NSS units, consider upgrading to:
- **Lite Plan**: €25/month → 20,000 emails/month
- **Essential Plan**: €65/month → Unlimited emails

## 🔐 Security Best Practices

1. **Never commit .env file** to GitHub
2. **Use strong JWT_SECRET** (minimum 32 characters)
3. **Rotate SMTP keys** regularly
4. **Enable MongoDB authentication**
5. **Use HTTPS** for all communications
6. **Set appropriate CORS policies**
7. **Implement rate limiting** for email sending

## 📞 Support Resources

- **Brevo Support**: https://help.brevo.com/
- **Render Support**: https://render.com/docs
- **MongoDB Atlas**: https://docs.atlas.mongodb.com/
- **Cloudinary Docs**: https://cloudinary.com/documentation

---

**Last Updated**: November 9, 2025
**Status**: Production Ready with Brevo SMTP

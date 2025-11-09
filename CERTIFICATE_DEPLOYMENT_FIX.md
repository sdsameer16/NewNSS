# Certificate Deployment Fix Guide

## 🎓 Certificate Issue in Production

### Problem
Certificates not showing in student dashboard after deployment to Render.

### Root Causes
1. **File Storage**: Certificates must be uploaded to **Cloudinary** (not local storage)
2. **URLs**: Certificate URLs must be publicly accessible (Cloudinary URLs)
3. **Database**: Participation records must have certificate.url field populated
4. **CORS**: Frontend must be able to access certificate URLs

## ✅ Solution Implemented

### 1. Email Configuration Updated
- **Files Modified**:
  - `backend/utils/notifications.js` - Now supports Brevo SMTP
  - `backend/utils/certificateGenerator.js` - Now supports Brevo SMTP
  
- **What Changed**:
  ```javascript
  // Before (Gmail only - fails in production)
  service: 'gmail'
  
  // After (Brevo + Gmail fallback)
  host: 'smtp-relay.brevo.com'  // Production-ready
  port: 587
  ```

## 🔧 Pre-Deployment Checklist

### Required Services
- [ ] **Brevo Account** - Free tier (300 emails/day)
- [ ] **Cloudinary Account** - Free tier (25GB, 25k transformations/month)
- [ ] **MongoDB Atlas** - Free M0 cluster
- [ ] **Render Account** - For deployment

### Environment Variables to Set on Render
```env
# Email (Brevo)
EMAIL_HOST=smtp-relay.brevo.com
EMAIL_PORT=587
EMAIL_USER=your-brevo-email@example.com
EMAIL_PASS=your-brevo-smtp-key
EMAIL_FROM=NSS Portal <noreply@yourdomain.com>

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Database
MONGODB_URI=your_mongodb_connection_string

# App
JWT_SECRET=your_secure_random_string
FRONTEND_URL=https://your-frontend.onrender.com
NODE_ENV=production
```

## 📋 Step-by-Step Fix

### Step 1: Setup Brevo SMTP (5 minutes)
1. Go to https://www.brevo.com/ and sign up
2. Verify your email
3. Go to Settings → SMTP & API → SMTP
4. Copy your SMTP credentials:
   - Host: `smtp-relay.brevo.com`
   - Port: `587`
   - Login: Your Brevo email
   - Key: Your SMTP key (like a password)

### Step 2: Update Local .env for Testing
```env
EMAIL_HOST=smtp-relay.brevo.com
EMAIL_PORT=587
EMAIL_USER=your@brevo-email.com
EMAIL_PASS=your-brevo-smtp-key
```

### Step 3: Test Locally
```bash
# Start your backend
npm run server

# Look for this log:
✅ Email transporter is ready to send messages
   Using Brevo SMTP (Production-ready)
```

### Step 4: Deploy to Render
1. Add all environment variables in Render dashboard
2. Deploy backend
3. Check logs for:
   ```
   ✅ MongoDB connected successfully
   ✅ Email transporter is ready
   📧 Using Brevo SMTP (Production-ready)
   ```

## 🐛 Troubleshooting

### Certificates Not Showing in Student Dashboard

**Diagnosis Steps:**
1. Check if certificates were generated:
   - Look in Cloudinary dashboard → Media Library → `nss-certificates` folder
   - If empty: Certificates were never generated

2. Check database (MongoDB):
   ```javascript
   db.participations.find({ "certificate.url": { $exists: true } })
   ```
   - If empty: Generate certificates again

3. Test API endpoint:
   ```bash
   curl -H "Authorization: Bearer STUDENT_TOKEN" \
     https://your-backend.onrender.com/api/certificates/my-certificates
   ```
   - Should return array of certificates

**Common Fixes:**
- ✅ Ensure Cloudinary credentials are set
- ✅ Regenerate certificates after fixing Cloudinary
- ✅ Verify student has "completed" or "attended" status
- ✅ Check certificate template was uploaded

### Email Not Sending

**Check 1:** Verify Brevo credentials
```env
EMAIL_HOST=smtp-relay.brevo.com  # Must be Brevo
EMAIL_USER=correct-email@example.com
EMAIL_PASS=correct-smtp-key
```

**Check 2:** Verify sender email in Brevo
- Go to Brevo → Senders
- Ensure your `EMAIL_FROM` email is verified

**Check 3:** Check Brevo quota
- Free tier: 300 emails/day
- Check dashboard for usage

### File Uploads Failing

**Fix:** Verify Cloudinary credentials
1. Test by uploading any file in admin dashboard
2. Check Cloudinary dashboard for the file
3. If not there, fix credentials in environment variables

## ✅ Final Verification

After deployment, test these:

- [ ] **Email Test**: Register new user → Should receive welcome email
- [ ] **File Upload**: Submit report with PDF → Should upload to Cloudinary
- [ ] **Certificate Generation**: Generate certificates → Should appear in student dashboard
- [ ] **Certificate Download**: Download certificate → Should download PNG file
- [ ] **Certificate Email**: Should receive email with certificate attached

---

**Last Updated**: November 9, 2025
**Status**: Ready for Production Deployment

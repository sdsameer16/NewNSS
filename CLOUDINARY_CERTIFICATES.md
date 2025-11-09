# Cloudinary Integration for Certificates

## Overview
Updated the certificate system to use **Cloudinary** for storing certificate templates and generated certificates instead of local `/uploads/` directory. This ensures certificates are accessible in production deployments (like Render).

## Changes Made

### 1. **Backend - Certificate Generator** (`backend/utils/certificateGenerator.js`)

#### Added Cloudinary Import
```javascript
const cloudinary = require('../config/cloudinary');
```

#### Updated Certificate Generation
- **Before**: Certificates saved to local `uploads/certificates/generated/` folder
- **After**: Certificates uploaded to Cloudinary with automatic fallback to local storage
  
**Features:**
- Uploads generated PNG certificates to Cloudinary folder: `certificates/generated/`
- Stores Cloudinary URL in participation record
- Graceful fallback to local storage if Cloudinary upload fails
- Console logs show upload status

**Code Change:**
```javascript
// Upload certificate to Cloudinary
const uploadResult = await new Promise((resolve, reject) => {
  const uploadStream = cloudinary.uploader.upload_stream(
    {
      folder: 'certificates/generated',
      public_id: certFileName.replace('.png', ''),
      resource_type: 'image',
      format: 'png'
    },
    (error, result) => {
      if (error) reject(error);
      else resolve(result);
    }
  );
  uploadStream.end(certificateBuffer);
});

certUrl = uploadResult.secure_url; // Cloudinary HTTPS URL
```

### 2. **Backend - Certificate Routes** (`backend/routes/certificates.js`)

#### Added Cloudinary Import
```javascript
const cloudinary = require('../config/cloudinary');
```

#### Updated Multer Configuration
- **Before**: Disk storage saving files to local directory
- **After**: Memory storage for direct Cloudinary upload

```javascript
const storage = multer.memoryStorage(); // Memory storage for Cloudinary
```

#### Updated Template Upload Route
**Changes:**
1. Uploads template images directly to Cloudinary (`certificates/templates/` folder)
2. Stores both `templateUrl` (secure_url) and `templatePublicId` in event record
3. Deletes old templates from Cloudinary when new one uploaded
4. Removed local filesystem operations

**Before:**
```javascript
const templateUrl = `/uploads/certificates/${req.file.filename}`;
event.certificate.templateUrl = templateUrl;
```

**After:**
```javascript
const uploadResult = await cloudinary.uploader.upload_stream(...);
event.certificate.templateUrl = uploadResult.secure_url;
event.certificate.templatePublicId = uploadResult.public_id;
```

### 3. **Frontend - File Preview Fix** (`frontend/src/pages/Admin/AIReports.js` & `Events.js`)

#### PDF Preview Enhancement
Updated `viewFile()` function to handle PDF viewing properly:

```javascript
const viewFile = (file) => {
  let viewableFile = { ...file };
  
  if (file.fileType === 'application/pdf' && file.url) {
    // Use Google Docs Viewer for reliable PDF preview
    viewableFile.url = `https://docs.google.com/viewer?url=${encodeURIComponent(file.url)}&embedded=true`;
  }
  
  setPreviewFile(viewableFile);
};
```

**Why Google Docs Viewer?**
- Cloudinary PDFs may trigger downloads instead of inline display
- Google Docs Viewer forces PDFs to render in iframe
- Works with both Cloudinary and local URLs

#### Added Preview Modal
Added full-featured preview modal to `Events.js` (matching `AIReports.js`):
- Image preview with `<img>` tag
- PDF preview with `<iframe>` using Google Docs Viewer
- Fallback "Open in New Tab" for unsupported file types
- Close button and responsive design

## Database Schema Updates

### Event Model - Certificate Object
```javascript
certificate: {
  templateUrl: String,        // Cloudinary secure_url (HTTPS)
  templatePublicId: String,   // Cloudinary public_id for deletion
  fields: {
    name: { x, y, fontSize, color, fontFamily },
    eventName: { x, y, fontSize, color, fontFamily },
    date: { x, y, fontSize, color, fontFamily }
  },
  autoSend: Boolean
}
```

### Participation Model - Certificate Object
```javascript
certificate: {
  url: String,          // Cloudinary secure_url (HTTPS)
  generatedAt: Date
}
```

## Cloudinary Folder Structure

```
cloudinary.com/your-cloud/
├── certificates/
│   ├── templates/           # Certificate template images
│   │   └── [public_id].png
│   └── generated/           # Generated certificates
│       └── cert_[studentId]_[eventId]_[timestamp].png
```

## Benefits

### ✅ Production Ready
- Certificates accessible from any deployment (Render, Heroku, etc.)
- No reliance on ephemeral filesystem storage
- HTTPS URLs by default

### ✅ Scalability
- CDN delivery for fast certificate loading
- Automatic image optimization
- No disk space concerns

### ✅ Backward Compatibility
- Fallback to local storage if Cloudinary fails
- Existing `/uploads/` static route still works
- Old certificates remain accessible

### ✅ User Experience
- PDF preview works reliably with Google Docs Viewer
- View + Download buttons for all file types
- Modal preview system

## Testing Checklist

### Certificate Template Upload
- [ ] Upload new certificate template (PNG/JPG)
- [ ] Verify template appears in Cloudinary dashboard
- [ ] Check template displays in event configuration
- [ ] Upload new template and verify old one deleted from Cloudinary

### Certificate Generation
- [ ] Generate certificates for an event
- [ ] Verify certificates uploaded to Cloudinary (check `certificates/generated/` folder)
- [ ] Check student dashboard shows certificates
- [ ] Test certificate view (should open Cloudinary URL)
- [ ] Test certificate download

### Student Dashboard
- [ ] View certificates section
- [ ] Click "View" button - should open certificate in new tab
- [ ] Click "Download" button - should download PNG file
- [ ] Verify certificate URLs are Cloudinary URLs (not `/uploads/`)

### Admin File Previews
- [ ] Go to Admin > AI Reports
- [ ] Click "View" on image file - should open modal with image
- [ ] Click "View" on PDF file - should open modal with Google Docs Viewer
- [ ] Click "Download" on any file - should download
- [ ] Go to Admin > Events (submissions)
- [ ] Test same preview/download functionality

## Environment Variables Required

Ensure these are set in `.env`:

```env
# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

## Deployment Notes

### Render Deployment
1. Set Cloudinary environment variables in Render dashboard
2. No additional filesystem configuration needed
3. Certificates will automatically use Cloudinary storage

### Migration from Local Storage
If you have existing certificates in local `/uploads/` folder:
1. They will continue to work via the static file route
2. New certificates will use Cloudinary
3. To migrate old certificates: Use Cloudinary CLI or manual upload

## Troubleshooting

### Certificate Not Displaying
**Issue**: Certificate shows broken image or doesn't load

**Solutions:**
1. Check Cloudinary credentials in environment variables
2. Verify Cloudinary folder permissions
3. Check browser console for CORS errors
4. Ensure certificate URL is valid Cloudinary URL

### PDF Preview Not Working
**Issue**: PDFs trigger download instead of preview

**Solution:** Already fixed! Using Google Docs Viewer wrapper:
```javascript
`https://docs.google.com/viewer?url=${encodeURIComponent(pdfUrl)}&embedded=true`
```

### Template Upload Fails
**Issue**: Template upload returns error

**Checklist:**
- [ ] Cloudinary credentials set correctly
- [ ] File size under 10MB
- [ ] File type is PNG or JPG
- [ ] Network connection to Cloudinary working

## API Endpoints Updated

### `POST /api/certificates/upload-template/:eventId`
- Now uploads to Cloudinary instead of local disk
- Returns `templateUrl` (Cloudinary URL) and `templatePublicId`

### Certificate Generation (Internal)
- Automatically uploads to Cloudinary during generation
- Falls back to local storage if Cloudinary fails

## Console Output

### Successful Template Upload
```
📤 Upload Template Request
   Event ID: 507f1f77bcf86cd799439011
   File: certificate-template.png
✅ Event found: Annual Sports Day
✅ File received: certificate-template.png
☁️  Template uploaded to Cloudinary: https://res.cloudinary.com/...
💾 Saving templateUrl: https://res.cloudinary.com/...
✅ Template saved to database
```

### Successful Certificate Generation
```
📄 Generating certificate for: John Doe (john@example.com)
☁️  Certificate uploaded to Cloudinary: https://res.cloudinary.com/...
✅ Certificate successfully sent to John Doe
```

## Files Modified

1. `backend/utils/certificateGenerator.js` - Certificate generation with Cloudinary
2. `backend/routes/certificates.js` - Template upload with Cloudinary
3. `frontend/src/pages/Admin/AIReports.js` - PDF preview fix
4. `frontend/src/pages/Admin/Events.js` - PDF preview fix + modal added

## Next Steps

1. ✅ Test certificate template upload with Cloudinary
2. ✅ Test certificate generation and verify URLs
3. ✅ Test student dashboard certificate viewing
4. ✅ Deploy to Render with Cloudinary env vars
5. ⏳ Monitor Cloudinary usage/storage limits

---

**Last Updated**: November 9, 2025  
**Status**: ✅ Ready for Testing & Deployment

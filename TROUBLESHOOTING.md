# 🔧 Camera Permission Troubleshooting Guide

## 🚫 "Camera Access Blocked" Error

If you see this error, your browser has denied camera permissions. Don't worry - it's easy to fix!

---

## ✅ Quick Fix for Chrome/Edge

### Step 1: Find the Camera Icon
Look at the **address bar** (where the URL is shown). You'll see one of these icons on the **LEFT side**:
- 🎥 **Camera icon** (if camera is mentioned)
- 🔒 **Lock icon** (for HTTPS sites)
- ⓘ **Info icon** (for HTTP sites)

### Step 2: Click the Icon
Click on the camera/lock/info icon. A small popup will appear.

### Step 3: Change Permission
In the popup, find "Camera" and change it from:
- ❌ **Block** → ✅ **Allow**

### Step 4: Refresh or Retry
- Either refresh the page (F5)
- OR click the **"🔄 Retry Camera Access"** button in the app

---

## 🛠 Alternative Method (Chrome Settings)

If the quick fix doesn't work, try this:

1. **Open Chrome Settings**
   - Click the three dots (⋮) in the top-right corner
   - Select **Settings**

2. **Navigate to Camera Settings**
   - Go to **Privacy and security**
   - Click **Site settings**
   - Click **Camera**

3. **Allow Your Site**
   - Look under "Blocked" section
   - If you see `localhost:8000` or your Netlify URL, click the trash icon to remove it
   - OR add it to the "Allowed" list

4. **Return to the App**
   - Go back to the PoseJack app
   - Refresh the page or click "Retry Camera Access"

---

## 🌐 HTTPS Requirement

**Important:** Browsers ONLY allow camera access on:
- ✅ **HTTPS** websites (secure)
- ✅ **localhost** / **127.0.0.1** (local testing)

They BLOCK camera on:
- ❌ **HTTP** websites (not secure)
- ❌ **File://** paths (local files)

### Solutions:
- **For Testing:** Use `http://localhost:8000` (working!)
- **For Production:** Deploy to Netlify (auto HTTPS)

---

## 🔍 How to Check Current Permission Status

### In Chrome/Edge:
1. Click the lock/camera icon in the address bar
2. Look for "Camera" in the permissions list
3. It should say "Allow" (not "Block" or "Ask")

### In Browser Settings:
1. Go to `chrome://settings/content/camera`
2. Check if your site is in the "Allow" list
3. Make sure it's NOT in the "Block" list

---

## 🎯 What the Updated App Does

The new version of PoseJack now:

1. ✅ **Explicitly requests** camera permission on load
2. ✅ **Shows a red warning card** if access is denied
3. ✅ **Provides step-by-step instructions** in the app
4. ✅ **Offers a retry button** after you grant permission
5. ✅ **Detects HTTP** and warns you to use HTTPS
6. ✅ **Auto-scrolls** to the warning so you can't miss it

---

## 💡 Still Not Working?

### Try These:
1. **Different Browser:** Try Firefox or Safari
2. **Incognito/Private Mode:** Sometimes extensions block camera
3. **Check Physical Camera:** Make sure your webcam is connected and working
4. **System Permissions:** On Mac/Windows, check if Chrome has system-level camera access
5. **Antivirus/Firewall:** Temporarily disable to test

### Windows Camera Privacy:
1. Open **Settings** → **Privacy** → **Camera**
2. Make sure "Let apps access your camera" is **ON**
3. Scroll down and enable for "Desktop apps"

### Mac Camera Privacy:
1. Open **System Preferences** → **Security & Privacy** → **Camera**
2. Check the box next to your browser (Chrome/Edge)

---

## 📞 Need More Help?

If you're still stuck:
1. Open the browser console (F12)
2. Look for error messages
3. The error will tell you exactly what's wrong
4. Common errors:
   - `NotAllowedError` → Permission denied
   - `NotFoundError` → No camera detected
   - `NotReadableError` → Camera in use by another app

---

## ✨ Success!

Once camera access is granted, you should see:
- ✅ Video feed showing your webcam
- ✅ Badge saying "✅ Model Ready" or "🏃 Running"
- ✅ Camera selector dropdown with your camera name
- ✅ No red warning card

Happy jumping! 🤸

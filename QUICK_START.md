# Quick Start Guide: Run Your Expense Tracker App

## ✅ Current Status
- Expo development server is RUNNING ✅
- Android SDK is installed ✅
- System images available ✅
- Need to create emulator ⚠️

---

## 🚀 FASTEST METHOD: Use Your Android Phone (30 seconds)

### Steps:
1. **Install Expo Go** from Google Play Store on your phone
   - https://play.google.com/store/apps/details?id=host.exp.exponent

2. **Find your computer's IP address**:
   - Open PowerShell and run: `ipconfig`
   - Look for "IPv4 Address" under WiFi (e.g., 192.168.1.100)

3. **Open Expo Go app** on your phone:
   - Tap "Enter URL manually"
   - Type: `exp://YOUR_IP_ADDRESS:8081` (replace YOUR_IP_ADDRESS)
   - Example: `exp://192.168.1.100:8081`

4. **App will load on your phone!** 🎉

---

## 💻 ALTERNATIVE: Use Android Studio Emulator

### Step 1: Open Android Studio
1. Launch **Android Studio** from Start Menu
2. If a project opens, close it (File → Close Project)

### Step 2: Create Virtual Device
1. Click **"More Actions"** → **"Virtual Device Manager"**
2. Click **"Create Device"** button
3. Select **"Pixel 5"** → Click **Next**
4. Select **Android 7.0 (Nougat) API 24** (already downloaded) → Click **Next**
5. Name it **"ExpenseTracker"** → Click **Finish**

### Step 3: Start the Emulator
1. In Device Manager, click the **Play ▶** button
2. Wait for emulator to fully boot (you'll see Android home screen)

### Step 4: Connect Expo
1. Go to your terminal where `npm start` is running
2. Press the **`a`** key (just the letter 'a')
3. Expo will detect the emulator and install the app

---

## 🔧 If Emulator Doesn't Start

### Option A: Use Existing Emulator (if you have one)
```powershell
# List available emulators
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -list-avds

# Start an emulator (replace NAME with actual name)
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd NAME
```

### Option B: Check Android Studio
1. Open Android Studio
2. Tools → Device Manager
3. See if any emulators exist
4. If yes, click Play to start it

---

## 📱 Quick Reference

### Your Expo Server Info:
- **Status**: Running ✅
- **Port**: 8081
- **Location**: `g:\Spring Projects\Expense Tracker Mobile App\ExpenseTrackerRN`

### Expo Commands (press in the terminal where npm start is running):
- `a` - Open on Android
- `r` - Reload app
- `?` - Show all commands
- `Ctrl+C` - Stop server

### To Find Your IP Address:
```powershell
ipconfig
```
Look for "IPv4 Address" under your WiFi adapter

---

## ⚡ RECOMMENDED NEXT STEP

**Use your physical Android phone** - it's the fastest way to test right now:

1. Install Expo Go from Play Store
2. Run `ipconfig` to get your IP
3. Open Expo Go → Enter URL manually → `exp://YOUR_IP:8081`
4. Done! 🎉

OR

**Open Android Studio** → Device Manager → Create Device → Start it → Press `a` in Expo terminal

---

Last Updated: 2025-12-23

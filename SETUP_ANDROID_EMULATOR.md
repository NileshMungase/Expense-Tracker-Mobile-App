# How to Setup Android Emulator for Expo App

## Current Status
- ✅ Android SDK is installed
- ❌ No Android Virtual Devices (AVDs) configured
- ✅ Expo development server is running

## Option 1: Use Physical Android Phone (RECOMMENDED - Fastest)

### Steps:
1. **Install Expo Go** from Google Play Store
   - Link: https://play.google.com/store/apps/details?id=host.exp.exponent

2. **Connect to Same WiFi**
   - Make sure your phone and computer are on the same WiFi network

3. **Open Expo Go App**
   - Scan the QR code from your terminal, OR
   - Tap "Enter URL manually" and enter the connection URL

4. **Find Your Connection URL**
   - Look in your terminal where `npm start` is running
   - The URL will be like: `exp://192.168.x.x:8081`
   - Or check your computer's local IP address

### To Find Your Computer's IP Address:
```powershell
ipconfig
```
Look for "IPv4 Address" under your WiFi adapter (usually starts with 192.168.x.x)

---

## Option 2: Create Android Emulator Using Android Studio

### Step 1: Open Android Studio
1. Launch **Android Studio**
2. If you see a project, close it (File → Close Project)
3. You should see the "Welcome to Android Studio" screen

### Step 2: Open AVD Manager
1. Click on **"More Actions"** or the three dots menu
2. Select **"Virtual Device Manager"** (or "AVD Manager")

### Step 3: Create New Virtual Device
1. Click **"Create Device"** button
2. **Select Hardware**:
   - Choose a device (recommended: Pixel 5 or Pixel 6)
   - Click **Next**

3. **Select System Image**:
   - Choose a system image (recommended: Latest Android version with Google APIs)
   - If not downloaded, click **Download** next to the version
   - Click **Next**

4. **Verify Configuration**:
   - Give it a name (e.g., "Pixel_5_API_33")
   - Click **Finish**

### Step 4: Start the Emulator
1. In AVD Manager, click the **Play (▶)** button next to your emulator
2. Wait for the emulator to boot up (first time may take a few minutes)

### Step 5: Connect Expo to Emulator
Once the emulator is running:
1. Go back to your terminal where `npm start` is running
2. Press **`a`** (lowercase 'a') in that terminal
3. Expo will automatically detect the emulator and install the app

---

## Option 3: Use Command Line to Create Emulator

### Prerequisites:
- Android SDK installed ✅
- System image downloaded

### Step 1: Download System Image
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\cmdline-tools\latest\bin\sdkmanager.bat" "system-images;android-33;google_apis;x86_64"
```

### Step 2: Create AVD
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\cmdline-tools\latest\bin\avdmanager.bat" create avd -n Pixel_5_API_33 -k "system-images;android-33;google_apis;x86_64" -d pixel_5
```

### Step 3: Start Emulator
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Pixel_5_API_33
```

### Step 4: In Expo Terminal
Press `a` to connect to the running emulator

---

## Troubleshooting

### "adb not recognized" Error
The Android SDK tools are not in your PATH. Use full paths:
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" devices
```

### Emulator Won't Start
1. Check if virtualization is enabled in BIOS
2. Make sure no other emulator is running
3. Try restarting Android Studio

### Expo Can't Find Emulator
1. Make sure the emulator is fully booted (you see the Android home screen)
2. Check ADB connection:
   ```powershell
   & "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" devices
   ```
3. Restart the Expo server: Ctrl+C, then `npm start`

### App Won't Load on Physical Device
1. Verify both devices are on the same WiFi
2. Check if your firewall is blocking port 8081
3. Try using your computer's IP address manually in Expo Go

---

## Quick Reference: Expo Commands

When `npm start` is running, press these keys **in that terminal**:
- **`a`** - Open on Android device/emulator
- **`i`** - Open on iOS simulator (Mac only)
- **`w`** - Open in web browser
- **`r`** - Reload app
- **`m`** - Toggle menu
- **`s`** - Switch connection type
- **`?`** - Show all commands

---

## Recommended Next Steps

**For immediate testing**: Use Option 1 (Physical Phone with Expo Go)
- Fastest setup
- Best performance
- Real device testing

**For development**: Set up Option 2 (Android Studio Emulator)
- Better for debugging
- Test different device sizes
- No need for physical device

---

Last Updated: 2025-12-23

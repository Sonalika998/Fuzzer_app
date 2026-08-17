# Fuzzer_app
# Fuzzer Project - Setup Guide

## How to Run This Project (Step by Step)

### Step 1: Open Terminal

- On Mac: Press `Command + Space`, type "Terminal", press Enter
- On Windows: Press `Windows + R`, type "cmd", press Enter

### Step 2: Go to Project Folder

```bash
cd fuzzer
# This takes you inside the project folder
```

### Step 3: Install pnpm (Package Manager)

```bash
npm install -g pnpm
# This installs pnpm globally on your computer
# You only need to do this once
```

### Step 4: Install All Required Packages

```bash
pnpm install
# This downloads and installs all the libraries the project needs
# Wait for it to finish (might take a few minutes)
```

### Step 5: Run the Project

```bash
pnpm dev
# This starts the development server
# Keep this terminal window open
```

### Step 6: Open in Browser

- Open your web browser (Chrome, Firefox, Safari, etc.)
- Go to: **http://localhost:3000**
- You should see the application running!

---

## Important Notes

✅ **Keep the terminal open** - Don't close it while using the app

✅ **To stop the server** - Press `Ctrl + C` in the terminal

✅ **To run again** - Just type `pnpm dev` in the terminal

---

## Common Problems & Solutions

### Problem: "pnpm: command not found"

**Solution:** Run `npm install -g pnpm` first

### Problem: "Port 3000 is already in use"

**Solution:** Run this instead: `pnpm dev -p 3001` (uses port 3001)
Then open: **http://localhost:3001**

### Problem: Packages won't install

**Solution:**

```bash
rm -rf node_modules
pnpm install
# This deletes old files and reinstalls everything fresh
```

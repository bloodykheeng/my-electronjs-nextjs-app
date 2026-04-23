Here’s your **updated, corrected, clean Markdown guide** with:

* ✅ fixed `electron-is-dev` issue (removed dependency)
* ✅ correct Electron production detection using `app.isPackaged`
* ✅ Windows **code-signing / symlink fix via Developer Mode**
* ✅ clearer structure
* ✅ ready for reuse / documentation / GitHub README 📘

You can copy this directly.

---

# 📦 Next.js + Electron Desktop App Setup Guide (Windows-Friendly)

Using:

* Next.js → frontend UI
* Electron → desktop wrapper
* electron-builder → creates `.exe`

This guide builds a **desktop installer from a Next.js app**.

---

# 1️⃣ Create Project

```bash
npx create-next-app@latest my-electron-app
cd my-electron-app
```

### What this does

Creates your Next.js frontend project.

---

# 2️⃣ Install Required Packages

```bash
npm install --save-dev electron electron-builder concurrently wait-on
```

### What each package does

| Package          | Purpose                                            |
| ---------------- | -------------------------------------------------- |
| electron         | Runs app as desktop window                         |
| electron-builder | Creates installer `.exe`                           |
| concurrently     | Runs Next.js + Electron together                   |
| wait-on          | Waits for Next.js server before launching Electron |

---

# 3️⃣ Configure Next.js Static Export

Edit:

```
next.config.js
```

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "export",
};

export default nextConfig;
```

### What this does

Builds frontend into static files:

```
/out
```

Electron loads this folder in production.

---

# 4️⃣ Create Electron Main Process File

Create:

```
electron/main.js
```

```js
const { app, BrowserWindow } = require("electron");
const path = require("path");

function createWindow() {
  const win = new BrowserWindow({
    width: 1000,
    height: 700,
  });

  if (!app.isPackaged) {
    // Development mode
    win.loadURL("http://localhost:3000");
  } else {
    // Production mode
    win.loadFile(path.join(__dirname, "../out/index.html"));
  }
}

app.whenReady().then(createWindow);
```

### Important Fix

We use:

```js
app.isPackaged
```

instead of:

```
electron-is-dev
```

This prevents runtime crash after packaging.

---

# 5️⃣ Fix ESLint for Electron Files

Edit:

```
eslint.config.mjs
```

Add:

```js
{
  files: ["electron/**/*.js"],
  rules: {
    "@typescript-eslint/no-require-imports": "off",
  },
}
```

Allows `require()` inside Electron files.

---

# 6️⃣ Add Test UI Page

Edit:

```
app/page.tsx
```

```jsx
export default function Home() {
  return (
    <main style={{ padding: 40 }}>
      <h1>Hello World 👋</h1>
      <p>Next.js inside Electron</p>
    </main>
  );
}
```

---

# 7️⃣ Update package.json Scripts

Add:

```json
{
  "main": "electron/main.js",
  "scripts": {
    "dev": "concurrently \"next dev\" \"wait-on http://localhost:3000 && electron .\"",
    "build": "next build",
    "dist": "npm run build && electron-builder"
  }
}
```

---

# 8️⃣ Run Development Mode

```bash
npm run dev
```

What happens:

| Service  | Runs           |
| -------- | -------------- |
| Next.js  | localhost:3000 |
| Electron | Desktop window |

---

# 9️⃣ Build Static Frontend

```bash
npm run build
```

Creates:

```
/out
```

Electron loads this folder in production.

---

# 🔟 Configure Windows Installer Build

Edit:

```
package.json
```

Add:

```json
{
  "build": {
    "appId": "com.myapp.desktop",
    "productName": "MyElectronApp",
    "files": [
      "out/**/*",
      "electron/**/*",
      "package.json"
    ],
    "win": {
      "target": "nsis",
      "sign": false
    }
  }
}
```

### What this does

| Setting     | Purpose                   |
| ----------- | ------------------------- |
| appId       | unique app identifier     |
| productName | installer name            |
| files       | what gets packaged        |
| nsis        | creates Windows installer |
| sign:false  | disables signing errors   |

---

# 1️⃣1️⃣ Enable Windows Developer Mode (IMPORTANT FIX)

If you see errors like:

```
EPERM: operation not permitted, symlink
```

Enable:

```
Settings → Privacy & Security → For Developers
```

Turn ON:

```
✔ Developer Mode
```

### Why this fixes it

Allows Windows to create **symlinks without Administrator privileges**, which `electron-builder` requires.

---

# 1️⃣2️⃣ Build Executable Installer

Run:

```bash
npm run dist
```

Output:

```
/dist/MyElectronApp Setup.exe
```

Installer ready ✅

---

# 📂 Final Project Structure

```
my-electron-app/
├── electron/
│   └── main.js
├── app/
│   └── page.tsx
├── out/
├── dist/
├── package.json
├── next.config.js
```

---

# ⚠️ Limitations of Static Export Mode

Because we used:

```js
output: "export"
```

Next.js features disabled:

❌ API routes
❌ Server-side rendering (SSR)

Supported:

✅ Static pages
✅ Client-side React logic
✅ Local storage
✅ Desktop-only workflows

---

# ✅ Dev vs Production Behavior

| Mode       | Loads          |
| ---------- | -------------- |
| Dev        | localhost:3000 |
| Production | out/index.html |

---

# ✅ Summary

This setup:

✔ Runs Next.js inside Electron
✔ Builds static frontend automatically
✔ Creates Windows installer
✔ Avoids runtime module errors
✔ Fixes Windows symlink issue via Developer Mode
✔ Disables signing problems

---

If you'd like next upgrade step, I can generate the **advanced version with built-in database + backend API inside Electron (no static-export limitation)** — that’s what production desktop SaaS apps usually use.

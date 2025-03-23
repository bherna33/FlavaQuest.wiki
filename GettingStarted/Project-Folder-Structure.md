## 📂 Root Directory (`project/`)
The main project folder contains all the source code, assets, dependencies, and configurations.

```
project/
│
├── src/                        # Source code directory
│   ├── app/                    # Main app
│   │   ├── (auth)/             # Authentication screens
│   │   ├── (tabs)/             # Tab bar for navigation
│   │   ├── +not-found.tsx      # Not found page
│   │   ├── _layout.tsx         # Entry point of app
│   │
│   ├── assets/                 # Images, fonts, and other media files
│   ├── components/             # Reusable UI components
│   └── global.css              # Tailwind CSS styles
│
├── package.json                # Package configuration and dependencies
└── ...                         # Other project configuration files
```

## 📂 `src/` (Source Code)
This directory contains the main application source code.

### 📁 `app/` (Main App Directory)
This follows a **file-based routing** system, where each folder represents a section of the app.

- **`(auth)/`** → Handles authentication-related screens (e.g., login, signup, forgot password).
- **`(tabs)/`** → Defines a tab-based navigation structure (e.g., bottom navigation bar).
- **`+not-found.tsx`** → A fallback "Not Found" screen for handling unknown routes.
- **`_layout.tsx`** → Serves as the entry point, defining global layout and navigation structure.

### 📁 `assets/` (Static Assets)
Stores images, fonts, and other static files.

### 📁 `components/` (Reusable UI Components)
Contains shared UI components like buttons, cards, and form inputs to promote reusability.

### 📄 `global.css` (Global Styles)
Contains **Tailwind CSS** styles for the entire app.

## 📂 Project Configuration Files

### 📄 `package.json`
Defines project dependencies and scripts, listing installed npm packages like React Native, Expo, and Tailwind.

### 📄 Other Configuration Files
- `tsconfig.json` → TypeScript configuration.
- `babel.config.js` → Babel settings for transpiling code.

---

## 🎯 Summary
This folder structure follows **modern React Native best practices** by:
- ✅ Using **file-based routing** with Expo Router.
- ✅ Keeping a **clean separation** of authentication, navigation, and components.
- ✅ Organizing **reusable components** into a dedicated folder.
- ✅ Using **global styles** via NativeWind CSS.

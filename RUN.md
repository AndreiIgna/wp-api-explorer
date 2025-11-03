# How to Run WordPress API Explorer

## Quick Start

1. **Install Dependencies** (if not already installed)
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   NODE_OPTIONS=--openssl-legacy-provider npm run serve
   ```

3. **Open in Browser**
   - Local: http://localhost:8080/
   - The animated landing page will be displayed at the root URL
   - Enter any WordPress site URL to explore its REST API

## Alternative: Add to package.json

You can add this to your `package.json` scripts section for easier access:

```json
"scripts": {
  "serve": "vue-cli-service serve",
  "serve:dev": "NODE_OPTIONS=--openssl-legacy-provider vue-cli-service serve",
  "build": "vue-cli-service build",
  "lint": "vue-cli-service lint"
}
```

Then run:
```bash
npm run serve:dev
```

## Build for Production

```bash
NODE_OPTIONS=--openssl-legacy-provider npm run build
```

## Why NODE_OPTIONS?

The `NODE_OPTIONS=--openssl-legacy-provider` flag is needed because:
- You're using Node.js v22
- The project uses older webpack/vue-cli versions
- This flag enables legacy OpenSSL provider for compatibility

## What You'll See

1. **Landing Page** (/) - Beautiful animated landing page with:
   - Hero section with gradient text
   - Floating cards animation
   - Features showcase
   - Interactive demo section
   - Stats counter
   - Call-to-action

2. **Explorer** (/explore/:host) - WordPress REST API explorer when you enter a site URL

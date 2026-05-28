# CaliSobr - Premium THC-Infused Beverages

A modern, responsive landing page for CaliSobr, showcasing premium THC-infused mocktails with zero alcohol and real ingredients.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm 9+

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/shanesimmons411-sketch/Drinkcalisobr.git
   cd Drinkcalisobr
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The site will open at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `dist/` folder.

### Preview Production Build

```bash
npm run preview
```

## 📦 Deployment Options

### ⭐ Option 1: Deploy to Vercel (Recommended)

**Fastest way to get your site live with automatic deployments.**

#### Step 1: Connect to Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New..."** → **"Project"**
3. Select **"shanesimmons411-sketch/Drinkcalisobr"** repository
4. Vercel automatically detects Vite settings
5. Click **"Deploy"** - your site is now live! 🎉

#### Step 2: Setup Automatic Deployments (Optional but Recommended)

For automatic deployments on every push to `main`:

1. In Vercel Dashboard → Go to your project **Settings** → **Tokens**
2. Create a new token and copy it
3. Go to GitHub → **Settings** → **Secrets and variables** → **Actions**
4. Add these secrets:
   ```
   VERCEL_TOKEN: <your-vercel-token>
   VERCEL_ORG_ID: <your-org-id-from-vercel-settings>
   VERCEL_PROJECT_ID: <your-project-id-from-vercel-settings>
   ```
5. The GitHub Actions workflow (`.github/workflows/deploy.yml`) will automatically deploy on push

**Your site URL:** `https://<project-name>.vercel.app`

---

### Option 2: Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and sign in with GitHub
2. Click **"Add new site"** → **"Import an existing project"**
3. Connect GitHub and select **Drinkcalisobr** repository
4. Build settings (should auto-detect):
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **"Deploy site"**

**Your site URL:** `https://<site-name>.netlify.app`

---

### Option 3: Deploy to GitHub Pages

1. Update `vite.config.js`:
   ```javascript
   export default defineConfig({
     base: '/Drinkcalisobr/',
     // ... rest of config
   })
   ```

2. Create `.github/workflows/gh-pages.yml`:
   ```yaml
   name: Deploy to GitHub Pages
   on:
     push:
       branches: [main]
   jobs:
     deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: 18
             cache: 'npm'
         - run: npm ci
         - run: npm run build
         - uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./dist
   ```

3. In GitHub → **Settings** → **Pages**, set:
   - Source: "Deploy from a branch"
   - Branch: `gh-pages`

**Your site URL:** `https://shanesimmons411-sketch.github.io/Drinkcalisobr`

---

### Option 4: Deploy with Docker (Advanced)

Create a `Dockerfile`:
```dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
RUN npm install -g serve
WORKDIR /app
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["serve", "-s", "dist", "-l", "3000"]
```

Build and run:
```bash
docker build -t calisobr .
docker run -p 3000:3000 calisobr
```

---

## 📁 Project Structure

```
Drinkcalisobr/
├── src/
│   ├── App.jsx           # Main landing page component
│   ├── main.jsx          # React entry point
│   └── index.css         # Global Tailwind styles
├── index.html            # HTML entry point
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite build configuration
├── tailwind.config.js    # Tailwind CSS configuration
├── postcss.config.js     # PostCSS configuration
├── vercel.json           # Vercel deployment config
├── .gitignore            # Git ignore rules
├── .github/workflows/    # GitHub Actions workflows
└── README.md             # This file
```

## 🎨 Tech Stack

- **React 18** - UI library
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful icon library
- **JavaScript ES6+** - Modern JavaScript

## 🔧 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start local development server (port 3000) |
| `npm run build` | Build for production (`dist/` folder) |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run linter |
| `npm run type-check` | TypeScript type checking |

## 🌐 Environment Variables

For local development, create a `.env.local` file:

```env
VITE_API_BASE_URL=https://api.example.com
VITE_ANALYTICS_ID=your-analytics-id
```

## 🚢 Deployment Checklist

- [ ] All dependencies installed (`npm install`)
- [ ] Build succeeds locally (`npm run build`)
- [ ] No console errors or warnings
- [ ] Environment variables set in deployment platform
- [ ] Domain configured (if using custom domain)
- [ ] Analytics/tracking configured
- [ ] SSL certificate enabled (auto-enabled on Vercel/Netlify)
- [ ] 21+ age gate implemented (for compliance)

## 🔐 Security & Compliance Notes

⚠️ **Important:** This product requires compliance with local cannabis regulations:
- Keep out of reach of children
- 21+ age verification recommended
- Do not advertise to minors
- Follow state/local THC labeling requirements
- Display prominent warnings

## 📊 Performance Optimization

The build is optimized for:
- ✅ Fast load times (Vite)
- ✅ Minimal bundle size (~40KB gzipped)
- ✅ Image optimization
- ✅ CSS purging (Tailwind)
- ✅ Code splitting

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit changes: `git commit -m 'Add your feature'`
3. Push branch: `git push origin feature/your-feature`
4. Open a Pull Request

## 📞 Support & Troubleshooting

### Build fails with "module not found"
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Port 3000 already in use
```bash
npm run dev -- --port 3001
```

### Vercel deployment fails
- Check that `vercel.json` is configured
- Verify Node.js version is 18+
- Check build logs in Vercel dashboard

## 📄 License

All rights reserved © 2026 CaliSobr™

## ⚖️ Legal

**21+ Only Product**
- Keep out of reach of children
- Do not drive or operate machinery
- Consult local regulations
- These statements have not been evaluated by health authorities

---

**Ready to go live? Start with Vercel for the best experience! 🚀**

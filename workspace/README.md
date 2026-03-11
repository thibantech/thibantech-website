# KasiPlek - Digital Tools for Township Ambition

This is a Next.js application built with Firebase App Hosting and Genkit.

## Account Management

### Signing Out
If you need to sign out of your current sessions in the terminal:

- **GitHub CLI:**
  ```bash
  gh auth logout
  ```
- **Firebase CLI:**
  ```bash
  firebase logout
  ```

### Switching to a Different GitHub Account (thibantech)

1. **Change the remote URL:**
   ```bash
   git remote set-url origin https://github.com/thibantech/kasiplek-website.git
   ```
   *(Note: Ensure you have created the repository `kasiplek-website` on the thibantech GitHub account first.)*

2. **Push your code:**
   ```bash
   git add .
   git commit -m "Initial commit to thibantech account"
   git push -u origin main
   ```

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```
2. Run the development server:
   ```bash
   npm run dev
   ```
3. Open [http://localhost:9002](http://localhost:9002) in your browser.

## Deployment via Terminal (CLI)

**Project ID:** `studio-3640049838-5bdc3`  
**Backend ID:** `studio`

```bash
firebase apphosting:rollouts:create studio --project studio-3640049838-5bdc3
```

<<<<<<< HEAD
# thibantech-website
=======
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

If you get a **403 Forbidden** error when pushing, it means your terminal is still using your old account credentials. Follow these steps:

1. **Log out of the current account:**
   ```bash
   gh auth logout
   ```
2. **Log in to the new account (thibantech):**
   ```bash
   gh auth login
   ```
   *Follow the prompts to authenticate via your browser or a code.*

3. **Change the remote URL:**
   ```bash
   git remote set-url origin https://github.com/thibantech/kasiplek-website.git
   ```
4. **Push your code:**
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
>>>>>>> 463887d (How do I sign out the current account?)

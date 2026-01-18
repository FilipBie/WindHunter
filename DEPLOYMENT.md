# How to Deploy WindHunter

You can publish this website for free using **Netlify Drop**. It takes about 2 minutes.

## Step 1: Prepare your files
Ensure you have the following files in your `WindHunter` folder:
- `index.html`
- `style.css`
- `script.js`
- `README.md`

## Step 2: Deploy to Netlify
1.  Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2.  Open your file explorer to `C:\Users\Filip\`.
3.  Drag and drop the entire `WindHunter` folder onto the Netlify page.
4.  Wait a few seconds for it to upload.

## Step 3: Success!
Netlify will give you a random URL (e.g., `silly-name-12345.netlify.app`).
You can click "Domain Settings" to rename it to something better (e.g., `windhunter-filip.netlify.app`).

## Option 2: GitHub Pages (Recommended)

I have already prepared the local files for you.

### 1. Create a Repository
1.  Go to [github.com/new](https://github.com/new).
2.  Name it `WindHunter`.
3.  Click **Create repository**.

### 2. Push Your Code
Copy and paste these commands into your terminal (I can run them if you provide the URL):

```bash
git remote add origin https://github.com/YOUR_USERNAME/WindHunter.git
git push -u origin main
```

### 3. Activate Pages
1.  Go to **Settings** > **Pages**.
2.  Under **Branch**, select `main`.
3.  Click **Save**.
4.  Your site will be online at `https://YOUR_USERNAME.github.io/WindHunter`!


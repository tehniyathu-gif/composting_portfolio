# Compositing Portfolio — Tehniyath Unnisa Begum

This repository powers the live Compositing & ComfyUI portfolio website via **GitHub Pages**.

> **Note:** Recruiters and visitors only see the live website (`https://<your-username>.github.io/compositing_portfolio_101/`) — never this README or the underlying files.

---

## How to Edit Your Website Manually

You do **not** need to edit `index.html` for normal updates. All text, video links, images, and projects live in **`portfolio-data.js`**:

1. **Add your Showreel:**
   Open `portfolio-data.js`, find `showreel.embedUrl`, and paste your Vimeo or YouTube embed link:
   ```js
   embedUrl: "https://player.vimeo.com/video/123456789"
   ```
2. **Add Before / After Images ("The Anatomy of the Illusion"):**
   Drop your two matching frames into `assets/images/` (for example, `shot01_before.jpg` and `shot01_after.jpg`), then update `anatomy` in `portfolio-data.js`:
   ```js
   beforeImage: "assets/images/shot01_before.jpg",
   afterImage: "assets/images/shot01_after.jpg"
   ```
3. **Update Any of the 7 Projects:**
   Drop thumbnails into `assets/images/` and update `title`, `category`, `description`, `thumbnail`, and `videoUrl` inside the `projects` list in `portfolio-data.js`.

---

## How to Publish Live on GitHub Pages

1. Create a new public repository on GitHub named **`compositing_portfolio_101`**.
2. Push this folder to GitHub:
   ```bash
   git remote add origin https://github.com/<your-username>/compositing_portfolio_101.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages → Build and deployment → Source**, and select **GitHub Actions**.
4. Within ~30 seconds, your live website will be published at:
   `https://<your-username>.github.io/compositing_portfolio_101/`

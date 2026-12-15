RUN NETA - INSTALL ON ANDROID AND IPHONE (PWA)

An install button needs the game to be served over HTTPS (it cannot work from a file on your phone).
Upload ALL files in this folder, keeping the "icons" folder, to any free static host:

  Netlify Drop : go to app.netlify.com/drop and drag this whole folder in. You get an https link in seconds.
  GitHub Pages : create a repo, upload these files, turn on Settings > Pages.
  Vercel / Cloudflare Pages : drag and drop or connect the repo.

Then share the link. Players open it on their phone:

  ANDROID (Chrome): tap the yellow "Install Run Neta" button, then Install.
  IPHONE (Safari): tap the yellow button, then follow the steps: Share > Add to Home Screen > Add.
                   (iOS does not allow a one-tap install, so the button shows the steps.)

Once installed, Run Neta opens full screen from the home screen and works offline.

Files: index.html (game + install button), manifest.webmanifest, sw.js (offline cache), icons/ (app icons).

# wtfnzvw

A BetterDiscord theme starter using the two supplied purple space images: a star field background and a moon overlay.

## Install a theme

1. In Discord, open **User Settings → BetterDiscord → Themes**.
2. Select **Open Themes Folder**.
3. Copy `themes/wtfnzvw.theme.css` into that folder.
4. Return to Discord and select **Load missing Themes** if needed, then enable `wtfnzvw`.

## Make the images load in Discord

The theme references the images from this repository using GitHub's raw file host. Create a public GitHub repository named `wtfnzvw` under your account, then replace `USERNAME` in the two image URLs at the top of the theme file with your GitHub username. Push this repository to GitHub. Discord can then fetch the images from GitHub instead of the blocked `ivgg.me` host.

The image links will have this form:

- `https://raw.githubusercontent.com/USERNAME/wtfnzvw/main/assets/moon.jpg`
- `https://raw.githubusercontent.com/USERNAME/wtfnzvw/main/assets/stars.jpg`

If BetterDiscord still blocks `raw.githubusercontent.com`, allow that domain in its blocked resources notice, fully quit Discord from the tray or Task Manager, and restart Discord.

## Publish on GitHub

Create a public repository named `wtfnzvw` without adding a README or other files. From this folder, run:

```powershell
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/wtfnzvw.git
git push -u origin main
```

Use your GitHub username in place of `YOUR-GITHUB-USERNAME`. The starter theme and images are in `themes/` and `assets/`.

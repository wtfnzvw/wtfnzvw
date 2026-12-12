# wtfnzvw

A starter repository for BetterDiscord themes.

## Install a theme

1. In Discord, open **User Settings → BetterDiscord → Themes**.
2. Select **Open Themes Folder**.
3. Copy a theme `.theme.css` file into that folder.
4. Return to Discord and select **Load missing Themes** if needed, then enable the theme.

The included `themes/wtfnzvw.theme.css` is intentionally self-contained and does not load external images, fonts, or stylesheets. BetterDiscord may block resources from untrusted domains. If you add assets later, host them on a trusted service (such as GitHub or GitLab) and use direct asset URLs. After allowing a blocked domain, fully quit Discord from the tray or Task Manager and restart it.

## Add another theme

Put each installable `.theme.css` file in `themes/`. Keep theme files self-contained when possible. Do not copy theme CSS from sources you do not trust.

## Publish on GitHub

Create a GitHub repository named `wtfnzvw`, then run these commands from this folder:

```powershell
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/wtfnzvw.git
git push -u origin main
```

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. GitHub will prompt you to sign in if needed.

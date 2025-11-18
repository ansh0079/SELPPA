# SELPPA - Netlify Deploy

This folder contains a ready-to-deploy static site for the SELPPA webpage.

Files:

- `index.html` — the site root (copied from your local SELPPA preview HTML).
- `netlify.toml` — basic Netlify config to serve `index.html` as a SPA fallback.

## Quick Deploy with Netlify Drop (Recommended - No CLI Required)

1. Go to: https://app.netlify.com/drop
2. Drag and drop the entire `selppa-netlify` folder onto the page
3. Netlify will publish a live URL instantly (e.g., `random-name-123456.netlify.app`)
4. You can customize the site name in Netlify settings after deployment

## Alternative: Netlify CLI (PowerShell)

If you prefer using the CLI:

```powershell
# Login to Netlify (opens browser)
netlify login

# Deploy from the selppa-netlify folder
netlify deploy --prod --dir=. --message "SELPPA initial deploy"
```

## Next Steps After Deployment

- **Custom Domain**: In Netlify dashboard → Domain settings → Add custom domain
- **Git Integration**: Push to GitHub and connect in Netlify for automatic deploys on changes
- **HTTPS**: Automatically enabled by Netlify
- **Forms**: Add `netlify` attribute to any forms for contact submissions

## Current Status

✅ Site is ready to deploy
✅ All content is complete (About, Programme, Leaders, Apply, Contact)
✅ Interactive consultant profiles are working
✅ Responsive design for mobile/tablet

Your SELPPA site is production-ready!

# Joan from Legal — landing page (beta)

A single static page. No build step, no dependencies.

```
index.html            the home page (styles and scripts are inline)
faq.html              FAQ: what Joan does and doesn't, data and security (linked from the footer)
assets/joan-logo.svg  logo, also used as the browser-tab icon
```

## Publish on GitHub Pages
1. Upload these files to the root of your repository (keep the `assets` folder).
2. In the repository go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Before launch
- The "Plan a pilot" form is not connected to an email service yet.
- Check with the team before going live: where the platform itself is hosted (FAQ 2), SSO / certifications / backups (FAQ 5), and how fast data is deleted after stopping (FAQ 7). The site now states these without the details.
- The "around 60% less time per review" figure (1.3) comes from early tests; update it after the pilot.
- The hero demo uses fictitious content (Northwind, Fabrikam, Contoso).

# Buddiez Holidays — Vercel Deployment

This is a simple static site. Deploy to Vercel using either the CLI or Git integration.

CLI deploy (one-time):

```bash
# install Vercel CLI if needed
npm i -g vercel

# from this project root
vercel
# or deploy production
vercel --prod
```

Git/GitHub deploy:

- Push this repo to GitHub, GitLab or Bitbucket and connect the repository in the Vercel dashboard.
- Vercel will automatically build and deploy from the default branch.

Files added for Vercel:

- vercel.json — static build config
- .vercelignore — ignore rules
- package.json — convenience scripts

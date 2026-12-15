# Passure KNA Passport Operations dashboard (Vercel)

A static dashboard plus one small API route. Your numbers are stored in a free
Upstash Redis database, so you can edit them from the live site every day.

## One-time setup (about 10 minutes)

1. Put this folder on GitHub (new repository, upload the files), or install the
   Vercel CLI (`npm i -g vercel`) and run `vercel` inside this folder.
2. On vercel.com choose Add New > Project, import the repository, and press Deploy.
3. Open the project, go to Storage > Create Database (or Marketplace), pick
   Upstash Redis (free plan), and connect it to this project. Vercel adds the
   KV_REST_API_URL and KV_REST_API_TOKEN variables for you.
4. Go to Settings > Environment Variables and add ADMIN_PASSWORD with a password
   only you know.
5. Go to Deployments and Redeploy so the new variables are picked up.

## Every day

1. Open your site and click Edit numbers.
2. Add today's row (date, reviewed, flagged, top flag reason) and today's tickets.
3. Click Save & publish and enter your password. Your boss sees it on refresh.

Your boss only needs the normal link. Without the password nobody can change the numbers.

## Files
- public/index.html: the dashboard
- api/data.js: reads and saves the numbers (password checked on save)

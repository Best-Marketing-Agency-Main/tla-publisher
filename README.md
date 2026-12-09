# tla-publisher

Builds and publishes The Landed Agency website from the client's GitHub repo (pawsitivelyneko/the-landed-agency-site) every 5 minutes.
`the-landed-agency-site-mirror` every 5 minutes. Cloudflare Workers Builds builds the mirror: `main` goes live on
www.thelandedagency.sg, every other branch is a preview on preview.thelandedagency.sg.

Secret `MIRROR_TOKEN`: a GitHub token that can read the client's repo and push to the mirror.
When the code moves to Grace (graceliongTLA), change the source line in `.github/workflows/mirror.yml`.

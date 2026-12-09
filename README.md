# tla-publisher

Copies The Landed Agency's website code from the client's GitHub (pawsitivelyneko/the-landed-agency-site) into
`the-landed-agency-site-mirror` every 5 minutes. Cloudflare Workers Builds builds the mirror: `main` goes live on
www.thelandedagency.sg, every other branch is a preview on preview.thelandedagency.sg.

Secret `MIRROR_TOKEN`: a GitHub token that can read the client's repo and push to the mirror.
When the code moves to Grace (graceliongTLA), change the source line in `.github/workflows/mirror.yml`.

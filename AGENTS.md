# AGENTS.md - geiger.games

## Summary
Website for Geiger (games studio). Old Jekyll site, due to be updated and refactored. Much content is out of date or placeholder.
Live at https://geiger.games (GitHub Pages). GitHub repo: geiger-io/geiger.games.

## Layout
- _config.yml, _layouts/, _includes/, _posts/ (news): Jekyll site
- css/, scripts and static files at the root; _site/ is build output
- Dockerfile, docker-compose.yml: local preview in Docker (see README.md)

## IMPORTANT: publishing today
GitHub Pages currently builds straight from `master`, so anything pushed or merged to `master` goes live immediately.
Until publishing is switched to a manual deploy workflow, nothing may be merged or pushed to `master` without the owner's approval.

## Deployment (owner rule)
- Merging to the main branch must never publish the site.
- Agents never deploy, publish, push to the publishing branch, trigger deploy workflows or change DNS or hosting settings.
- Publishing happens only through a Deploy card on the Kanban board. The owner approves it; then the operator deploys, checks the live site and attaches evidence (URL, HTTP status, screenshot) to the card.

## Rules
- Work on branches and open pull requests. Never push to master.
- Much of the content is placeholder or out of date. Never invent facts about the studio, games, people or dates: mark gaps clearly and block the card with a question.
- No new analytics, trackers or third-party scripts without owner approval.
- Never commit secrets, API tokens or .env files.
- Report with evidence: commands run, build output, screenshots of changed pages at 375 px and 1280 px wide.
- UK English. No em dashes.

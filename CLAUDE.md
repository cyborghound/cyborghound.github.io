# CLAUDE.md

Personal tech/security blog, built with Jekyll and the **Chirpy** theme and deployed to GitHub Pages at <https://cyborghound.github.io>. The owner writes to Claude in Dutch, so answer in Dutch. Posts themselves are written in English.

## The blog must keep working

This is the top rule. Every change, including dependency updates, is only finished when the live site still builds, deploys and serves. Never merge something that makes Chirpy, Jekyll or the pipeline fail just to get a version number up.

### Compatibility constraints

| What | Constraint | Where it is set |
| ---- | ---------- | --------------- |
| Theme | `jekyll-theme-chirpy ~> 7.5` (resolves to the newest 7.x) | `Gemfile` |
| Ruby | Must satisfy Chirpy's `required_ruby_version`, currently `~> 3.1`: Ruby 3.x is fine, **Ruby 4 is not** | `ruby-version` in all three jobs of `.github/workflows/pipeline.yml` |
| Jekyll | `~> 4.3` (Chirpy dependency) | via the theme |
| `ruby/setup-ruby` | The pinned action version must know the `ruby-version` used, otherwise setup fails with `Unknown version` | `.github/workflows/pipeline.yml` |
| Renovate | Ruby is held `< 4` | `renovate.json` |

There is no `Gemfile.lock`, so every CI run resolves gems fresh against the newest allowed versions.

Before changing the Ruby version, the theme version, or the Renovate Ruby rule, check what Chirpy currently requires:

```bash
v=$(curl -s https://rubygems.org/api/v1/versions/jekyll-theme-chirpy/latest.json | python3 -c 'import json,sys;print(json.load(sys.stdin)["version"])')
curl -s "https://rubygems.org/api/v2/rubygems/jekyll-theme-chirpy/versions/$v.json" \
  | python3 -c 'import json,sys;d=json.load(sys.stdin);print(d["version"],"ruby",d["ruby_version"]);[print(" ",r["name"],r["requirements"]) for r in d["dependencies"]["runtime"]]'
```

When a Chirpy release supports Ruby 4, the `< 4` rule in `renovate.json` and this table can be updated together. A major Chirpy upgrade (8.x) needs its upgrade notes read first, because it can require `_config.yml` or layout changes.

## Before merging

1. Run markdownlint exactly as CI does and fix every finding:

   ```bash
   npx --yes markdownlint-cli "**/*.md" --ignore node_modules --ignore vendor --ignore _site
   ```

2. All six required checks must pass: Markdown Lint, CodeQL Security Scan (javascript), CodeQL Security Scan (ruby), k6 Load Testing, Playwright E2E Tests, Build Site.
3. The `main` ruleset is **strict**: a PR must be up to date with `main`. When several PRs are waiting, update, test and merge them **one at a time**. A PR that is behind gives the misleading error "6 of 6 required status checks are expected".
4. If a failing check says nothing useful, read the job log (`gh api repos/<owner>/<repo>/actions/jobs/<id>/logs`). The real cause is often in a setup step, not in the tests.

## After merging: verify the live site

A merge is not done until all of these hold:

- The `Pipeline` run on `main` is green, **including** "Deploy to GitHub Pages".
- <https://cyborghound.github.io> returns HTTP 200.
- The newest post (or the page that changed) returns HTTP 200 at `/posts/<slug>/`.

## Dependency updates (Renovate)

- Renovate opens at most 10 PRs. When that many are stuck, it stops creating new ones, including security updates. Keep the queue clear; check the Dependency Dashboard issue for rate-limited updates.
- Patch and minor updates automerge. Major updates need a manual check that the build, Playwright tests and live site still work.
- When two Renovate PRs conflict (for example a digest PR and a major PR for the same action), take the change over in one PR and close the other with a comment saying which PR replaces it.

## Writing posts

- File: `_posts/YYYY-MM-DD-slug.md`. URL: `/posts/<slug>/`.
- Front matter: `layout: post`, `title`, `date` (with timezone, e.g. `+0100`), `categories`, `tags`, `toc: true`, `comments: true`, `image.path` under `/assets/img/headers/`. Add `mermaid: true` when the post has diagrams.
- Use Chirpy prompts (`{: .prompt-info }`, `.prompt-tip`, `.prompt-warning`, `.prompt-danger`) for callouts. Mermaid diagrams use the dark `themeVariables` block from the existing Keycloak posts.
- Put a `## Sources` list with links at the end of research-based posts.

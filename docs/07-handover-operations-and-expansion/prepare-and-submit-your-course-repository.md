# Prepare and Submit Your Course Repository

## Goal
A public repository whose README runs the project from a fresh clone and links every module's evidence, with tags module-01 to module-07, an evidence file with all five headings for every exercise, no leaks reported by gitleaks, and its URL submitted. The work is pushed to your public forward-deployed-engineering-in-practice GitHub repository, with docs/07-handover-operations-and-expansion/prepare-and-submit-your-course-repository.md covering the goal, steps, commands, results and observations and the module tagged module-07.

## Steps taken
1. Updated README.md with contents, prerequisites, the three check commands and a module table.
2. Ran the tag check and evidence heading check.
3. Confirmed .gitignore covers local .env files and ran gitleaks.
4. Went on Github and followed only the README to check every link, table and diagram on GitHub.
5. Wrote prepare-and-submit-your-course-repository.md (this file).
6. Committed, pushed and tagged module-07.
7. Confirmed the repository is public in a private browser window and submitted the URL.

## Commands
~~~bash
git ls-remote --tags origin 'module-*'

for f in docs/[0-9][0-9]-*/*.md; do
  for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
    grep -q "^$h" "$f" || echo "$f is missing: $h"
  done
done

gitleaks git .

# Stage files from UI
git commit -m "07-handover-operations-and-expansion: prepare and submit your course repository"
git push origin main
git tag module-07
git push origin module-07
~~~

## Results

### Tag check output (haven't committed 7 yet)
~~~
94b0d4bb8de2c90212b0b8f9cead827f5c14dbd4        refs/tags/module-01
7db41304012841656a9c41e5f7511f0828e9c8ec        refs/tags/module-02
01caa9694b68bd70aeadb36ba3298fb008a7ca5a        refs/tags/module-03
66ac8d16a4ea2e27aa04547d781f3c7f6fc9484e        refs/tags/module-04
1eb05e95308132593209ececfc63d26c6c7e5b15        refs/tags/module-05
3fd90c0325c52feb9b88f7d7705e52aa4f3fcd5c        refs/tags/module-06
~~~

### Heading check output
Blank since there were no missing items

### gitleaks output
~~~
    ○
    │╲
    │ ○
    ○ ░
    ░    gitleaks

2:39PM INF 17 commits scanned.
2:39PM INF scanned ~104439 bytes (104.44 KB) in 55.4ms
2:39PM INF no leaks found
~~~

### Hardest thing for a reviewer to follow, and the fix
Earlier documents use different names for the same roles because the course wrote them that way and I ended up getting confused myself on which one was the correct one. So I just went along with whatever role was named in that specific module. I added a Role names section in the [Handover pack](../handover-pack.md) to help clear it up some, but it's still confusing and I didn't want to choose the incorrect one when trying to fix it so I just left it. This is something I would determine early on in the discovery in a real scenario. 

### Public check
Repo is public at `https://github.com/AmyLeighEddins/forward-deployed-engineering-in-practice`

## Observations

### Surprises
Surprised by the need of a Prerequisites and Using this repo when there's not much to it yet. 

### Follow-ups
Discuss with my coach

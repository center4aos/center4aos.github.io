# CAOS website (caos.org)

Jekyll site for the Center for Accessibility and Open Source. The repo is
`center4aos/center4aos.github.io` (it was renamed from `caostest`; the local
folder still has the old name). GitHub Pages serves **`main` as the live,
public caos.org**.

The maintainer reviews every change before it is published, including with a
real screen reader.

## Sources of truth

- **`CAOS Site Requirements.md`** is the design spec. Check it before relying
  on memory for any design decision. It is excluded from the Jekyll build.
- Reuse the layout's existing front-matter keys rather than adding new layout
  hacks: `heading`, `nav_title`, `hide_description`, and
  `initial_focus: title`.
- The theme is minima 2.5.1. It has no dark skin, so `skin: auto` does nothing.

## Workflow (one PR per issue)

1. Create a branch from an up-to-date `main`.
2. Build and check the change in the local preview. The `.claude/launch.json`
   config is `jekyll-serve` on port 4010, writing to `_site_preview`.
3. The maintainer reviews it locally. **Commit, push and open the PR only when
   the maintainer says so.**
4. Wait for the maintainer to say "merged" before starting the next issue.
5. After the merge: check out `main`, pull, run `git fetch --prune`, delete the
   local branch, and confirm with
   `gh api repos/center4aos/center4aos.github.io/pages/builds/latest` that the
   Pages build shows `built`.

Never push to `main` directly. Never switch the Pages source branch, because
whatever branch Pages serves becomes the live public site. If a Pages deploy
fails with a generic transient error, `POST .../pages/builds` again. Do not
re-run the workflow, because it gets stuck in the queue.

If a fix tests well in the accessibility tree but fails in real screen-reader testing,
roll it back with `git revert` (no history rewriting) and file an issue rather
than continuing to guess.

## Issues and PRs

- Body sections: **Summary**, **Scope** (bullets), **Dependencies**, **Test
  plan**, **Verified locally** (the checks actually run: build output,
  accessibility-tree snapshots, screenshots), and **Reference**.
- **Reference** cites a section of `CAOS Site Requirements.md` only if that
  section really exists. Otherwise it cites the issue.
- **AI attribution goes in one place only: the end of each PR description.**
  End every PR body with a horizontal rule and the line
  `Co-created with Claude`. Nothing else: no `Co-Authored-By` trailer on
  commits, no "Generated with Claude Code" line, and no attribution in issues
  or comments. This applies to every center4aos repo. Earlier commits and PRs
  keep whatever they already have; don't rewrite them.
- `gh pr edit` fails here with a Projects (classic) deprecation error. Edit PR
  bodies with
  `gh api -X PATCH repos/center4aos/center4aos.github.io/pulls/N -F body=@file`.

## Writing site content

- Always capitalize **Deaf**, for example "Deaf and hard of hearing". Never
  write lowercase "deaf".
- Write every internal link with the `relative_url` filter:
  `{{ "/path/" | relative_url }}`. Never hardcode the base URL or use a bare
  root-relative path, and never put the base URL inside the filter's argument.

## Verifying accessibility

- Test the real behavior and don't assume it from documentation. Use the
  browser's accessibility tree, not only screenshots, for anything a screen
  reader depends on: headings, landmarks, focus and link names.
- All colors must pass WCAG AA. Burnt Orange is never used as text on Pastel
  Azure.

## Commands that need a secret

When a command needs a value only the maintainer has, such as a key or token,
prompt for it with `Read-Host`. Never use an inline placeholder.

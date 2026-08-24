# Publishing this wiki (not a wiki page — delete or exclude when publishing)

This branch (`wiki` in `hi_class_pub_devel`) holds the rebuilt hi_class wiki, written for the
next public release (devel `hi_class` @ 1fb224c2 or later: shooting fix, smg precision
defaults, Brans–Dicke attractor IC, cccg_exp, beyond-Horndeski models — all 16 example
inis run out of the box).

The live wiki is the git repository `git@github.com:hiclass-code/hi_class_public.wiki.git`
(branch `master`). Pushing there publishes instantly; there is no PR/review step.

## Release-day steps

1. Update the version line on `Home.md` ("hi_class v3 (built on CLASS v3.3.4)") to the
   chosen release tag, and re-check the model pages against any last-minute model changes.
2. Remove this file from the tree (`git rm PUBLISHING.md && git commit`).
4. Publish, replacing the old wiki wholesale (deletions of the 2017 pages included):

   ```bash
   git push git@github.com:hiclass-code/hi_class_public.wiki.git wiki:master --force
   ```

5. Afterwards, consider adding a hi_class section + wiki link to the public repo's
   `README.md`/`README.rst` (currently stock CLASS text with no wiki links).

## Notes

- The force-push discards the old wiki history from the branch (GitHub keeps unreachable
  commits only for a while). The last pre-rebuild state is commit `cd6626f` (after the
  2026-08-20 link hot-fix). If the 2017 pages should stay recoverable, tag that tip
  before publishing, from a clone of the wiki repo:
  `git push git@github.com:hiclass-code/hi_class_public.wiki.git cd6626f:refs/tags/wiki-2017-archive`
- `Extending-hi_class.md` cites devel commit `31382d65` (the cccg worked example). If the
  devel→public release rewrites history (squash/rebase), update that hash to the
  corresponding public commit.
- All internal links in these pages are relative, so the wiki works unchanged under any
  future repository owner/name.
- `Covariant-theories.md` is the only page with LaTeX (`$$` blocks: the Horndeski and GLPV
  Lagrangians, M*²). GitHub renders these with KaTeX in wikis as well as in Markdown files,
  and every block was checked against KaTeX before committing — but the live wiki is the
  first place they render for real, so look at that section once after publishing.

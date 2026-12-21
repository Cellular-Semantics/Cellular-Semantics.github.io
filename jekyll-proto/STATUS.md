# Jekyll migration prototype — status

**Branch:** `jekyll-prototype` of `Cellular-Semantics/Cellular-Semantics.github.io`
**Worktree:** `/Users/do12/Documents/GitHub/cs-jekyll-proto` (main checkout is untouched)
**Template:** [sbryngelson/academic-website-template](https://github.com/sbryngelson/academic-website-template)
**Last updated:** 2026-12-21

## Why this exists

The live site is Hugo + Doks. Doks is a documentation theme being used as a
group site, and it no longer builds on current Hugo (`"getjson" is not a valid
cache name` on 0.172.2; CI pins 0.131.0). This is a prototype of the
alternative, not a decision.

## Run it

```sh
export PATH="/Users/do12/.homebrew/Library/Homebrew/vendor/portable-ruby/current/bin:$PATH"
bundle install          # first time only
bundle exec jekyll serve
```

Homebrew's own Ruby will not install on this machine (the 21-character
`/Users/do12/.homebrew` prefix defeats bottle relocation, so it tries to
compile LLVM). Use the vendored portable-ruby above.

## State

Builds clean. 21 pages. No broken internal links; all 83 external links
return 200.

- All project pages, privacy and both blog posts ported from Hugo by
  `evo_exo/scripts/site-migration/port_content.py`.
- Publications: 82 entries, strict date order, generated from ORCID by
  `orcid_to_bib.py`, redundant preprints removed.
- Curated paper -> resource links in `_data/pub_links.yml` (see its header for
  the rule on what may be linked).
- `/team/` and `/team/projects/` section indexes added; Hugo generates these
  and Jekyll does not.

## TODO

1. **Contact email** — `_config.yml` is deliberately blank. Confirm the public
   address before launch. (An earlier draft had a fabricated one.)
2. **David's headshot** — not in the repo; point at the right file.
3. **Home page figures** — the "Cell types in place" section is scaffolded with
   a TODO comment. The four evidencell figures (AD, TRN, Purkinje, dLGN), each
   with a CL term and ABC Atlas deep link, need re-exporting from the slides.
   The originals were lost.
4. **Skills page** — still describes the manual `claude plugin` install. Should
   emphasise `uvx cs-plugin add` / `sync`.
5. **BGO repo link** — `pub_links.yml` points the basal ganglia paper at
   `Cellular-Semantics/hmba_basal_ganglia_ontology`. DOS asked for the "BG
   taxonomy" repo; confirm whether one of the `brain-bican/basal_ganglia_*`
   repos was meant instead.
6. **Dedupe** — the 0.75 title-similarity threshold misses preprints retitled
   in review (two cases in 2026 alone). Consider matching on author overlap
   plus year.

## Lost in the scratchpad wipe, rebuilt from the transcript

Everything above was recreated. Not recovered: the exact hand-written prose in
the evidencell/skills page additions, and the figure images.

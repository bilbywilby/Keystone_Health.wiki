# How to Update This Wiki

This wiki is sourced from `docs/wiki/` in the Keystone repo.

## Safe update workflow
1. Edit files in `docs/wiki/`.
2. Run checks:
   ```sh
   TMPDIR=/data/user/0/ai.antigem/files/usr/tmp/opencode PYTHONDONTWRITEBYTECODE=1 sh scripts/run_all_checks.sh
   ```
3. Preview sync (dry run):
   ```sh
   sh scripts/sync_wiki.sh --dry-run
   ```
4. Publish wiki (when auth is configured):
   ```sh
   sh scripts/sync_wiki.sh
   ```

## Rules
- Keep pages plain-language and user-friendly.
- Add APA-style hyperlinks for official sources.
- Keep the footer/navigation/safety note.
- Do **not** paste private info (SSN/full DOB/account numbers).
- Do **not** run broken scaffold scripts that write empty pages or overwrite real content.
- Prefer small, verified changes.

## References (APA-style hyperlinks)
- GitHub Docs. (n.d.). *About wikis*. https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis
- Git SCM. (n.d.). *git-bundle documentation*. https://git-scm.com/docs/git-bundle

*Last reviewed: 2026-12-26.*

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See links above. Last reviewed: 2026-12-26.

# Vendoring notes — dberzan/hallmark

This is a **patched vendored fork**, not a contribution fork. It exists so the skill installs as a
Claude Code plugin and appears in Settings → Capabilities → Plugins.

## Frozen at

Upstream `Nutlope/hallmark` @ `aeb42fb354ff4efa36ab475773a082315a3af2ce` — the commit vetted on
2026-07-15 (`~/.claude/security/vet-reports/ledger.md`, verdict SAFE).

**This fork was deliberately reset back to that commit.** At fork time upstream HEAD had already
moved on to `13ac0ec7e148`, which no vet has examined. Taking the newer code would have installed
something nobody reviewed, so the fork was reset to the vetted commit instead. Upstream's newer
commits are reachable via the `up` remote but are not merged.

## Patches applied on top of the vetted commit

1. `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — **added**. Upstream ships no
   Claude manifest of any kind, so without these the repo cannot be installed as a plugin at all.
2. `skills/hallmark/SKILL.md` — added `disable-model-invocation: true` to the frontmatter. The skill
   is reachable as `/hallmark` but is never auto-invoked and contributes **zero tokens** to the
   per-turn skill listing. This is deliberate: once a skill is provided by a plugin, `skillOverrides`
   in settings no longer applies to it, so the frontmatter flag is the only remaining lever and has
   to be set here.

Nothing else in the vetted tree was modified. The skill body is byte-identical to what was vetted and
to the flat copy it replaces.

## Taking an upstream update

Never fast-forward this fork. Re-vet the new upstream commit through `security:install-guard` first,
then replay the two patches above on top of it, then bump `pinned_sha` in
`~/.claude/security/vendored-forks.json`.

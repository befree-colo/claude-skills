# my-writing-style skill

A Claude skill that drafts emails, messages, docs and cover letters in your own voice, using a profile built from your real writing, and refines that profile from your feedback on each draft.

## How it's split

- `SKILL.md`: how Claude applies the profile and updates it from feedback. Generic, safe to share.
- `profile.md`: your actual voice profile (habits, typical phrases, sample lines). **Git-ignored**, because it's built from your personal writing.
- `profile.example.md`: the structure of a profile, as a starting point.

## Requirements

- No connectors are required.
- To build a profile, use Claude's built-in `setup-writing-style` skill (if your account has it), or copy `profile.example.md` to `profile.md` and fill it in from a few samples of your own writing.

## Setup

1. Create `profile.md` as above.
2. Add this folder (with your `profile.md`) as a skill.

When you give feedback on a draft, Claude updates `profile.md` and hands you a new `.skill` package to save, since the skill has more than one file.

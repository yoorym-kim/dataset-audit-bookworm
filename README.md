[🔗 한국어 README 바로가기 ->](README.ko.md)

# 🐛 Dataset Audit Bookworm

> Before you hit train, shall we look through the stacks first? Wiggle wiggle~ - Inkworm (먹물)

When a model scores strangely, half the time the culprit is the data, not the code. The same image sits in both train and val, a torn file hides in a folder, or one class fills the whole shelf.
So a small dataset inspector now lives in your terminal.

- 🐛 **Inkworm** (먹물, "Meongmul"), the bookworm inspector. It crawls through the stacks (your dataset), checking each book (file) one by one.
- Classes are shelves, duplicates are the same book twice, leakage is exam papers slipped into the textbook, broken files are torn books.

It is a [Claude Code](https://claude.com/claude-code) skill + agent plugin. It does not just throw a report at you: it asks at every step and explains why.

> The skill and the agent speak Korean (haeyo-che). The README is bilingual, the inspector is not.

## How it goes

The `/dataset-audit` skill talks with you in the main conversation. The heavy measuring is done by the `dataset-auditor` agent.

| Step | What happens | What you do |
|:---:|---|---|
| 1 | Inkworm says hello | - |
| 2 | Confirms the purpose. Things it can read from folders and `README` are confirmed, not asked | Answer only the blanks |
| 3 | Explains the 7 audit criteria and why they matter | Pick the areas to check |
| 4 | Measures 2-3 areas at a time. Stops and explains when something is wrong | Continue, dig deeper, or stop |
| 5 | Summary report (P0 critical, P1 important, P2 note) | - |
| 6 | Numbers each proposed fix and asks for approval | Pick numbers, then confirm once more |

- One question at a time, 2-4 options, the recommended answer first.
- Every step starts with a progress line such as `[■■□□□□] 2/6`.

## Audit areas

| # | Area | What it checks |
|---|---|---|
| 1 | Structure | `train/val/test/<class>` layout, same class folder names across splits |
| 2 | Integrity | 0-byte files, unreadable images, extension mismatch |
| 3 | Balance | Counts per class and per split |
| 4 | Duplicates and leakage | Exact duplicates by hash, cross-split duplicates (train, val, test) |
| 5 | Labels | (detection) image-label pairs, class ids, coordinate range |
| 6 | Statistics | Resolution and aspect ratio distribution |
| 7 | Ethics and legal | Personal data such as faces, source records |

> Leakage means validation data got mixed into training data and inflated the score. That is how you get a model that scores high and still fails in practice.

## Example

```text
                   \ /
    ,-.  ,-.  ,-. ,-----.
   (   )(   )(   )( ^_^ )
    `-'  `-'  `-' `-----'

   Inkworm: I'll go through the stacks one page at a time! Wiggle wiggle~   (shown in Korean)
```

```text
[■■■■□□]  4/6  Measuring

### Areas 2 and 4
| Area | Verdict | Key finding |
|---|---|---|
| 2 Integrity | Problem | one 0-byte file, one unreadable file |
| 4 Duplicates / leakage | Warning | one exact duplicate pair inside train, 0 cross-split duplicates |

Inkworm: Oh no, two torn books! They would crash loading or become fake samples.
```

> The table above comes from a fake dataset with planted defects, used to show the format.

## Install

Requires [Claude Code](https://claude.com/claude-code). Run inside it:

```
/plugin marketplace add yoorym-kim/dataset-audit-bookworm
/plugin install dataset-audit-bookworm@dataset-audit-bookworm
```

Open a new session, then:

```
/dataset-audit <path to your dataset folder>
```

Plugin skills may be shown with the plugin name as a prefix. Look for `dataset-audit` in the `/` list. Without a path, it looks nearby and lets you pick.

### Copy the files instead

You can skip the plugin and copy two files.

| File | Global | Per project |
|---|---|---|
| `agents/dataset-auditor.md` | `~/.claude/agents/` | `<project>/.claude/agents/` |
| `skills/dataset-audit/SKILL.md` | `~/.claude/skills/dataset-audit/` | `<project>/.claude/skills/dataset-audit/` |

## Safety

- Without approved numbers, no file is changed.
- Nothing is deleted. Files are **moved** to `_quarantine/` and the original location is written to `manifest.txt`, so it can be undone.
- The agent does not remember between calls. The skill sends the target paths and the action for every approved number each time, and the agent refuses to apply without that definition.
- You can call the agent on its own. Called without `영역:` or `승인:`, it audits all 7 areas read-only and only returns a report.

## Limits

- Hashes catch **identical files** only. Near-duplicates (resized or re-encoded copies) are not caught.
- What is inside an image (mislabeled content, whether a face appears) is only suspected from file names, folder names and statistics. A human must confirm.
- Anything not checked is marked "not checked" in the report.

## License

[MIT](LICENSE)

☕ If Inkworm helped, and we meet some day, buy me a coffee. Entirely optional.

---
name: freecad-backup
description: Create a versioned backup copy of the current FreeCAD document in the same directory (e.g. ProjectName_v3.FCStd), as a manual checkpoint — since execute_code-driven edits don't touch FreeCAD's own undo stack, this is the only real rollback point available. Use when the user asks to "backup", "save a version", "make a checkpoint", or similar. Manual trigger only — never create a backup without the user asking or confirming; periodically suggest one at natural checkpoints instead (see "When to suggest" below).
---

# FreeCAD versioned backup

Copies the live FreeCAD document to a new, incrementally-numbered file in the same directory,
leaving the original working file untouched and open. This is a snapshot/checkpoint mechanism,
distinct from the ordinary `doc.save()` reminder in `CLAUDE.md`'s FreeCAD MCP section — that
saves the live file in place (no history kept); this skill keeps a separate numbered copy you
can go back to.

## Trigger — manual only

**Never invoke the copy step without the user explicitly asking or confirming.** This skill is
manual-trigger by design (the user's choice, not autonomous). It's fine — expected, even — to
*ask* the user whether they want a backup (see "When to suggest" below), but asking is not the
same as doing it; only run the actual copy after they say yes.

## Procedure

1. **Save the live document in place first**, so the backup captures the current state, not a
   stale one:
   ```python
   import FreeCAD as App
   doc = App.ActiveDocument
   doc.save()
   ```
   If the document has never been saved (no `FileName` yet), that has to be resolved first
   (`doc.saveAs(path)`) — a backup of an unsaved document doesn't make sense.

2. **Find the document's current file path and directory**, and derive the *original* base name
   (the name without any `_vN` suffix — always version off the original, not off the most recent
   backup, so numbering doesn't drift into `_v1_v2` chains):
   ```python
   import os
   path = doc.FileName                      # e.g. C:/.../MotorControlCase.FCStd
   directory, filename = os.path.split(path)
   base, ext = os.path.splitext(filename)    # base = "MotorControlCase", ext = ".FCStd"
   ```

3. **Scan the same directory for existing backups** matching `<base>_v<N><ext>`, find the
   highest `N` present, and use `N + 1` for the new one (start at `v1` if none exist yet):
   ```python
   import re
   pattern = re.compile(re.escape(base) + r"_v(\d+)" + re.escape(ext) + r"$", re.IGNORECASE)
   existing = [int(m.group(1)) for f in os.listdir(directory) if (m := pattern.match(f))]
   next_version = max(existing, default=0) + 1
   backup_name = f"{base}_v{next_version}{ext}"
   backup_path = os.path.join(directory, backup_name)
   ```

4. **Copy (not move) the file** to the new versioned name, in the same directory:
   ```python
   import shutil
   shutil.copy2(path, backup_path)
   print(f"Backup created: {backup_path}")
   ```
   `copy2` preserves metadata and leaves the original live file exactly as it was — the open
   document keeps pointing at the original path, not the backup.

5. **Confirm the result to the user**: report the new backup filename/path, and make clear the
   currently-open document is unaffected (still the original, not the backup).

## When to suggest (not auto-create)

Since the trigger is manual, proactively *ask* — don't silently create — a backup at natural
checkpoints, e.g.:
- after a feature/fix is confirmed working (the same moments `CLAUDE.md` already flags for a
  plain `doc.save()`),
- before starting a risky or exploratory change,
- when a solid chunk of unbacked-up work has accumulated in one session.

A simple "want me to save a versioned backup before we continue?" is enough — proceed only on
confirmation.

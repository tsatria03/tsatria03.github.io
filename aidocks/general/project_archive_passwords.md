---
name: project_archive_passwords
description: Why release archive passwords appear in the download filenames
metadata:
  type: project
---

Each game's release archive is password-protected and the password is written
into the download filename (e.g. StrideRush_windows_installer_password_is_FluentSprinter.exe).

**Why:** The password prevents the executables from being falsely flagged by
antivirus. It is a distribution convention, not real security.

**How to apply:** Do not treat these passwords as a secret to remove or hide,
and do not flag them as a security issue. Leaving them in the filename is
intentional so users know the password.

# Case Studies — Secure File System

Short, realistic stories of file-system security going right and wrong. Each case is based on the controls in this project: roles, permissions, integrity hashes and the audit log. Read a case, then try the question at the end of it.

## Case 1: The guest who read the wrong chart

A small clinic used a shared folder for patient records. Every staff member logged in with the same account, so the system could not tell a doctor from a visitor. A guest account — meant only for checking opening hours — opened a folder of discharge summaries and emailed one to the wrong address.

**What went wrong:** there were no roles and no per-file permissions. Once you were in, you could read everything.

**How this project stops it:** the Guest role has rank 0 and cannot perform any file operation. Files also carry their own `rw-` permissions, checked before every read. A guest trying `read_file` gets an alert, and the attempt is written to `audit.log` as FAILURE.

**Try it:** log in as `guest1` and try to read a file. Then check `audit.log` — can you find your attempt?

## Case 2: The nurse who edited a prescription

A nurse on a night shift noticed a dosage looked wrong in a patient's file. She meant well and corrected it directly. The change was never reviewed by the doctor, and the next morning nobody could tell who had changed the record or what it said before.

**What went wrong:** write access was too broad, and there was no record of the change.

**How this project stops it:** the Nurse role can create and read files but cannot write to existing ones — only Doctor and Admin can. Every write is logged with the user, the file and the timestamp, and the SHA-256 hash is recomputed, so a silent edit is impossible.

**Try it:** log in as `nurse1`, create a file, then try to write to it. What error do you get?

## Case 3: The tampered backup

An attacker got hold of a backup drive from a hospital's file server and edited one patient record, changing a blood-type entry. The file was restored from the backup months later and nobody noticed, because the restored file looked normal.

**What went wrong:** the backup was trusted without any check that the contents were unchanged.

**How this project stops it:** every file gets a SHA-256 hash when it is created or changed, and the hash is checked on every read. A file whose contents no longer match its hash is flagged as tampered before it is shown to anyone.

**Try it:** create a file as `doctor1`, then edit the file directly inside `demo_fs/` with a text editor (bypassing the program). Read it again through the program — what happens?

## Case 4: Three wrong passwords at 3 a.m.

The audit log of a clinic showed three failed logins for the admin account at 3 a.m., then nothing — the attacker gave up. A month later the same pattern appeared again, this time from a different address, and the account was eventually guessed.

**What went wrong:** failed logins were logged but nobody acted on them, and there was no lockout to slow the guessing down.

**How this project stops it:** three wrong passwords in a row lock the account. The lockout and every failed attempt are in `audit.log`, so the pattern is visible instead of buried.

**Try it:** enter the wrong password for `admin1` three times. Can you log in on the fourth try, even with the right password?

## Case 5: The deleted audit trail

After a data leak, investigators found the audit log had been deleted. The person responsible had admin rights, so deleting the log was just another file operation to them.

**What went wrong:** the log lived in the same system it was meant to police, with no protection of its own.

**How this project limits it:** in this project the audit log records every delete too, including its own — so deleting it leaves a trace in the form of a missing file and a last entry. In a real system, the log would also be shipped to a separate, append-only store that the file-system admins cannot edit. That is the one control this demo does not implement, and it is the first thing you would add in production.

**Think about it:** which single change would make the audit log hardest to destroy — storing it on another machine, making it append-only, or encrypting it? Why?

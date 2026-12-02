# Troubleshooting — Secure File System

Problems people actually hit when running this project, in the order you
are most likely to meet them. Each one says what you will see, why it
happens, and what to do.

## 1. `demo_fs/` does not exist / files disappear between runs

**What you see:** the program starts fresh every time, or a file you
created in interactive mode is gone next run.

**Why:** `demo_fs/` is created when the program runs and is ignored by
git, so it is never saved in the repository. That is deliberate — the
demo state is throwaway.

**Fix:** nothing is broken. Run the demo (`python3 secure_fs.py`) and it
rebuilds the four demo users and the sample files. If you want to keep a
particular setup, copy `demo_fs/` somewhere outside the repo before you
delete it.

## 2. `bcrypt` is not installed — passwords still work?

**What you see:** a note at startup that `bcrypt` is missing, and the
program carries on anyway.

**Why:** the project tries `bcrypt` first and falls back to PBKDF2 from
Python's standard library when it is not installed. Both are fine for
the demo; `bcrypt` is the nicer default in real systems because its cost
factor is built in.

**Fix:** no fix needed for the demo. To use `bcrypt`, install it with
`pip install bcrypt` and run again — the fallback only kicks in when the
import fails.

## 3. Account locked after three wrong passwords

**What you see:** `Account locked` even though you are now typing the
right password.

**Why:** three wrong passwords in a row lock the account. That is the
lockout feature doing its job — it is there to slow down password
guessing.

**Fix:** restart the program. The lockout lives in memory for the demo
session, so a restart clears it. In a real system you would want a
timed unlock or an admin reset instead of a restart, and a way for a
legitimate user to get back in without waiting for an admin.

## 4. Hash mismatch on a file nobody edited

**What you see:** reading a file reports an integrity failure, but you
did not change anything.

**Why:** the SHA-256 hash is stored in `hashes.json` when the file is
created or written. If `demo_fs/` was deleted and rebuilt, or
`hashes.json` was edited by hand, the stored hash no longer matches the
file. The check cannot tell "someone tampered with it" from "the hash
record got out of sync" — it just reports the mismatch.

**Fix:** check `audit.log` first. If the log shows a write you do not
recognise, treat it as tampering. If the log shows nothing unusual, the
hash record is stale: delete `demo_fs/` and let the demo rebuild it.

## 5. `Permission denied` for a role that should be allowed

**What you see:** a Doctor cannot write a file, or a Nurse cannot read
one, even though the role table says they should be able to.

**Why:** every operation checks two things, in order: the role, then the
file's own Unix-style permissions (`rw-`). A role can be allowed in
principle and still be blocked because the file itself is read-only for
that user. Both checks have to pass.

**Fix:** check which check failed — the error message says so. If it is
the file permissions, that is the file's owner or mode, not the role.
The demo files are created with sensible defaults, so if you changed a
file's permissions in interactive mode, that is the first place to look.

## 6. `audit.log` is empty or missing entries

**What you see:** you ran operations, but the log does not show them.

**Why:** the log is written to `demo_fs/audit.log`. If you are looking
in the repo root, you are looking in the wrong place. Also, the log only
records operations that actually ran — an operation rejected at the role
check is logged as a FAILURE, but a typo at the interactive prompt that
never became an operation is not logged at all.

**Fix:** open `demo_fs/audit.log` directly. Every entry has a timestamp,
user, action, file, and SUCCESS or FAILURE, so you can trace exactly
what happened and in what order.

## 7. Tests fail on a fresh checkout

**What you see:** `python3 test_fs.py` reports failures right after
cloning.

**Why:** the most common cause is a stale `demo_fs/` left over from an
earlier run in the same directory — the tests build their own temporary
state, but a half-deleted `demo_fs/` can confuse them.

**Fix:** delete `demo_fs/` and run the tests again. If they still fail,
run with `python3 -v test_fs.py` to see which test, and check the
failure message against the matching section in the README — the tests
mirror the parts of the project one by one.

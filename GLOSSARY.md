# Glossary — Secure File System in Python

A fuller glossary for the terms used in this project. The README has a
short glossary; this file adds the terms that come up when you think
about how files, permissions, and users actually work, with a bit more
detail on each one.

## A–D

**Access control list (ACL)** — A list attached to a file saying
exactly who may do what to it, user by user. More flexible than the
simple owner/permissions model used here, and harder to keep tidy.
Unix permissions are a simple kind of ACL.

**Authentication** — Proving who you are: a password, a fingerprint, a
token. This project does it at login, before anything else happens.

**Authorisation** — Deciding what you are allowed to do *after* you
have proved who you are. Login is authentication; being told "you may
not delete this file" is authorisation. People mix the two up a lot.

**Bcrypt** — A password-hashing algorithm that is deliberately slow, so
an attacker who steals the hashes cannot try guesses quickly. Used here
when it is installed, with PBKDF2 as the fallback.

**Confidentiality** — Keeping data visible only to people who should
see it. The "C" of the CIA triad, and the reason permissions exist.

**DAC (discretionary access control)** — The owner of a file decides
who may access it. Unix permissions are DAC: doctor1 decides the
permissions on patient.txt. The alternative, MAC, is covered below.

**Default deny** — The rule that anything not explicitly allowed is
forbidden. This project follows it: a Guest can do nothing, because
nothing is allowed for a Guest. Default deny is safer than default
allow, where you have to remember to block every bad thing.

## E–L

**Encryption at rest** — Encrypting data where it is stored (on disk),
so someone who steals the disk or the files cannot read them. Different
from encryption in transit, which protects data while it moves over a
network. This project hashes files for integrity but does not encrypt
them — a real system storing patient records would do both.

**File descriptor** — The handle the operating system gives a program
when it opens a file. The program uses the descriptor, not the file
name, to read and write. Descriptors matter for security because a
program that keeps a file open after it should have closed it can be
tricked into reading the wrong thing.

**Least privilege** — Giving each user or program only the permissions
it actually needs, and no more. A Nurse who can only read and create is
least privilege in action. The idea applies to programs too: a process
that only reads files should not have write access.

## M–P

**MAC (mandatory access control)** — Access rules set by the system,
not by the file's owner. Even the owner cannot give away access the
policy forbids. Used in high-security systems (military, some
government); overkill for most ordinary software, but worth knowing
the term.

**PBKDF2** — Password-Based Key Derivation Function 2. A way to turn a
password into a hash by running it through a hash function many times
(200,000 iterations here), so guessing is slow and expensive. The
fallback in this project when bcrypt is not installed.

**Principle of least privilege** — Same idea as "least privilege" above;
the full name. Worth repeating because it is the single most quoted
principle in access control.

## S–T

**Salt** — Random data mixed into a password before hashing, so two
users with the same password end up with different hashes. Without a
salt, an attacker can pre-compute hashes for common passwords once and
check them against every account (a rainbow table). With a salt, they
have to start over for each user.

**Session** — The period after a user logs in during which the system
remembers who they are, usually with a token. This project checks login
on each run; a real system keeps a session so the user is not asked for
a password before every single operation.

**Symlink attack** — A trick where an attacker creates a symbolic link
(a shortcut) inside a folder the program trusts, pointing at a
sensitive file outside it. The program follows the link and reads or
writes the wrong file. One reason real validators resolve symlinks
before trusting a path.

**TOCTOU (time-of-check to time-of-use)** — A race: the program checks
something (a file's permissions, a hash), and then, before it uses the
file, an attacker changes it. The check passed on the old state, the
use happens on the new one. Hard to fix properly; one defence is to
open the file once and work with the open handle instead of re-checking
by name.

## U–Z

**Unix permissions (rwx)** — Three flags per file: read, write,
execute. This project simplifies them to one set per file; real Unix
has three sets (owner, group, others) and a few extra bits.

**Work factor** — How expensive a password hash is to compute. Bcrypt's
cost parameter, PBKDF2's iteration count. Raise it as computers get
faster, so guessing stays expensive.

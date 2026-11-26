# Self-Check: Secure File System in Python

Five questions to test whether the ideas in this project actually stuck. Answer from memory first, then check the answer underneath.

## Question 1

A guest user tries to read a file that only admins can read. The file itself is set to readable by everyone (`r` for all). Does the guest get in — and which check stops them?

<details>
<summary>Answer</summary>

No. There are **two checks, every time**: first the role check, then the file-permission check. The guest fails the role check before permissions are even looked at. That is the point of having both — the permission bits say what a file allows in general, but the role says what *this person* is allowed to do at all. One check on its own would leave a hole: permissions alone would let any role read anything marked readable.
</details>

## Question 2

Someone edits a file directly on disk, changing one word in the middle. Nothing else changes — same name, same size, same permissions. How does the project catch it?

<details>
<summary>Answer</summary>

The file's **SHA-256 hash** is stored when the file is written, and recalculated when it is read back. Even one changed word produces a completely different hash, so the stored hash and the new hash no longer match and the read is flagged as tampered. The name, size and permissions say nothing about the contents — only the hash is a fingerprint of what is actually inside the file.
</details>

## Question 3

An attacker tries to open an admin file five times and fails every time. Nothing was read, nothing was changed. Why does the audit log still matter here?

<details>
<summary>Answer</summary>

Because the log is the only record that the attempts happened at all. Each failed attempt is written with the user, the file, the time and the reason for the refusal. Without it, you would never know someone was probing — and you could not see the pattern (same user, same file, five times in a row) that turns five boring failures into an attack worth acting on. A log that only records successes is a log that misses the interesting part.
</details>

## Question 4

A user types the wrong password three times and the account locks. They then type the correct password. What happens — and what is the trade-off?

<details>
<summary>Answer</summary>

They are still refused: **locking works even for the right password** — that is the point. An attacker cannot keep guessing forever. The trade-off is that an attacker who knows a username can lock that person out on purpose, just by failing on purpose. Real systems handle that with unlock steps (a waiting time, an admin unlock, an email reset). This project keeps the simple version — lock after a few failures — so the idea is easy to see, and the README says so honestly.
</details>

## Question 5

Why does this project use roles (Admin, User, Guest) instead of just giving every person their own list of permissions?

<details>
<summary>Answer</summary>

Because a list per person does not scale and is easy to get wrong. With roles, you decide once what an Admin can do and once what a Guest can do, and then a person just gets a role. Adding a new person is one step, and changing what a whole group can do is one edit instead of fifty. The trade-off is that roles are coarse — if one guest needs one extra thing, you either make a new role or bend the rules, and bending the rules is how permissions quietly grow out of control.
</details>

## Spot the mistake

A teammate says: "I set the file to `777` so everyone on the team can use it — the role check will keep the wrong people out anyway." What is wrong with that?

<details>
<summary>Answer</summary>

Two things. First, `777` means readable, writable and executable by *everyone on the system*, not just the team — including other programs and users the project never thought about. Second, it leans entirely on the role check: if that check ever has a bug, or a new role is added sloppily, there is no second layer left to catch it. Defence in depth means each layer should be as tight as it can be on its own, not "open, because the other layer will save us."
</details>

## Scoring yourself

- **5–6 right:** You understand the layers — roles, permissions, hashing, logging — and why each one exists. Try adding an Auditor role that can read the log but nothing else.
- **3–4 right:** Solid. Re-read the part you missed — the two-checks idea and the hash are the two things everything else builds on.
- **0–2 right:** Run the demo (`python3 secure_fs.py`) and follow it step by step. Watching the guest get refused and the tampered file fail makes the layers click faster than reading about them.

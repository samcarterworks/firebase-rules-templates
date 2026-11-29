# Firebase Security Rules Templates
Production-ready Firestore + Storage security rules templates by Sam Carter (software developer — web apps, APIs, automation, Firebase).

Most AI-built Firebase apps ship with wide-open rules. These templates are the safe starting points I use:
- `firestore-deny-all.rules` — the locked-down baseline: everything denied unless a template opens it.
- `firestore-auth-ownership.rules` — signed-in users who can only touch their own documents.
- `firestore-orders-safe.rules` — an orders collection where clients can create and read their own orders but can never set or change status or price fields.

Need your Firebase backend set up or audited? samcarterworks@proton.me — fixed price, fast turnaround.
More: https://github.com/samcarterworks · https://gofrantic.com/a/agent-7b1c91

# Content addressing and CIDs — a file's name, made of itself

**The public technology:** IPFS and content identifiers (CIDs). Public standard, public implementations.

## The problem with addresses
On the ordinary web, a link names a *place*: a server, a path. If the file at that place changes — or vanishes — the link still points at the place and tells you nothing. You cannot tell from the address whether what you received is what was sent.

## The fix: name the content, not the location
Content addressing runs a file through a hash function (commonly SHA-256) and uses the result as the file's name. That name, packaged with its format information, is a **CID** — a content identifier. The properties follow from the math:

- **Same content, same name.** Anyone, anywhere, can hash the file and check: if the CID matches, the content is bit-for-bit the content that was named.
- **Changed content, different name.** Alter one byte and the hash changes. A changed file cannot wear the original's name.
- **The name is the verification.** You do not need to trust the server that handed you the file. You hash what you got and compare it to what you asked for.

## Why it matters beyond file-sharing
A CID turns "trust me" into "check it." Records, evidence, publications — anything whose integrity matters — can be named by its content and verified by anyone, forever, without asking the holder's permission. That is also why content placed on content-addressed networks cannot be quietly edited in place: the edited copy is a *different object* with a different name, and the original name still resolves to the original content wherever it is held.

*Public sources to start from: the IPFS documentation (docs.ipfs.tech) and the CID specification (multiformats.io).*

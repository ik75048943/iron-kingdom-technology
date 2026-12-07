# Merkle trees — one short hash that vouches for a mountain of data

**The public technology:** hash trees, described by Ralph Merkle in 1979 and now load-bearing across computing — in version control (Git), in blockchains, in certificate transparency logs, and in content-addressed storage.

## The idea, in one paragraph
Hash every piece of data. Then hash the hashes, in pairs, and hash those results, in pairs, up and up — until one hash remains: the **root**. The root is a fingerprint of the entire set. Change any single piece anywhere in the mountain and the root changes; hold the root, and you can verify any single piece by checking the short chain of hashes connecting it to the top — without holding, or trusting, the whole mountain.

## A plain example
Four documents — A, B, C, D. Hash each: hA, hB, hC, hD. Hash the pairs: hAB, hCD. Hash the pair of pairs: **the root**. Now:
- Someone hands you document C and claims it belongs to the set. You hash it, combine with hD, then with hAB, and compare against the root. Match: C is exactly the document that was committed. No match: it is not, whatever the cover letter says.
- Someone alters document B by one comma. hB changes, hAB changes, the root changes. The set's fingerprint no longer matches the altered set — anywhere, for anyone who kept the root.

## Why the house cares about this public idea
A root hash is small enough to publish anywhere — a filing, a post, a printed page — and strong enough to settle, years later, the question *"is this the same material?"* without trusting the person presenting it. Verification is arithmetic, not testimony.

*Public sources to start from: any standard algorithms text's hash-tree chapter, and Git's own documentation on its object model — the same idea, running under the world's code.*

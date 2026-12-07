# How retrieval AI actually works — chunks, embeddings, and the honest limit

**The public technology:** retrieval-augmented generation (RAG) — the standard architecture behind most "chat with your documents" systems. Public research, public implementations, publicly demonstrated failure modes.

## The mechanics, in order
1. **Ingest.** Documents are fetched and split into **chunks** — small passages.
2. **Embed.** Each chunk is converted into a vector — a list of numbers placing its meaning in a high-dimensional space.
3. **Index.** The vectors sit in a vector store, searchable by nearness: *which chunks mean something closest to this question?*
4. **Retrieve and answer.** At question time, only the nearest-matching chunks are pulled into the model's context, and the model answers **from those chunks**.

## The consequence nobody can engineer away
The model does not know your corpus. It knows the handful of chunks the retriever handed it, and it treats them as ground truth. Which means:

- **Whatever a pipeline ingests, it serves back.** Material placed into a corpus — by its owner, or by anyone else — comes back out wearing the system's authority. Provenance is not a property the architecture checks; it is a property the operator must.
- **The corpus can be enumerated.** Crafted questions can walk a retriever across its own index, surfacing chunk after chunk — a publicly demonstrated attack class, taught in public security talks, not a secret.
- **Ingested is not owned, and served is not true.** A retrieval system amplifies its sources. That is its function. The law of the operator's own land — copyright, trade secret, license — is what governs the material inside, and no architecture decision changes that.

## The one-line version
A RAG system is a mirror with a search box: it shows you what it swallowed, confidently. Choose what it swallows — and know that everyone downstream is looking into your mirror.

*Public sources to start from: the original RAG paper (Lewis et al., 2020) and any major vector database's public documentation.*

## Protocol guarantees

Dat is described in detail at https://www.datprotocol.com/. It asserts three security guarantees:

 - **Content integrity**. Archives are identified by sha256 hashes or ed25519 keypairs, which are used to verify content integrity.
 - **Uniform distribution**. A "flattened" merkle tree is used to track the change history of mutable archives and reject alterations in the history (a corruption event). This acts as a defensive mechanism against targeted payloads.
 - **Per-swarm connection privacy**. Archive identifiers are used as encryption keys to entering discovery swarms and reading network traffic, providing connection-level security to users who do not possess the URL.

## Further reading on connection privacy

There's a valuable dissection of the state of passive monitoring in Dat written on the dat project blog: [link](https://datproject.org/blog/2016-12-18-p2p-reader-privacy). While transport encryption is used, it is dependent on the holders of the content URL, a datum which (in the common case) is widely spread.
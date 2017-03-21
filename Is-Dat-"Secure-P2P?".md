In this Wiki, I'm going to give an earnest overview of the state of Dat security. This will be an evolving conversation.

Our goal is to provide 

  1. Strong protection against sensitive data exfiltration
  2. Strong protection against malware delivery
  3. Acceptable protection against passive monitoring

## Protocol guarantees

Dat is described in detail at https://www.datprotocol.com/. It asserts three security guarantees:

 - **Content integrity**. Archives are identified by sha256 hashes or ed25519 keypairs, which are used to verify content integrity.
 - **Uniform distribution**. A "flattened" merkle tree is used to track the change history of mutable archives and reject alterations in the history (a corruption event). This acts as a defensive mechanism against targeted payloads.
 - **Per-swarm connection privacy**. Archive identifiers are used as encryption keys to entering discovery swarms and reading network traffic, providing connection-level security to users who do not possess the URL.

## Dat:// Network CSP

Beaker applies CSP to dat:// sites which disables HTTP/S network traffic from sites, but freely enables Dat:// traffic. Our goal is with this policy is to make data-exfiltration impossible, while still enabling sites to freely embed/import content from other Dats. Here is the current reasoning:

**Claim:** Beaker does not allow sites to send arbitrary payloads to peers when downloading Dat content.

**Reasoning**: When a request for a Dat asset is made, the metadata feed of the Dat is downloaded in its entirety, and then a GET request is matched locally against that feed. If an entry matches the path in the GET request, then the content is fetched, and cached. Therefore it's reasoned that a requesting page cannot send arbitrary payloads to the remote peer via the request headers (path, query params, headers, etc).

**Caveat**: The claim *may* not hold if dat content is downloaded on-demand. In theory, an attacker could construct a Dat with a metadata feed that contains N files. By selecting specific files to download, the attacker could exfiltrate N bits of data. Therefore, it may be necessary to download the content-feed optimistically (in its entirety) to provide the security assumed by this policy.

**Caveat 2**: By adding new content to a dat which is requested -- for instance, by overwriting a file -- a site could cause target sites to trigger network requests. If the writes are made regularly (eg once an hour) an attacker could create the equivalent of pixel-tracking.

We'll continue to evaluate this policy as Beaker develops.

## Further reading

There's a valuable dissection of the state of passive monitoring in Dat written on the dat project blog: [link](https://datproject.org/blog/2016-12-18-p2p-reader-privacy). While transport encryption is used, it is dependent on the holders of the content URL, a datum which (in the common case) is widely spread.
Related: https://github.com/beakerbrowser/beaker/issues/279. In this Wiki, I'm going to give an earnest overview of the state of Dat security. This will be an evolving conversation.

Our goal is to provide 

  1. strong protection against sensitive data exfiltration
  2. strong protection against malware delivery
  3. acceptable protection against passive monitoring

If we can fulfill these 3 goals, we will consider Dat a "Secure P2P" protocol, as Beaker asserts.

## Protocol guarantees

Dat is described in detail at https://www.datprotocol.com/. It asserts three security guarantees:

 - **Content integrity**. Archives are identified by sha256 hashes or ed25519 keypairs, which are used to verify content integrity.
 - **Uniform distribution**. A "flattened" merkle tree is used to track the change history of mutable archives and reject alterations in the history (a corruption event). This acts as a defensive mechanism against targeted payloads.
 - **Per-swarm connection privacy**. Archive identifiers are used as encryption keys to entering discovery swarms and reading network traffic, providing connection-level security to users who do not possess the URL.

The construction has been reviewed by experts in our community and I (@pfrazee) am confident in the design. 

There's a valuable dissection of the state of passive monitoring in Dat written on the dat project blog: [link](https://datproject.org/blog/2016-12-18-p2p-reader-privacy). While transport encryption is provided, it is dependent on the holders of the content URL, a datum which (in the common case) is widely spread.

## Dat:// CSP

Beaker applies CSP to dat:// sites which disables HTTP/S network traffic from sites, but freely enables Dat:// traffic. (Script and style policies are still being evaluated.)

Our goal is with this policy is to make data-exfiltration impossible, while still enabling sites to freely embed/import content from other Dats. *This goal may prove impossible.* Here is the current reasoning:

Beaker does not allow sites to send arbitrary payloads to peers when downloading Dat content. Instead, the metadata feed of a Dat is downloaded in its entirety, and then a GET request is matched locally against that feed. If an entry matches the path in the GET request, then the content is fetched, and cached. Therefore it's reasoned that a, unlike with HTTPS, a site cannot send arbitrary payloads to the remote peer via the request headers (path, query params, headers, etc).

However, this reasoning may not hold unless the content feed is downloaded on-demand. In theory, an attacker could construct a Dat with a metadata feed that contains N files. By selecting specific files to download, the attacker could exfiltrate N bits of data. Therefore, it may be necessary to download the content-feed optimistically (in its entirety) to provide the security assumed by this policy.

We'll continue to evaluate this policy as Beaker develops.

Because the Dat protocol does not let sites specify a remote host, or send arbitrary da

Stack overview

Languages

Python 3.11+ for the authoritative peer and CLI.

Node.js 18+ with plain JavaScript for a thin peer and future UI bridge.

Networking

WebSockets for all peer links
Python: websockets
Node: ws

Cryptography

Identity and signatures: RSA-3072 with PSS over SHA-256
Python: cryptography
Node: built-in crypto

Payload encryption: AES-256-GCM

Hybrid key wrap: RSA-OAEP(SHA-256) to wrap the AES key

Data format and validation

One UTF-8 JSON object per WebSocket frame

JSON Schema validation on receive
Python: jsonschema
Node: ajv

Protocol doc and schema files under proto/

Overlay and routing

Fully peer-to-peer overlay

Neighbour set of inbound and outbound WebSocket connections

Gossip for membership, de-dup for broadcast, soft routing hints for private messages

Utilities

Key generator, bootstrap peers list, simple CLI and demo script

Does it meet your requirements?

WebSockets: yes. Every node both listens and dials over WebSockets. There is no central server.

RSA with AES encryption: yes. We sign headers with RSA-PSS and we encrypt bodies with AES-GCM, and we wrap the AES key with RSA-OAEP.

Peer to Peer (your “People to People”): yes. Each node is a peer. Messages are forwarded across an overlay, and the system keeps working if nodes fail.

JSON SOCP: yes. We use a simple JSON envelope we called SOCP v1.0, with a JSON Schema to keep everyone honest.

Why we use nodes

I will answer both meanings.

Why “nodes” in the overlay

You cannot have a central server for this assignment. A node is a peer that can accept connections and dial others. Many small nodes give you resilience, because if one goes down the overlay still routes around it.

Nodes let you spread traffic and reduce single points of failure.

Nodes can store and forward, gossip membership, and enforce TTL and de-dup so floods do not loop forever.

Why Node.js in the stack

Interop and UI. Other groups may build browser UIs, and Node is the easiest bridge to a browser client. We can expose a small JSON-RPC to a test page later without new tech.

Evented I/O fits WebSockets well. Node’s model is ideal for lots of lightweight connections.

Plain JavaScript keeps it simple and avoids a build step. You asked for JavaScript rather than TypeScript. This is fine.

Python remains the reference implementation because it gives you fast, readable crypto and protocol work with strong libraries.

Step by step: what happens and why

1) Start-up

Load or generate an RSA-3072 key. The public key hash becomes your fid (fingerprint id).
Reason: you need a stable identity other peers can verify.

Start a WebSocket server on your bind address.
Reason: you must accept inbound links to be a real peer.

Dial a few bootstrap peers from tools/bootstrap.peers.json.
Reason: you need an entry point to join the overlay.

2) Handshake

Send a HELLO envelope. We sign the header with RSA-PSS and we encrypt the body with AES-GCM (in the scaffold we keep HELLO simple).
Reason: signature authenticates the sender identity and the body encryption prevents passive metadata leaks once you extend it to include more details.

Receive MEMBERS gossip.
Reason: learn other peers and build your neighbour set.

3) Sending a message

Build a JSON envelope header with v, type, msg_id, from, to, ttl, ts.

Sign the header with RSA-PSS.
Reason: tamper and origin protection for routing metadata.

Generate a fresh 256-bit AES key and a fresh 96-bit nonce. Encrypt the JSON body with AES-GCM.
Reason: confidentiality and integrity.

For each recipient, wrap the AES key with RSA-OAEP and include it in aead.recipients.
Reason: hybrid encryption scales to group messages and keeps RSA usage correct.

Send over WebSockets to neighbours.

4) Receiving a message

Validate JSON against the schema and cap size.
Reason: drop weird frames before they touch crypto.

De-dup on msg_id and drop replays.
Reason: resilience and performance.

Verify the header signature using the cached sender public key.
Reason: authenticity of routing metadata.

Locate our wrapped AES key, unwrap with RSA-OAEP, and decrypt the body with AES-GCM.
Reason: confidentiality and integrity of content.

Deliver to user or file subsystem, then forward to other neighbours with TTL decremented.
Reason: overlay forwarding without endless loops.

5) Public broadcast and private routing

Public: limited flood with de-dup and TTL.

Private: soft routing table from recent traffic and route hints. Fallback to limited flood if you have no hint.
Reason: simple and robust, and it keeps implementation time low.

6) File transfer

FILE_OFFER advertises name, size, hash and chunk count.

FILE_CHUNK carries fixed-size encrypted chunks with per-chunk hash.
Reason: predictable memory usage and resumable transfers.

7) Safety controls

Nonce never reuses and message size limits.

Strict schema validation.

Signature first, then encrypt.

Replay cache and TTL.
Reason: these are the basic guardrails that stop most protocol own goals.

8) Ethical backdoors (kept off by default)

Toggle to accept legacy RSA v1.5 wrapping when a peer claims a legacy flag.

Hidden CONTROL message with a weak date-based HMAC for a local flag.
Reason: they are easy to audit and exploit in a VM and they stay inside the chat path.

Why this stack was chosen

Meets the brief cleanly: WebSockets, hybrid RSA+AES, peer-to-peer, JSON protocol, and no central server.

Interoperable: JSON and JSON Schema make it predictable for other groups, regardless of their language.

Security sane by default: RSA-PSS, RSA-OAEP and AES-GCM are modern, widely reviewed choices with good library support.

Developer velocity: Python gives you quick crypto and protocol work. Node in plain JavaScript gives you WebSocket ergonomics and a straightforward path to a test UI.

Testability: The CLI lets you run multi-peer topologies locally, and the JSON envelope is trivial to fuzz.
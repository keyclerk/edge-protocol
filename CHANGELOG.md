# Changelog

## 1.9.0 (2026-12-03, with KeyClerk 0.32.0)
Versions 1.8 and 1.9, announced together. Each new ceiling member is optional and fails closed: a verifier before
its version refuses it.
- Rolling leases (version 1.8, section 5): a ceiling signed with `rolling: true` bounds each window, not the whole
  grant, so a membership longer than the ceiling reaches the edge one window at a time. The window is
  `keyclerk.edge.roll_window`; a lease from a membership carries the membership's end as `ends`, and a verifier
  refuses a lease whose `until` is after its `ends`. A later bundle with the same `lease_id` and a later window is a
  renewal: the agent moves the grant, keeps open sessions and records each step.
- Bindings (version 1.9, section 5): a ceiling may bind a person's bastion `username` and person keys
  (`bindings`, by fingerprint, `keyclerk.edge.person_key_fingerprint`); a lease that breaks its person's binding is
  left out as refused by the ceiling. Leases and visit leases carry `ssh_key`.
- The active node (version 1.9, sections 7.3 and 11): on a two-node edge the bundle may name the active node
  (`active {node_key, since}`); a node it does not name takes no new lease and still applies every end. One node can
  be ended alone: its ended notice names only its key, and it stops and wipes.
- The conformance set holds vectors for each: rolling windows and `ends`, bindings by username and key, and the
  active node's fencing.

## 1.7.0 (2026-11-29, with KeyClerk 0.30.0)
- Section 10: a key's type is read from its blob, never from the key line's label (RFC 4251, RFC 8709, OpenSSH
  PROTOCOL.u2f, an application starting `ssh:`); a line that does not parse as its type has no type and no
  fingerprint, so a software key under a hardware key's label is neither enrolled nor bound. `ssh_fingerprint` gives
  `key_type` beside `fingerprint`.
- Section 10: from KeyClerk 0.29.1 a phoned unlock code is computed only for one of the person's enrolled FIDO
  hardware keys and a target they hold a lease for at that edge; the conformance families `ssh_fingerprint` and
  `unlock_binding` give the fingerprint form and the verdicts.
- Phoned unlock only with the officer's consent (version 1.7, section 10): the ceiling's optional `unlock` member,
  `{persons, roles, targets, max_minutes, basic}`, judged by the ceiling module as the entry kind `unlock` with
  `minutes`. Roles are those of the person's low-class leases for the target (on the node: in its last verified
  bundle, any window, never revoked); without `unlock` no phoned unlock. An edge before 1.7 refuses a ceiling that
  carries the member, and with it every lease. Conformance: the `ceilings` family and ten unlock-decision cases.
- The site key's pin (version 1.7, section 11): `kc-edge-site-pin-v1`, `{edge, site_key, officer_key, at}`, signed by
  the site key and the officer, whenever a site key is set or changed. No node or site key an edge has held serves
  another edge, and a retired key never returns. The adapter ability `names_person` (section 7.1). Conformance:
  `site_pin`.
- The bundle's optional `unlock_limits {max_minutes, per_hour}` (version 1.7): the policy's phoned-unlock limits; a
  node applies the lower of these and its own, counting per node. A verifier refuses the member malformed or null.
- The receipt (version 1.7, section 10): a node that granted from a code shows 6 base32 characters of HMAC-SHA256
  under the unlock secret over `kc-unlock-v2-receipt`, the unlock's fields and the code, which the person reads back;
  three attempts per code. The report's optional `unlocks` member lists each grant, for the node that signed the
  report only. Each nonce reads one code. Conformance: `unlock_receipt`.

## 1.6.0 (2026-11-28, with KeyClerk 0.29.0)
- A promotion promotes once (version 1.6, section 14): the site key's promotion statement is `kc-edge-site-v2`, which
  adds `not_after`, after `at` and at most 24 hours later. An edge does not act on it afterwards; the desk refuses it
  then, and refuses a new activation whose statement is not newer than the node's last recorded activation. A
  `kc-edge-site-v1` promotion is refused: without an expiry a copy found later could promote the node again.
  Provisional replacements stay `kc-edge-site-v1`. New conformance family `site`.
- A bundle-key rollover is `kc-edge-key-rollover-v2`, signed by both the old bundle key and the edge's officer key,
  for one edge, served at `GET /edge-key?edge=ID`. An edge refuses `kc-edge-key-rollover-v1`, which the old key alone
  signed.
- Escrow and evidence acknowledgements keep their formats; what they mean is stronger. `kc-edge-evidence-ack-v1` names
  the head of the chain the checking signer itself continued, and `kc-edge-escrow-status-v1` has `confirmed` only once
  the signer counted both custodians' own fresh sign-ins over the item's digest. An edge still forgets a value only on
  `confirmed`, and recordings only up to an acknowledged sequence whose head matches its own chain.
- A bundle says what the signer left out and why (version 1.6, section 5): the optional `dropped`, a list of
  `{lease_id, why}` where `lease_id` is null for a reason that holds for the whole edge; at most 100 entries, one
  to four reasons each, at most 200 characters a reason. It informs and never grants. A verifier refuses a present
  but malformed or null `dropped`. The verifier's conformance cases carry it.

## 1.5.0 (2026-11-06, with KeyClerk 0.28.0)
- The edge's trusted time is stated (version 1.5, section 1): every end is judged at the later of the wall clock and
  the trusted time recorded at the last verified bundle plus the boot clock since, so a wall clock set back or held
  still keeps nothing alive; an end is acted on at most 10 minutes late. Version 1.4 said only "the later of the clock
  and the newest signed time", which a clock held at the newest signed time defeats while the edge is cut off. After
  a reboot nothing positive is live until the desk's time arrives: `GET /edge/time` answers a signed request with
  `kc-edge-time-v1`, echoing its nonce, within 30 seconds on the boot clock. At least once an hour the edge records a
  new anchor, the later raw reading, so a frozen boot clock or a set-back wall clock alone loses or gains nothing. New
  conformance families `trusted_time`, `ratchet` and `time`.
- A start is a widening (version 1.5, section 1): the edge policy's admit takes `now_start`, the earlier reading, for a
  lease's or visit lease's start, and `now`, the trusted time, for its end and horizon; without `now_start` it judges
  both on `now` as before. A bundle never re-anchors an edge after a reboot; its reductions are stored at once.
- Starts are judged on a start anchor that only verified time sets (the newest bundle's issue time or the desk's time
  answer), never on the ratchet's anchor, which a wall clock set forward raises at the next wake; family `start_time`.
- A node of a high-availability edge says how it became active (version 1.5, section 7.3): `activation {by, at,
  statement?}`, by `witness`, `local_witness` or `break_glass` with the site key's promotion statement, which the
  desk verifies.
- Relays and the site key (version 1.5, section 14): the officer-certified relay certificate `kc-edge-relay-v1`, its
  tightenings `kc-edge-tighten-v1` that only narrow, and the site key's `kc-edge-site-v1` statements for a
  provisional replacement or a promotion. New conformance family `relays`; activation cases in `reports`.

## 1.4.0 (2026-11-04, with KeyClerk 0.27.0)
- A `lease_ended_early` incident (version 1.4, section 7): the bastion took away a lease's assignment before the
  lease's `until`. It names the lease (`lease_id`), the bastion (`system`) and when (`at`); the desk refuses a lease
  its last bundle no longer carries and an end at or after `until`. A bastion adapter checks at start for settings
  known to take an assignment away early and reports each as `drift`.
- The ceiling policy judges a lease or visit lease by its hours rounded up to whole hours, at least one (version
  1.4, section 5): rounded down, a lease up to 59 minutes over `max_lease_hours` passed. New conformance family
  `ceiling_hours`.
- The bundle carries `records_head {revision, head, size?}`, the records it was cut from, and the report echoes it
  (version 1.4, sections 5 and 7.1): edges as weak witnesses of the records. A verifier refuses a malformed or null
  `records_head`.
- The report confirms removals per lease (`removals [{lease_id, system, at}]`, the leaver proof) and declares the
  bastion's own enforcement (`bastion {product, version, capabilities, adapter?}`, a token vocabulary in section 7.1);
  an evidence entry may name the lease its session ran under (`lease_id`). Section 7.2 states the adapter profile.
  New conformance family `reports`; verifier cases for the records head.

## 1.3.0 (2026-10-25, with KeyClerk 0.26.0)
- The address leaves the bundle: a lease's `email` is null, and an edge whose gateway matches a single sign-on login
  by e-mail fetches it when it sets the credential, `GET /api/v1/edge/lease/{lease_id}/email` (section 7): a sealed
  `kc-edge-email-v1` for a lease live on that edge, bound to the request's nonce, never cached, rate-limited per
  lease. The edge keeps the address nowhere. Verifiers of 1.2 keep working: the member is still there, null.
- A lease's `person` is an opaque identifier: on a desk that keeps the signed change log it is KeyClerk's internal
  anchor, not the identity broker's id.
- Conformance: an `email` family: the answer for this lease and request, a null address, and another edge, another
  lease, another request's nonce, another key, a malformed address and another format refused.

## 1.2.1 (2026-10-25)
- References: every standard the specification builds on, normative and informative, each with a link, cited where
  it is first named (Ed25519, X25519, P-256, ECDH, HKDF, HMAC, SHA-256, base32 and base64, AES-256-GCM, JSON, SCIM,
  SEC 1, TPM 2.0 and tpm2-tools, WebAssembly and OPA, WebAuthn, Keycloak); `tools/check.py` enforces it.
- Clarified, as the reference implementation and the vectors already do: the phoned-unlock secret is 32 bytes of
  HKDF output, and its code uses the RFC 4648 base32 alphabet in upper case.

## 1.2.0 (2026-10-25)
- Protocol 1.2: an edge may wait for its next bundle, `GET /api/v1/edge/bundle?after=<serial>&wait=<seconds>`
  (section 5): answered when the edge's bundle content changes or when the wait ends, always with a fresh bundle;
  at most 55 seconds, one open wait per node, a cap per desk. Without `wait` a pull is unchanged. Built from KeyClerk
  0.25.0.
- Conformance: a `requests` family for signed requests (section 3): the exact bytes an edge signs, the query signed
  as sent, and a changed query, reordered parameters, a changed body, another key and a skewed clock refused.
- Repository: `tools/envelope.py`, a reference reader for section 4, checked against the conformance set and fuzzed
  with Atheris under ClusterFuzzLite.
- Repository: ruff in CI, the test policy in CONTRIBUTING.md, and release notes taken from this changelog.

## 1.1.0 (2026-10-25)
- The bundle may carry `governed_roles`, the edge roles KeyClerk governs on this edge, as SCIM 2.0 Group shapes
  `[{displayName, externalId?}]` (section 5). An edge can now tell a role KeyClerk governs from one it does not, and
  report a holder of a governed role who has no lease for it. Absent means no catalogue; a signed empty list means
  none governed. Built from KeyClerk 0.25.0.
- Verifiers refuse a malformed `governed_roles` (not a list of objects with a non-empty string `displayName` and an
  optional string `externalId`, a role named twice, or null).
- Stated explicitly: a verifier ignores a bundle member this version does not name; the ceiling and the officer's
  statements keep exactly their named members.
- Conformance: eight bundle-verifier cases for governed roles; every verifier case's expected output carries
  `governed_roles`.

## 1.0.0 (2026-10-24)
- First publication: trust pinned on site, enrolment, signed requests and objects, the bundle, policy in the edge,
  carried visit leases, phoned unlock, the lifecycle, TPM attestation and the conformance set, as KeyClerk 0.24.0
  ships them.

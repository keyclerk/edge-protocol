# The KeyClerk edge protocol

How an edge agent works with a KeyClerk [KEYCLERK] desk (KeyClerk governs access in Keycloak [KEYCLOAK]): the trust it pins, the requests it signs, the bundles it verifies and
the calls it makes. An edge is a small appliance at a site that admits people to systems behind it on the strength
of leases the desk has signed, and keeps doing so for a bounded time when the desk is out of reach.

Status: version 1 of the formats named below (`kc-edge-bundle-v3`, `kc-edge-ceiling-v2`, `kc-edge-officer-v2`,
`kc-edge-ended-v2`, `kc-unlock-v2` and the others in section 4), as shipped with KeyClerk 0.24.0; version 1.1 adds the optional `governed_roles` member of the
bundle (section 5), version 1.2 the bundle long-poll (section 5), both from KeyClerk 0.25.0, version 1.3 the address fetched by
request (section 7) instead of carried in the bundle, from KeyClerk 0.26.0, and version 1.4 the `lease_ended_early`
incident, the records head, removals and the bastion declaration (section 7) and ceiling hours rounded up
(section 5), from KeyClerk 0.27.0; version 1.7 the ceiling's optional phoned-unlock rules (section 10), from
KeyClerk 0.30.0; version 1.8 rolling leases (section 5), and version 1.9 the active node of a two-node edge, one node
ended alone and the officer's bindings of a person's sign-in (sections 5, 7.3 and 11), from KeyClerk 0.32.0. The conformance set
in `conformance/edge.json` holds the vectors every implementation must reproduce. Words like "must" are normative. A verifier ignores a member of the bundle body that this version does not name, so an
optional bundle member can be added without a new format name. Other signed objects (the ceiling, the officer's
statements) have exactly the members named, and an extra one is refused.

## 1. Trust, pinned on site
An edge pins three keys at installation, from people, never from the desk:

| Pin | From | Used for |
|---|---|---|
| `bundle_key` | the desk's operator reads `key_id` from `GET /api/v1/edge-key` aloud; the installer compares it before pinning | bundles, acknowledgements, escrow status |
| `officer_key` | the edge's officer, from their hardware key | the ceiling inside every bundle |
| `release_key` (optional) | the deployment's release owner | the policy release manifest |

The edge also keeps its own floors: the highest bundle serial applied, the newest signed time seen, and the highest
ceiling serial held. Losing them means reinstalling, never resetting.

**Trusted time (version 1.5).** Every end an edge enforces (a lease, a visit lease, a class horizon, a certificate's
expiry) is judged at its trusted time, never at its wall clock alone. At each verified bundle the edge records its
trusted time at that moment (never its raw wall clock, so a clock set back while a bundle arrives cannot pull the
record back), its boot clock (time since boot, counting suspend, as CLOCK_BOOTTIME) and the boot's id. Its trusted time
is then the wall clock, unless the time recorded at that bundle plus the boot clock since it is more than 5 minutes
later, and then that later moment: a wall clock set back or held still cannot keep anything alive. With the 5-minute
skew allowed here and in a bundle's issue time, an end can be acted on up to 10 minutes late, never more. The edge also
wakes at least once an hour and records a new anchor each time: the later of the wall clock and the anchor plus the
boot clock since (never the trusted time itself, which keeps the wall clock within the skew and would let a lag grow
by the skew at each wake). So a boot clock frozen while the wall clock is honest (a paused virtual machine) loses
nothing, and a wall clock set back while the boot clock runs gains nothing; both tampered at once is beyond what an
edge can see, and is a limit of the deployment. The family `ratchet` in section 13 holds the cases. After a reboot, the
recorded boot clock no longer counts: nothing is live until the desk's time answer arrives (below), and a bundle never
re-anchors the edge, however new its serial: a bundle held back and delivered with the wall clock set to its signing
time would make old time current. A verified bundle's reductions (its floors, revocations and ends) are stored at once
all the same, before anything is live again. (A tpm [tpm2] clock, where the edge has one, may stand in for the boot clock
across the reboot.) The earlier of the two readings, the wall clock or the anchor plus the boot clock since, judges a
widening and never an end, with one difference: for a start the anchor is the start anchor, verified time only (the
newest verified bundle's issue time, or the desk's time answer, with the boot clock at its arrival), never the
ratchet's anchor, which a wall clock set forward would raise at the next wake. A lease's or visit lease's start is
judged on that earlier reading (`now_start` in the edge policy's admit, section 6), its end and horizon on the trusted
time (`now`), so a wall clock set forward opens nothing early, however many wakes pass. The family `start_time` in
section 13 holds the cases. The family `trusted_time` in section 13 holds the cases. Edge protocol 1.4 stated only "the
later of the clock and the newest signed time", which a clock held at the newest signed time defeats while the edge is
cut off.

**After a reboot (version 1.5)** no positive grant becomes live on the edge's own word about time. The edge asks the desk
for its time with a signed request (`GET /api/v1/edge/time`) and gets `kc-edge-time-v1` `{edge, nonce, issued}`, sealed
by the bundle key and echoing that request's nonce. It accepts the answer only for this edge, for that nonce, and when it
arrives within 30 seconds of the request on the boot clock; its trusted time is then anchored at `issued`, and only from
then is a verified bundle live again. Until then only reductions apply (a revocation, an end, the ended notice). The
nonce is kept in memory for the boot, never in the edge's state. The family `time` in section 13 holds the cases.

## 2. Enrolment
1. The edge makes its Ed25519 [RFC8032] enrolment key and a P-256 [SP800-186] key for phoned unlock, inside its TPM
   [TPM2] where it has one.
2. The officer and the edge sign one statement over the same bytes: a multi-signed `kc-edge-officer-v2` with purpose
   `enrolment`, naming the edge, the officer, the officer's key and each node as `{enrolment_key, unlock_key, tpm}`
   (the TPM commitment of section 12, or null). One node, or two for a high-availability edge.
3. The desk's root proposes the enrolment with the statement, the same values outside it, the targets (`target`,
   `role`, `entitlement`, optional `max_session_hours`) and the escrow custodians (two or more people); the security
   officer's key completes it. The desk checks the statement's signatures over its bytes and that it says exactly what
   the record holds. The officer is never the root, the security officer or a member of a privileged group, and this
   is checked again at every ceiling and every bundle. An edge id that has ended is never enrolled again: a reinstalled
   machine gets a new id.
4. The officer seals a ceiling and sets it on the desk. Without a ceiling the edge receives no leases.

## 3. Signed requests
Every call under `/api/v1/edge/` carries `KeyClerk-Edge: <edge>;<unix seconds>;<nonce>;<signature hex>`, the Ed25519
signature of the enrolment key over

```
kc-edge-request-v2 \n <edge> \n <METHOD> \n <path with query> \n <seconds> \n <nonce> \n <sha256(body) hex>
```

Clock skew at most 5 minutes; a nonce (16 to 64 base64url characters [RFC4648]) is accepted once. No session, cookie or token is
ever accepted on these routes.

## 4. Signed objects
One signing mode: every signature is over exact bytes, and no verifier ever serialises a document to check a
signature. Two shapes, both JSON [RFC8259]:
- **sealed** `{"bytes": base64(canonical JSON), "signature": hex, "key": hex, "key_id": hex16}`, exactly these members;
  the object inside names its `format` and the signer's `key_id`. Formats: `kc-edge-bundle-v3`, `kc-edge-ceiling-v2`
  (sealed by the officer), `kc-edge-ended-v2`, `kc-edge-carried-v1`, `kc-edge-key-rollover-v2` (1.6; v1 refused),
  `kc-edge-escrow-ack-v1`, `kc-edge-escrow-status-v1`, `kc-edge-evidence-ack-v1`, `kc-edge-email-v1`, `kc-edge-time-v1`, `kc-policy-release-v1`.
- **multi-signed** `{"bytes": ..., "signatures": [{"key", "key_id", "signature"}]}`: signed by exactly the keys named
  (each once, no other); the object inside names its `format`. Formats: `kc-edge-officer-v2`, the site statements `kc-edge-site-v1`
  and `kc-edge-site-v2` (section 11) and `kc-edge-site-pin-v1` (1.7, section 11).

Canonical JSON [RFC8259]: sorted keys, no spaces, UTF-8, integers 0 to 2^53-1 and strings only (no floats). It is
not JCS [RFC8785], which formats numbers and orders keys differently. Base64 [RFC4648] is canonical
(no stray padding or trailing bits), signatures are 128 lower-case hex. Verify each signature over the decoded bytes,
then parse, re-encode and compare with the bytes (a non-canonical body is refused even when signed), then check
`format` and `key_id`. The re-encoding check guards the parse, never the signature.

## 5. The bundle
`GET /api/v1/edge/bundle` returns a sealed `kc-edge-bundle-v3` (a few KB):

```
edge, serial, issued, horizons {class: hours}, revoked [visit lease ids],
leases [{lease_id, person, username, email, key_id, public_key, target, role, class, roles, from, until, max_session_hours}],
visit_leases [{lease_id, person, username, key_id, public_key, ssh_key, targets, role, from, until}],
ceiling (the officer's sealed kc-edge-ceiling-v2, exactly as sealed) | null,
policy {modules {edge, ceiling: {sha256}}, release (sealed manifest) | null, entrypoints},
governed_roles [{displayName, externalId?}] (optional, version 1.1),
records_head {revision, head, size?} (optional, version 1.4),
dropped [{lease_id | null, why [text]}] (optional, version 1.6),
unlock_limits {max_minutes, per_hour} (optional, version 1.7)
```

The newest bundle is complete: anything the edge holds that is not in it has ended. A verifier refuses: a wrong
signer; another edge's bundle; a serial at or below the floor; an issue time in the future or before the newest
signed time; a clock before the newest signed time; leases without a ceiling; a ceiling not signed by the pinned
officer key or below the ceiling floor; with a pinned release key, modules the manifest does not name; a module named
by anything but a 64 lower-case hex sha256. The agent fetches a module it does not hold by
`GET /api/v1/edge/module/{sha256}` (`{name, sha256, wasm}`), checks the bytes against the hash and keeps it by hash,
so a module crosses the network once per policy change, not at every pull.

A lease is live while `from <= now < until`, it is not revoked, it passes the ceiling policy, and the bundle is younger
than `min(horizon of its class, ceiling.max_offline_hours)`. A lease of a class without a horizon is never live. A
visit lease lives in its own window, passes the ceiling policy too
(kind visit: its window within `ceiling.max_offline_hours`, and an edge assured by its ceiling and its own
attestation), and is not revoked. The ceiling policy judges a lease or visit lease by its `hours`: the time from its `from` to its `until` in whole hours rounded up, at least one (version 1.4; earlier versions rounded down, so a lease up to 59 minutes over `max_lease_hours` passed). A lost answer: `GET /api/v1/edge/bundle?serial=N` returns the same bundle.

`dropped` (version 1.6) says what the signer left out of this bundle and why: each entry names a lease, or `null`
for a reason that holds for the whole edge (a refused ceiling, an officer who is not independent of the core), with
one to four reasons of at most 200 characters; at most 100 entries. It informs, it never grants: an edge shows it
(why a person has no access here) and never derives a lease from it. A verifier refuses a bundle whose `dropped` is
present but malformed or null. Before 1.6 the reasons were only in the desk's view of the edge, taken at the edge's
last pull, so an edge could not say why it held no lease.

Waiting for the next bundle (version 1.2): `GET /api/v1/edge/bundle?after=<serial>&wait=<seconds>`, both in
the signed path. `after` is the serial of the newest bundle the edge accepted, `wait` whole seconds from 1, held to
at most 55. The desk answers when this edge's bundle says something other than the bundle with serial `after` said
(leases, visit leases, revocations, ceiling, policy, governed roles; never serial, issue time, format or key id), or
when the wait ends, and always with a newly issued bundle, so a timed-out wait renews the offline horizon as a pull
does. It answers at once when the content already differs, when it does not know `after`, or when it holds its cap
of open waits. An edge holds at most one open wait per node; a new one answers the oldest. `serial` with `wait`, and a
malformed `wait`, are refused. Without `wait`, a pull is as in version 1.1; an older desk answers at once, which is a
plain pull. After an immediate answer an edge waits its normal pull interval before waiting again.

Governed roles (version 1.1): `governed_roles`, when present, lists the edge roles KeyClerk governs on this edge as
SCIM 2.0 Group shapes ([RFC7643] section 4.2), `[{displayName, externalId?}]`, each role once: the roles the edge's
enrolled targets map to. It shares the bundle's signature and serial floor, so a replayed bundle cannot shrink it.
Absent means no catalogue: the edge uses its own list of governed roles and never reads the absence as "none
governed". Present and empty means none governed here. A holder of a governed role without a live lease or visit
lease for it is drift, which the edge reports and never removes. A verifier must refuse the bundle when
`governed_roles` is present but is not a list of objects with a non-empty string `displayName`, an optional string
`externalId` and no other member, or names a role twice; null is refused, never read as absent. An edge that does
not implement version 1.1 ignores the member.

Acting on it: a role assignment per live lease (`username`, `role`, `until`); sessions approved only for a live lease
or visit lease of that person and target (the `admit` policy), ended at `max_session_hours` and at lease end; visit
leases install `ssh_key` for `username` until `until`. A lease's `email` is null from version 1.3 (KeyClerk 0.26.0): an access gateway that matches a single sign-on
login by e-mail fetches the address when it sets the credential (section 7, `GET /edge/lease/{lease_id}/email`)
and keeps it nowhere. A lease's `person` is an opaque identifier, never parsed: on a desk that keeps the signed
change log it is KeyClerk's internal anchor (`kc:` and 32 hex characters), not the identity broker's id.

Rolling leases (version 1.8, #53). An officer may sign a ceiling with `rolling: true` (an optional member,
as `unlock`; any other value is refused, and a verifier before 1.8 refuses the unknown member, so it fails closed).
Under it `max_lease_hours` bounds each window, not the whole grant: a membership longer than the ceiling reaches the
edge one window at a time instead of being dropped. The window is `keyclerk.edge.roll_window`: with `step` = half the
window in seconds and `tick` the latest multiple of `step` since the epoch at or before the cut time minus 300
seconds, `from` = max(membership start, tick) and `until` = min(`from` + window, membership end); a lease from a
membership carries the membership's end as `ends`. The window is the ceiling for a membership's lease and the smaller
of the class's horizon and the ceiling for a derived lease. Every cut between two ticks gives the same window, so a
waiting pull still waits. A later bundle may carry the same `lease_id` with a later window: that is a renewal, not a
new lease. An agent moves the bastion's grant to the new `until` and keeps open sessions (the adapter reports
`extends_grants`, section 7.2), records each window step (lease id, old and new `until`, bundle serial), and reports
the serial it applied. A verifier refuses a lease whose `until` is after its `ends` (it is left out, as one the
ceiling refuses), and a bundle whose `ends` does not read as a time. A window that ends without a renewal ends the
lease and its sessions, as any lease end does. An edge cut off from the desk keeps a lease until the earliest of its
window's end, its class's horizon from the bundle's issue and `max_offline_hours`: at least half the window less
five minutes after the last bundle it got. On a two-node edge, a node that becomes active pulls before it applies a
window end shorter than the one the bastion holds. A removal confirmation is kept per lease and window: a rolled
lease may end at a lapsed window, return after a pull and end again.

Bindings (version 1.9). A ceiling may carry `bindings` (an optional member, as `unlock` and `rolling`;
a verifier before 1.9 refuses it, so it fails closed): `{anchor: {username?, keys?}}`, each anchor one that `persons`
names. A bound `username` must equal the lease's `username`; a bound `keys` (1 to 4) must hold the fingerprint of the
lease's person key, `keyclerk.edge.person_key_fingerprint(public_key, ssh_key)`: the first 32 hex characters of the
SHA-256 [FIPS180-4] of `kc-person-key-v1|` + the relay key + `|` + the SSH key's type and body (empty without one). A lease or
visit lease that breaks its person's binding is left out, as one the ceiling refuses (`refused_by_ceiling`). A person
without a binding is bound by nothing. Leases and visit leases carry `ssh_key` from version 1.9 so the fingerprint can
be computed; `edge_cli fingerprint` gives it, for the officer to compare with the person out of band before binding.

The active node (version 1.9). On an edge with two nodes the bundle may carry `active {node_key, since}`: the
enrolment key id of the node the desk records as active, and when it became so. A node whose own key id is not
`node_key` takes no new lease or visit lease (the reference verifier returns `standby: true` and none live); it still
applies revocations, ends and the ended notice, and assignments it already applied run to their own `until`. Without
`active` nothing is fenced. The desk names another node only when the recorded one is silent (no pull for 15
minutes) or ended, or on a verified break-glass promotion; otherwise it raises `activation_conflict` and keeps the
recorded node. Fencing stops an honest node only: a node that never pulls keeps its last bundle until its windows
end, bounded by `max_offline_hours`, so a node that leaves (for repair, or not trusted) is ended (section 11).

## 6. Policy in the edge
`edge.wasm` (entrypoints `keyclerk/edge/settings`, `admit`, `visit_window`, `attestation`) and `ceiling.wasm`
(`keyclerk/ceiling/decision`) are named in the bundle by hash and fetched by hash; evaluate them in process (any
WebAssembly [WASM] runtime that runs OPA's compiled policies [OPA-WASM]). `settings` gives the horizons, `visit_max_hours`,
`local_window_hours` and `session_max_hours`. `admit` takes `now` (the trusted time: ends and horizons) and, from
version 1.5, `now_start` (the earlier reading: starts, section 1). Run `conformance/edge.json` against the modules you load.

## 7. Calls an edge makes

| Call | Body | Answer |
|---|---|---|
| `POST /edge/report` | `{applied_serial, attestation {profile, ...}, drift [text]}`, and from version 1.4, each optional: `records_head` (the bundle's, echoed), `removals [{lease_id, system, at}]` and `bastion {product, version, capabilities [token], adapter? [token]}` (section 7.1); from version 1.7, optional, `unlocks [{node, nonce, person, target, fingerprint, minutes, receipt, granted_at, ended_at}]` (section 10) | `{ok}`; the profile is claimed until quotes are verified; a change raises an incident, as does a change of the declared bastion |
| `POST /edge/relay` | `{key_id, envelope, purpose: "lease:<id>"}` to a holder of that lease; envelope context equal to purpose | `{relay_id}` |
| `POST /edge/escrow` | `{system, item_id, envelopes [{key_id, envelope}] x2}` to designated custodians; context `escrow:<system>:<item>` | sealed escrow ack, once the checking signer recorded the digest of both halves and their two custodians |
| `GET /edge/escrow/{item}` | | sealed status; forget the value only when `confirmed`, which the signer sets once it counted both custodians' own fresh sign-ins over the item's digest |
| `GET /edge/lease/{lease_id}/email` | | sealed `kc-edge-email-v1` `{edge, lease_id, person, email, nonce, issued}` for a lease live on this edge (version 1.3); check the bundle key, this edge and lease, and that `nonce` is your request's own; use the address to set the credential and keep it nowhere; `email` null when the broker holds no verified address; 404 when the lease is not live here, 429 beyond six a minute per lease |
| `GET /edge/time` | | sealed `kc-edge-time-v1` `{edge, nonce, issued}` (version 1.5): the desk's time for this signed request; check the bundle key, this edge, that `nonce` is your request's own and that it arrived within 30 seconds on your boot clock; after a reboot your trusted time is anchored at `issued`, and only then is a bundle live again (section 1) |
| `POST /edge/incident` | `{kind, system, at, detail, log_sha256}`; kinds `break_glass_used`, `drift`, `evidence_floor`, `bind_without_session`, `lease_ended_early`, `other`. `lease_ended_early` (version 1.4) adds `lease_id` and needs `system` (the bastion) and `at` (a time with its zone, such as `2026-11-04T09:30:00Z`): the bastion took away the lease's assignment before the lease's `until`. Report only a lease of the last bundle; one the desk no longer lists, or an end at or after `until`, is refused | `{incident_id}` |
| `POST /edge/evidence` | `{entries [{seq, prev, sha256, size, session, at, lease_id?}]}`, a chain: `prev` is sha256 of the previous entry's canonical bytes; `lease_id` (version 1.4) names the lease the session ran under | sealed ack up to a sequence: the head of the chain the checking signer itself continued; forget recordings only up to an acknowledged `up_to_seq` whose `head` is your own chain's there; a resend is no change |
| `GET /edge/evidence` | | sealed head |

A bastion adapter that knows settings of its bastion which take a lease's assignment away early (a sign-in that
drops roles the gateway did not grant, say) checks for them when it starts and reports each one it finds as `drift`.

### 7.1 Version 1.4 in the report
`records_head` is the bundle's member, echoed as the edge applied it: edges are weak witnesses of the records. The
desk raises an incident when an edge applied records newer than the desk holds, or a head its change log does not
hold; neither changes what it serves. In the bundle, `records_head` is `{revision, head, size?}`: a whole revision,
`head` as 64 lower-case hex (the change log's newest link hash with its `size`, or the signed records' sha256 on a
desk without the log). A verifier refuses a bundle whose `records_head` is present but malformed or null.

`removals` confirm that the bastion's assignment of a lease was removed (`lease_id`, the bastion as `system`, `at` a
time with its zone, at most 500 per report): the leaver proof. The desk keeps the first confirmation of each lease
in each window (version 1.8: the lease's `until` in the newest bundle) and refuses a time after its own clock.

`unlocks` (version 1.7, at most 50 per report) lists the grants the edge made from phoned unlock codes, each with the receipt it showed (section 10), `granted_at` a time with its zone, and `ended_at` null until the grant ended. The desk matches each grant to the code its approver read, by `node` and `nonce`, notes its use and end, and checks the receipt; a grant no code was read for, or one whose person, target, fingerprint, minutes or receipt differ, is an incident. An edge reports a grant again once it ended.

`bastion` declares what the bastion behind the edge enforces by itself, so the desk knows what still holds while the
agent is down. `product` and `version` are text of at most 64 characters. `capabilities` are tokens of the bastion:

| Token | The bastion itself |
|---|---|
| `expires_grants` | removes a role at its expiry |
| `time_windows` | enforces a window's start and end |
| `ends_sessions_on_revoke` | ends live sessions when a role goes |
| `caps_session_hours` | ends a session at its maximum length |
| `records_sessions` | records sessions |
| `injects_credentials` | holds the target's credential; the person never sees it |
| `matches_subject` | matches a single sign-on login by the identity provider's subject, not by e-mail |
| `second_key` | asks for a second key or factor at session start, at the bastion (an identity provider's own factor is not declared) |

`adapter` lists what the edge's adapter does beyond the profile below: `reads_hardening` (it reads and restores the
bastion's hardening, and reports each weakness as `drift`); `names_person` (version 1.7: it names the person an
account is for in the bastion account's description, so an administrator at the bastion sees whose account it is);
`extends_grants` (version 1.8: it moves a grant's expiry to a renewed window's `until` without ending its sessions;
under a rolling ceiling the desk raises `rolling_without_extends` once while an edge does not report it). The desk
keeps tokens it does not know apart and never
refuses them, so a newer agent works with an older desk. A report without `bastion` means unknown, never a bastion
without capabilities.

### 7.2 The adapter profile
Every bastion adapter does these through the bastion's own interface; they are not tokens. It manages accounts,
identities and SSH keys; grants and removes roles with an expiry; lists and removes credentials; lists live sessions
and closes one. It applies a lease, removes it at its end, and confirms the removal in `removals`. From version 1.4
it also reports a lease whose assignment the bastion ended early (`lease_ended_early`), and at start each risky
setting it knows of (one that takes an assignment away early, say) as `drift`. An agent that reports version 1.3 is
not expected to do the version 1.4 parts.

### 7.3 Version 1.5: how a node became active
A node of a high-availability edge (two nodes in its officer's statement) says in its report how it became the active
one: `activation {by, at, statement?}`, `by` one of `witness` (a majority with the core's witness), `local_witness` (a
majority with the site's own witness device) or `break_glass`, `at` a time with its zone. A break-glass promotion
carries the site key's `promotion` statement (section 14) whole, for this edge and this node, and only it carries one;
the desk verifies it against the edge's site key and refuses an activation it cannot verify. The desk keeps which node
is active, and raises an incident when the active node changes and for every break-glass promotion. A node never
becomes active on its own timer: the election is the edge implementation's, with a third vote. From version 1.9 a
node's report may say `standby: true` when its bundle names another node active (section 5).

## 8. Envelopes to people
`kc-relay-v1`: `{format, epk, nonce, ct, context}`: X25519 [RFC7748] with a fresh key, HKDF-SHA256 [RFC5869] (salt
`epk || recipient`, info `kc-relay-v1|` + context), AES-256-GCM [SP800-38D] with the context as associated data. The recipient key is the lease's
`public_key`. People take it in the desk after a fresh sign-in and open it in the browser with the key their passkey
derives (the WebAuthn PRF extension [WEBAUTHN]); nothing is deleted until they confirm.

## 9. Carried visit leases
A person with a visit lease takes a carried lease from the desk after a fresh sign-in: a sealed `kc-edge-carried-v1`
with `edge, lease_id, person, username, ssh_key, targets, role, from, until, carried_serial, nonce`, at most
`carried_max_hours` (24 by default) inside the visit lease's window. The edge accepts it at its local port when it
verifies (its own edge, inside the window, `carried_serial` above the floor it keeps per person) and the person proves
the SSH key with a signature over a challenge.

## 10. Phoned unlock (`kc-unlock-v2`)
Each node of an edge has a P-256 `unlock_key`, inside its TPM where it has one (TPMs offer P-256, not Curve25519),
named in the statement the officer and the edge sign; the desk's root names the people who may approve an unlock. The
node pins the desk's `unlock_key` from `GET /edge-key` (`unlock_format: kc-unlock-v2`). Keys travel as the uncompressed
SEC1 point [SEC1] (65 bytes, `04 x y`), base64url without padding [RFC4648]. Both sides compute, with ECDH [SP800-56A], HKDF [RFC5869] and HMAC
[RFC2104]:

```
z      = ECDH-P256(own private, other public)      (on a TPM: TPM2_ECDH_ZGen; z is the x coordinate)
secret = HKDF-SHA256(z, salt none, info "kc-unlock-v2|" edge "|" node "|" desk_unlock_key "|" node_unlock_key), 32 bytes
code   = base32(HMAC-SHA256(secret, "kc-unlock-v2|edge|node|person|fingerprint|target|nonce|minutes"))[:10]
         (base32: the RFC 4648 alphabet, upper case; the first 10 characters)
```

where `node` is the key id of the node's enrolment key; no field holds a `|` or a line break. Nothing secret crosses
the network. The node shows person, target, the hardware key's fingerprint, a nonce and its node id; an approver who is
not that person enters them at the desk (within the policy's `unlock_max_minutes` and `unlock_per_hour` per edge) and
reads the code over a call-back. The node recomputes it. Every unlock is a logged change and an incident.

From KeyClerk 0.29.1 the desk and its checking signer compute a code only when `fingerprint` is the OpenSSH SHA256
fingerprint (`SHA256:` and the unpadded base64 [RFC4648] of the key blob's SHA-256 [FIPS180-4]) of one of the person's
enrolled FIDO hardware keys (`sk-ssh-ed25519@openssh.com` or `sk-ecdsa-sha2-nistp256@openssh.com`, not ended) and the
person holds a lease for `target` at this edge at that moment; otherwise they refuse with the reason. A key's type is
read from its blob, never from the line's label: the blob's strings [RFC4251] must be exactly those of the type the
line names, the first being that type: `ssh-ed25519`, a 32-byte key [RFC8709]; `sk-ssh-ed25519@openssh.com`, a 32-byte
key and an application; `sk-ecdsa-sha2-nistp256@openssh.com`, `nistp256`, an uncompressed point on P-256 [SEC1] and an
application [OPENSSH-U2F]; an application starts with `ssh:`. A line whose blob does not parse so has no type and no
fingerprint: it is neither enrolled nor bound, so a software key under a hardware key's label never passes. The
conformance families `ssh_fingerprint` (type and fingerprint) and `unlock_binding` (the verdicts) pin both. A node computes the
fingerprint the same way from the key the person presents, so a code read for one key never installs another. The
incident keeps the full fingerprint and the nonce, so the edge's grant can be matched to the code read.

From version 1.7 a phoned unlock needs the officer's consent in the sealed ceiling: its optional member `unlock`,
`{persons [anchor], roles [name], targets [name], max_minutes (1 to 1440), basic (boolean)}`, exactly these members,
`targets` not empty. The ceiling module (section 6) judges an entry `{kind "unlock", person, roles, targets, minutes,
attested_profile}`: allowed only when the ceiling has `unlock`, the person is one of its `persons` or holds one of its
`roles`, every target is one of its `targets`, `minutes` is at
most its `max_minutes` (the policy's `unlock_max_minutes` caps it further), and the edge is assured by its ceiling and
its attestation, or `basic` is true. A ceiling without `unlock` allows no phoned unlock. As for leases (a role admits only at the low class, because core administrators control group membership), only low-class leases count. On the node, `roles` is the union of the `roles` of the low-class leases for that person and target in the bundle the node last verified, whatever their window (live, not yet started, past `until` or past the horizon), except a lease whose id is in that bundle's `revoked`; a lease the bundle does not carry counts as ended, and visit leases carry no roles. The desk uses the roles of the person's live low-class leases for the target, which the binding above already requires; where the two differ, the desk's answer decides whether a code is computed, and the node's own check can only refuse more. The desk and the checking
signer refuse a code the ceiling does not allow, and the node, which runs the same module, admits no code it does not
allow. As for leases, an edge whose officer is not independent of the core takes no phoned unlock. Each nonce reads one code: the desk and the signer refuse a second code for a nonce already read for the edge. Because a ceiling has exactly its members (section 4), an edge before 1.7 refuses a ceiling that carries
`unlock`, and with it every lease: the officer adds `unlock` only once the edge runs 1.7. The `ceilings` conformance
family gives the member's form.

From version 1.7 a node that granted from a code shows a receipt, which the person reads back to the approver:

```
receipt = base32(HMAC-SHA256(secret, "kc-unlock-v2-receipt|edge|node|person|fingerprint|target|nonce|minutes|code"))[:6]
         (the same secret as the code; base32 as for the code; the first 6 characters)
```

Nothing that could give the receipt back is kept or shown: the checking signer recomputes it from the code's fields with its own unlock key whenever one is checked, and answers only whether it matches. The approver who read the code notes what the person reads back (`POST /edges/{edge_id}/unlock-receipt`, `{nonce, receipt, node?}`); the signer allows three attempts per code, after which the code's receipt is locked, and a match is final. Every attempt is kept on the incident; the first wrong receipt and a lock are incidents: the code may not have reached the node it was bound to. Six characters are enough only because the attempts are so few. The edge reports each grant with its receipt (section 7, `unlocks`); a node reports only the grants it made itself, and the desk refuses a report whose `unlocks` name another node than the one that signed it.

From version 1.7 the bundle carries the policy's phoned-unlock limits, `unlock_limits {max_minutes (1 to 1440), per_hour (1 to 60)}` (edge.rego's `unlock_max_minutes` and `unlock_per_hour`): a node admits no code for more minutes than `max_minutes` and takes at most `per_hour` codes an hour, so its limits follow the policy rather than a value it was built with. The limits only tighten: a node applies the lower of the bundle's value and its own built-in limit, never more. Each node counts the codes it took itself (`per_hour` per node); the desk counts every code it reads for the edge. A verifier refuses the member when it is malformed or null; a bundle without it leaves the node's own limits in force. The conformance family `unlock_receipt` gives the receipt from either side.

## 11. The lifecycle
- **Rotation**: the root or the officer proposes, the security officer's key completes; a new enrolment key, unlock key
  or officer, the (new) officer and the edge cosigning a statement with purpose `rotation` that states the node whole.
  The old enrolment key stops at once.
- **Ended**: an ended edge's signed requests are answered `410` with a sealed `kc-edge-ended-v2`
  `{edge, ended, reason, enrolment_keys [key ids]}`: revocation, not an outage. The agent acts on it only when it
  verifies: the pinned bundle key, its own edge id, and its own enrolment key's id in `enrolment_keys`, so a captured
  notice never ends a later enrolment. From KeyClerk 0.31.0 `reason` is a neutral code (`ended`, `revoked`), never
  the free text an administrator gave: why something happened stays out of what the desk signs and sends.
- **One node ended (version 1.9)**: `end_edge_node` (proposed by the edge's officer or the root, completed with the
  security officer's key) ends one node of a two-node edge. That node's signed requests are answered `410` with a
  `kc-edge-ended-v2` naming only its key; it stops and wipes as an ended edge does. The other node, the ceiling and
  the leases stay. A node ended this way returns only by a new enrolment; a key rotated out is refused, not ended.
- **Silence**: no pull for `pull_max_hours` (24 by default) raises one silence incident at the desk.
- **Incidents**: up to 60 an hour from an edge; the officer or the security officer closes them.
- **Bundle key rollover** (version 1.6): `GET /edge-key?edge=ID` carries the edge's own `rollover` when the key
  changed: a `kc-edge-key-rollover-v2` `{format, edge, old_key, new_key, at}`, multi-signed by exactly two keys, the
  old bundle key and the edge's officer key, both as the edge pinned them. The edge checks both signatures, that `edge`
  is its own and `old_key` its pinned key, then pins `new_key`. A `kc-edge-key-rollover-v1`, signed by the old key
  alone, is refused: whoever stole that key could otherwise move every edge to their own (KeyClerk #41, F6).

## 12. TPM attestation
An assured edge proves three things; until it has, it gets what a basic edge gets (no visit leases, no offline grants).
- **Enrolment.** The enrolment carries `tpm`: `ek_public` (the EK's SubjectPublicKeyInfo, base64 DER, RSA 2048),
  `ek_sha256` (the fingerprint the officer reads on site), `ek_cert` (base64 DER, where the TPM has one), `ak_public`
  (the AK's TPM2B_PUBLIC, base64: a restricted signing key fixed to its TPM) and `pcr_baseline` (`{"7": hex}`). The
  officer and the edge sign the enrolment statement with the commitment in it: `tpm: {ek_sha256, ak_name, pcr_baseline}`.
- **Activation.** `GET /edge/attest/challenge` checks the EK (the officer's pin, and where there is a certificate its
  chain to the deployment's EK roots) and answers `{credential, id_object, encrypted_secret, expires_at}`:
  TPM2_MakeCredential to the EK for the AK's name, framed as `tpm2_activatecredential -i` [TPM2-TOOLS] reads it. The edge recovers
  the secret with TPM2_ActivateCredential and sends `POST /edge/attest/activate {secret: base64}` within 10 minutes. A
  wrong answer burns the challenge and raises an attestation incident.
- **Every pull.** `GET /edge/bundle` carries `KeyClerk-Quote: base64(message).base64(signature).base64(values)`, as
  `tpm2_quote -m -s -o -F values` writes them, over the SHA-256 [FIPS180-4] PCR bank, with the qualifying data
  `sha256("kc-edge-quote-v1|<edge>|<seconds>|<nonce>")` from the same request's `KeyClerk-Edge` header. The policy
  (`attestation`, default PCR 7) compares the quoted PCRs with the baseline the officer signed. A changed PCR, a stale
  quote or no quote: the bundle is a basic edge's, and an attestation incident is raised once per new reason.

## 13. Conformance
`conformance/edge.json`: the policy cases, the bundle verifier, and the families `statements` (multi-signed),
`ceilings` (sealed), `ended`, `unlock` (both sides reach one code, or both refuse), `module_bytes`, `requests`
(section 3), `email` (section 7, version 1.3), `ceiling_hours` (section 5, version 1.4), `reports` (sections 7.1 and 7.3, versions 1.4 and 1.5), `relays`
(section 14, version 1.5), `site` (section 14, version 1.6), and `trusted_time`, `ratchet`, `start_time` and `time` (section 1, version 1.5); the verifier's cases include bundles with and without `records_head`. Keys in it are
fixed test seeds; never use them for anything else. An implementation conforms when it gives every recorded verdict.

## 14. Relays and the site key (version 1.5)
A relay between the desk and the edges of a site tightens, never grants.
- **The certificate.** The edges' officer signs `kc-edge-relay-v1` with their hardware key (the multi-signed envelope
  of `kc-edge-officer-v2`, signed by exactly that key): `{officer_key, relay_key, edges [ids], operations [op], serial,
  issued, expires}`, at most 31 days from issued to expires, the edges a list, never a pattern.
- **A tightening.** The relay seals `kc-edge-tighten-v1` with its key: `{cert_sha256, edge, parent_serial, counter,
  signed_at, ops [{op, ...}]}`. Operations: `revoke_lease {lease_id}`, `end_lease {lease_id, until}`, `cut_sessions
  {lease_id | "*"}`, `suspend_edge {}`, `rollback_release {serial}`, `hold_release {}`.
- **What the edge checks.** The chain from its pinned officer key through the certificate to the tightening:
  - the certificate names this edge and each operation;
  - it has not expired in the edge's trusted time (section 1), and never later than its newest signed time;
  - the tightening names the certificate by the sha256 of its bytes, and names this edge;
  - its parent serial is the serial of the bundle the edge applied, so a newer parent bundle supersedes it;
  - its counter is above the last one applied from that relay key;
  - every operation narrows the edge's current state: a lease it holds, an end before the lease's own, a release
    below the current one and no lower than its floor.

  Anything else is refused whole.
- **What no relay can do.** No operation adds a lease, widens a window, lifts a suspension or ends an edge. A parent
  bundle lifts a suspension; only the officer's ended notice ends an edge.
- **The site key.** One physical key per site, pinned in each of its edges' enrolment, signs a statement with the node
  it names, both keys over the same bytes. `purpose` is `provisional` (a replacement that runs on a dead edge's cached
  bundle until the officer confirms or ends it), signed as `kc-edge-site-v1`: `{purpose, edge, site_key, node_key, at,
  reason}`; or `promotion` (a node made active by hand, section 7.3), signed as `kc-edge-site-v2` (version 1.6), which
  adds `not_after`: after `at` and at most 24 hours later. The purpose and the format are inside the signed bytes, so a
  statement made for one never serves as the other.
- **Pinning the site key (version 1.7).** An enrolment or a rotation that sets or changes the site key carries its pin: `kc-edge-site-pin-v1`, `{edge, site_key, officer_key, at}`, signed by the site key and the edge's officer over the same bytes. The site key so proves it is held and the officer agrees to it, so no core administrator can set or swap the key that may promote a node. A rotation without `site_key` keeps the one in force. No node or site key an edge has ever held serves another edge (one officer may serve many edges), a key an edge retired never comes back, the site key is never a node's key or the officer's in the state a rotation leaves, and a rotation older than one already applied for the edge is refused.
- **A promotion promotes once (version 1.6).** An edge does not act on a promotion after its `not_after`, and the desk
  refuses one then, and refuses a new activation whose statement's `at` is not after the node's last recorded
  activation: a spare that is promoted, repaired back and promoted again needs a fresh statement each time. A
  `kc-edge-site-v1` promotion (version 1.5) is refused from 1.6: it has no expiry, so a copy found later could promote
  the node again.

## References

### Normative
- [FIPS180-4] NIST, *Secure Hash Standard (SHS)*, FIPS 180-4: SHA-256. <https://doi.org/10.6028/NIST.FIPS.180-4>
- [OPENSSH-U2F] OpenSSH, *PROTOCOL.u2f*: the sk-ssh-ed25519 and sk-ecdsa-sha2-nistp256 public key formats.
  <https://github.com/openssh/openssh-portable/blob/master/PROTOCOL.u2f>
- [OPA-WASM] Open Policy Agent, *WebAssembly*: the ABI of compiled policies an edge loads.
  <https://www.openpolicyagent.org/docs/latest/wasm/>
- [RFC2104] H. Krawczyk, M. Bellare, R. Canetti, *HMAC: Keyed-Hashing for Message Authentication*.
  <https://www.rfc-editor.org/rfc/rfc2104>
- [RFC4648] S. Josefsson, *The Base16, Base32, and Base64 Data Encodings*: base64, base64url without padding (section 5),
  base32 (section 6). <https://www.rfc-editor.org/rfc/rfc4648>
- [RFC4251] T. Ylonen, C. Lonvick, *The Secure Shell (SSH) Protocol Architecture*: data type representations
  (section 5). <https://www.rfc-editor.org/rfc/rfc4251>
- [RFC5869] H. Krawczyk, P. Eronen, *HMAC-based Extract-and-Expand Key Derivation Function (HKDF)*.
  <https://www.rfc-editor.org/rfc/rfc5869>
- [RFC7643] P. Hunt et al., *System for Cross-domain Identity Management: Core Schema*: the Group resource (section 4.2).
  <https://www.rfc-editor.org/rfc/rfc7643>
- [RFC7748] A. Langley, M. Hamburg, S. Turner, *Elliptic Curves for Security*: X25519.
  <https://www.rfc-editor.org/rfc/rfc7748>
- [RFC8032] S. Josefsson, I. Liusvaara, *Edwards-Curve Digital Signature Algorithm (EdDSA)*: Ed25519.
  <https://www.rfc-editor.org/rfc/rfc8032>
- [RFC8259] T. Bray, *The JavaScript Object Notation (JSON) Data Interchange Format*.
  <https://www.rfc-editor.org/rfc/rfc8259>
- [RFC8709] B. Harris, L. Velvindron, *Ed25519 and Ed448 Public Key Algorithms for the Secure Shell (SSH) Protocol*:
  the ssh-ed25519 public key format (section 4). <https://www.rfc-editor.org/rfc/rfc8709>
- [SEC1] Certicom Research, *SEC 1: Elliptic Curve Cryptography*, version 2.0: point encoding (section 2.3.3).
  <https://www.secg.org/sec1-v2.pdf>
- [SP800-186] NIST, *Recommendations for Discrete Logarithm-based Cryptography: Elliptic Curve Domain Parameters*:
  P-256. <https://doi.org/10.6028/NIST.SP.800-186>
- [SP800-38D] NIST, *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*.
  <https://doi.org/10.6028/NIST.SP.800-38D>
- [SP800-56A] NIST, *Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography*,
  revision 3: ECDH on P-256. <https://doi.org/10.6028/NIST.SP.800-56Ar3>
- [TPM2] Trusted Computing Group, *TPM 2.0 Library*: TPM2_ECDH_ZGen, TPM2_MakeCredential, TPM2_ActivateCredential,
  TPM2_Quote, PCRs. <https://trustedcomputinggroup.org/resource/tpm-library-specification/>
- [WASM] W3C, *WebAssembly Core Specification*. <https://www.w3.org/TR/wasm-core-2/>

### Informative
- [KEYCLOAK] Keycloak, the open-source identity and access management server KeyClerk governs.
  <https://www.keycloak.org/>
- [KEYCLERK] KeyClerk, the engine this protocol is the edge side of. <https://github.com/keyclerk>
- [RFC8785] A. Rundgren, B. Jordan, S. Erdtman, *JSON Canonicalization Scheme (JCS)*: a different canonical form,
  named only to say this protocol does not use it. <https://www.rfc-editor.org/rfc/rfc8785>
- [TPM2-TOOLS] tpm2-software, *tpm2-tools*: `tpm2_quote` and `tpm2_activatecredential`, whose output formats section 12
  refers to. <https://github.com/tpm2-software/tpm2-tools>
- [WEBAUTHN] W3C, *Web Authentication: An API for accessing Public Key Credentials, Level 3*: the PRF extension a passkey
  derives a person's key with. <https://www.w3.org/TR/webauthn-3/>

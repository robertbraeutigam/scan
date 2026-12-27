# Specification Review — Open Inconsistencies and Faults

A review pass over `README.md`, `TYPES.md`, `COMPARISON.md` and `TODO.md` as of commit
`4b88fb7`. Each item is an actionable checkbox. Line references are to that commit,
except in §9, a later pass over the architecture of `TYPES.md` as of `5ca9cd1`.

This is a *findings* list, not a design backlog — genuinely open design questions live in
`TODO.md`. Where an item overlaps a known TODO entry, that is noted.

---

## 1. Type System Expressiveness

The type language as specified in `TYPES.md` cannot express several shapes that `README.md`
depends on. These are the most load-bearing items in this document.

- [x] **Union-of-named-types has no syntax — fixed by flattening, no new construct.**
  `TYPES.md:24-30` defines a constructor as either a bare identifier carrying no data, or an
  inline named structure (`Some { value: T }`). There is no form meaning "this arm *is* the
  existing type `X`", so read strictly, each of `FrameContent = Control | Payload | Presence`
  (`README.md:498`), `Control` (`:526`), `Payload` (`:637`), `Presence` (`:709`),
  `InitiatorMessage` (`:1104`) and `ResponderMessage` (`:1205`) was a payload-free enum rather
  than a carrier of the named message types.

  Resolved by collapsing each of these into one flat union whose arms are inline named
  structures. `Control`, `Payload` and `Presence` no longer exist as types; they survive as
  section headings and as the grouping the prose rules quantify over ("Presence frames are not
  encrypted"), which was never type-enforced anyway. Notes on the change:

  - **The wire is unchanged or cheaper.** Per `TYPES.md:372` a union writes a `⌈log₂n⌉`-bit
    discriminator, so nested `FrameContent`→`Control` cost 2 + 2 bits and the flat 9-constructor
    union costs `⌈log₂9⌉` = 4. `InitiatorMessage` stays at 3 bits, `ResponderMessage` at 2.
    Nesting only ever wastes bits when a sub-union's arm count is not a power of two.
  - **Declaration order is now normative** for these types — it is what fixes each constructor's
    discriminator value. `README.md` states this at the `FrameContent` definition.
  - **`SingleChunkPayload = EncryptedPayload`** was an alias arm; it is now
    `SingleChunkPayload { encryptedPayload: EncryptedPayload }`. A single-constructor type writes
    a 0-bit discriminator and inlines its fields, so this is byte-identical and keeps
    `EncryptedPayload` shared with the two chunk constructors.
  - **`State`, `Request` and `Counter` are written out in both `InitiatorMessage` and
    `ResponderMessage`.** That is textual repetition, not two types: membership is structural
    (`TYPES.md:404`, matched by constructor name and field signature), so one value is a member
    of both unions. (`README.md` already carried the `State` block twice before this change.)
  - The `Tag { field: X }` wrapper remains available for any future case that wants to keep a
    grouping type, at the same zero wire cost. The language never lacked the expressive power —
    only the notation the spec was using.

  Corollary, now moot for these types but still live as a rule: `TYPES.md:82` requires a `Set`
  element type to be "a sum of bare-identifier constructors only", so before the change
  `Set(Presence)` would have been legal under the grammar.

- [ ] **Type parameters bound by a preceding field's value are not in the language.**
  `InitiatorMessage(keyType, valueType)`, `ResponderMessage(keyType, valueType)` and
  `IndexedModalityReference(keyType)` all require the decoder to read `modalityIndex`, look up
  `modalities[index].keyType`, and only then decode the key/value. `TYPES.md:139` states the opposite: a parameter bound at definition time
  is a compile-time constant not encoded on the wire. There is no late-binding/dependent
  mechanism. Flattening the message unions did not touch this: the parameters that used to sit on
  `Subscribe`/`State` individually are now hoisted onto the two message unions,
  which makes the problem more visible rather than less — a top-level frame type cannot be
  parameterized by a value read from the wire. Note `scan.messages` already works around this by
  erasing keys to `Array(Byte)` (`README.md:2010-2016`), which also means instance keys are
  encoded differently there than in real frames.
  *(Mostly resolved: messages now name a subscription by number, and the key is sent once, as bytes, in `Subscribe`.
  `keyType` is therefore no longer a parameter, and keys look the same in `scan.messages`. Still open is the
  `valueType` parameter of the two unions: the subscription determines it, but the type language cannot say so.)*

- [x] **`Expression` has no list literal, so `Values` constraints cannot be serialized.**
  `TYPES.md:328-333` defines `Expression = Invocation | Integer | Float | String`, and
  `TYPES.md:340` makes a `Type` value an `Expression`. But `Constraint` includes
  `Values { allowed: Array(Number) }` (`TYPES.md:180`) — an array-valued argument that cannot be
  written in the AST. Any transmitted `Type` containing a `Values` constraint is unrepresentable.

  Resolved: the `Expression` AST no longer exists, and `TYPES.md` §Value Instantiation now defines a
  list literal, `[1, 2, 4]`.

- [x] **`Values(...)` is written two different, undefined ways in the examples.** `TYPES.md:207`
  uses `Values({n})` (set-brace notation that appears nowhere in the surface grammar);
  `TYPES.md:224` uses `Values(50)` (a scalar where `Array(Number)` is declared). Neither matches
  the declared field type, and there is no array-literal syntax defined at all.

  Resolved: always `Values([50])`. An integer `n` as an array size is shorthand for `Values([n])`.

- [x] **`Number` is never defined.** `TYPES.md:180` says "`Number` stands for any numeric literal",
  but it appears as a field type inside a concrete, encodable ADT.

  Resolved: `Number` exists only inside `Constraint`, at compile time, and is never encoded.

- [x] **Aliases erase, so `LocalizedMarkdownText` carries no information.** `README.md:2259` defines
  `LocalizedMarkdownText = LocalizedText` and comments that "the marker exists so administrative
  interfaces know the resolved output should be rendered as CommonMark". Per the alias rule
  (`TYPES.md:151-160`) and `TYPES.md:342` ("Aliases are resolved during compilation and do not
  appear in the AST"), the marker does not survive to the wire or to `typeCatalog`. The same
  applies to `URI = String`, `Duration = TimeInterval` and `Icon = Media`, which undercuts the
  `typeCatalog` self-description claim at `README.md:1231`.

  Resolved: types are published as text, where alias names remain visible, so an administrative application can use them as a
  hint for display. For wiring, aliases are transparent. A marker that should count there has to be a type
  definition or a parameter, such as the unit of `Measurement`.

- [ ] **`Set` encoding is specified two contradictory ways.** `TYPES.md:82` says "a bitmask of
  `⌈K/8⌉` bytes"; `TYPES.md:397` says "a *K*-bit run in the bit stream … no padding to a byte
  boundary is added". These differ for any `K` not a multiple of 8 — including
  `Set(BringUpCapability)` (K=3) in the QR payload.

- [ ] **Constructor names are not scoped, but collide.** `TYPES.md:42` puts types and constructors
  in separate namespaces and `TYPES.md:190` selects a variant by bare constructor name. But
  `Error` is a constructor of both `Severity` and `HealthStatus`; `Disabled` of `Wifi`, `Ipv4Mode`
  and `Ipv6Mode`; `Union` is both a `Constraint` constructor and the `TypeDefinition.union` field.
  The wire is unambiguous (membership is decided against a known target type), but the surface
  language cannot disambiguate a bare `Error`.

- [ ] **`VariableLengthInteger(8)` holds 57 bits, not 64.** Seven continuation bytes of 7 bits plus
  a final 8-bit byte. `TYPES.md:74` bounds the wire size without stating the resulting value
  range. Separately, nothing requires *minimal* encoding, so the format is non-canonical — the
  same value has several valid encodings, which matters for anything hashed or byte-compared.
  *(`TYPES.md` now states the value range. Minimal encoding is still open.)*

- [x] **`Array` count-width rule is order-ambiguous.** "*v* is the smallest size in `1..8` such that
  `VariableLengthInteger(v)` can represent every length admitted by *C*" combined with "when *C*'s
  lower bound is a positive number *m*, the value written is `actualCount − m`". For
  `Range(min=1000, max=1010)`, is *v* chosen over `1000..1010` (→ 2) or over the offset range
  `0..10` (→ 1)? Both readings are supported.

  Resolved by removing the rule. The count is always a plain `VariableLengthInteger(8)`, with no minimum
  subtracted; fixed-length arrays still write none. This costs at most one byte per array, and arrays
  with different maximums are now encoded identically, which wiring them together requires.

---

## 2. Structural Bugs in Concrete Type Definitions

- [x] **`scan.info`'s output type is unreadable past the icon.** `README.md:1561` —
  `DeviceData { name, description, icon: Icon, vendor, web }`, where `Icon = Media` and
  `Media.content: Stream(Byte)` (`README.md:2242`). `TYPES.md:106` is explicit that nothing after
  a `Stream` is ever written or read. As specified, `vendor`, `web`, all of `versionData`, and all
  of `userData` (including the user's `applicationName`, `location` and `tags`) are unreachable.

  Resolved: `Media.content` is an `Array(Byte)`, so the fields after it can be read.

- [ ] **`Wire` is malformed twice.** `README.md:2155-2159`:
  ```
  Wire {
     remoteModality:     RemoteModalityReference,
     localModality:      RemoteModalityReference   // Has to reference local peer
  }
  ```
  `RemoteModalityReference(keyType: Type)` is parameterized (`README.md:2201`) and the argument is
  missing on both fields; and the second field should be `LocalModalityReference`, with a comment
  standing in for what the type system should enforce.
  *(The first half is resolved: the references have no parameter any more. The type of `localModality` is still open.)*

- [ ] **`minimumIntentWait` is declared and never used.** `README.md:1222` puts it on every
  `Modality`, but no rule obliges an Initiator to honour it — while `Subscribe.minimumSendWait`
  (`README.md:1114`) gets a full paragraph of MUSTs. §Rate Limiting (`README.md:2668`) claims all
  receivers define a maximum consumption rate "for both data and control settings", which is only
  true if `minimumIntentWait` is normative. It is also the last surviving use of the abandoned
  "intent" vocabulary (see also `README.md:1819`, `1864`, `2065`).

- [ ] **`Nothing` vs `Unit`.** `README.md:1077-1094` and `README.md:1236` use `Nothing` as the "no
  input/output" type. `TYPES.md` defines no such type, and every actual modality declaration uses
  `Unit`. `README.md:1080` describes `Nothing` as encoding to zero value bytes — which is exactly
  `Unit`. Pick one.

- [x] **`Optional` vs `Option`.** `README.md:2083` and `TYPES.md:602` both write
  `Optional(member.outputType)`; the library type is `Option` (`TYPES.md:262`).

  Resolved: both places are gone, because outputs are no longer optional (§9.4).

- [ ] **`Log` has no timestamp.** `README.md:1795` — `Log { severity, message }`. A log stream that
  cannot be ordered in time is of limited use, and `TYPES.md:33`'s own illustrative `LogLine`
  carries a `time` field.

---

## 3. Modalities Layer and LWW Semantics

- [ ] **LWW converges the Lamport pair but can lose the value.** `README.md:1059` says the value "is
  not stored separately" and is re-acquired via the subscribe flow. `README.md:1092` says a
  restarting device reinitialises to `(counter = 0, writer = self)` with its configured default,
  and peers echo back a later pair. Result: `seenCounter` jumps forward, so the device's default
  is ordered *behind* a write whose value no participant holds. Ordering recovers; the value does
  not. *(Partly covered by the proposal at the end of this section.)*

- [ ] **New values may be ignored after a restart.** A restarted device begins with `counter = 0`. A subscriber that remembers a higher
  counter discards its values until the device has learned that counter. For a sensor this passes quickly, but for a log it
  affects the first entries after the restart, which are often the most interesting ones.
  It does not always pass quickly: if a door was closed while its contact had no power, the group keeps "open" until the door moves again (HEAL-2).
  The proposal at the end of this section covers this, but not the lost log entries.

- [x] **"Authoritative for its own outputs" contradicts `scan.vmods`.** The Modalities Layer
  overview requires every device to keep a reproducible snapshot of each modality's current output
  so it can answer any `Subscribe` immediately. `README.md:2085-2090` says cluster-member outputs
  exist only as a byproduct of an arriving input, with no comparison against any prior output. A
  freshly-subscribed peer to a cluster member has nothing to receive. *(Partially tracked by
  TODO.md "Default state for modalities (cold boot)" — but README currently asserts the stronger
  guarantee as settled.)*

  Resolved: outputs are computed again from the current values whenever they are needed. What a subscriber learns before the host knows
  these values is still open, see "unavailable" in §9.4.

- [ ] **`scan.reboot` puts device-authored and user-authored values in one LWW slot.**
  `README.md:1516-1533` — `inputType == outputType == BootState`. The device writes
  `currentGeneration` on boot; the user writes `rebootGeneration`. Both are writes to the same
  instance's single shared state, so one clobbers the other rather than merging. The protocol
  works only if the two fields are separately owned, which LWW does not provide.

- [ ] **`scan.reboot` specifies a reboot loop.** `README.md:1533` — "there is a non-zero chance the
  generation comes back the same, in which case the device needs to reboot again."

- [ ] **`scan.reset` has sticky-state semantics that fight the Resolution Principle.**
  `README.md:1370` — `inputType = outputType = Boolean`, "whether the device should be in the
  'reset' state". After the reset the device is in factory state with no admin PSK, so the output
  is unobservable; and any peer that re-sends the retained `True` after reconnect resets it again.
  No transition back to `False` is defined.

- [ ] **Does a subscription survive a TCP reconnect?** Several passages disagree.
  `README.md:482` / `857-860` imply state persists ("continue sending messages without additional
  handshakes"). §Resolution Principle says devices resend "upon the connection is established
  **and the data is requested again**", implying a re-`Subscribe`. *Slow Receivers* only says that
  the current values are sent again after reconnecting. State it once.

- [ ] **Reconnect-without-handshake is largely unusable as specified.** Noise AESGCM nonces are
  per-message counters. An unclean TCP close loses in-flight ciphertext and desynchronises the
  counters, so the next frame fails to decrypt and `README.md:862-866` mandates
  `CloseConnection`. The feature is presented as a core capability (`README.md:482`) but succeeds
  only after a clean close — i.e. only the initiator's intentional-offline path. Either scope the
  claim or add a resync.

- [x] **`minimumSendWait = 0` means two opposite things.** `README.md:1116` — "Zero means as fast as
  possible". `README.md:2698` (§Rate Limiting) — "The device should set the rate for data it
  doesn't need to 0". Also, `README.md:1858` refers to "infinite maximum wait", for which
  `Duration = UnsignedInteger(8)` has no encoding.

  Resolved: `minimumSendWait` is an `Option`. Zero means as fast as possible, and `None` means to send nothing.

- [ ] **A peer that writes without receiving does not know the counter.** With a `minimumSendWait` of `None`, or if it writes
  before the first `State` arrives, an Initiator has not seen the current `counter`. Its write may then carry a lower one
  and be discarded as stale, for example when a backup is restored. The problem existed before, since nothing
  required a writer to subscribe. *Proposed:* the Responder sends the new `Counter` message in this case. It already does so if the
  type in this direction is `Nothing`.

- [x] **`IndexedModalityReference` indices are per-caller with no stability rule.**
  `README.md:1242` requires `Modalities` to list only modalities the caller has rights to, so
  `modalityIndex` is connection-scoped. Nothing says what happens when the modality set changes
  (e.g. a `scan.vmods` install) and `Modalities` is re-sent — all outstanding subscriptions'
  indices silently shift. Meanwhile `scan.wiring` and `scan.messages` reference modalities by
  string id, so two incompatible naming schemes coexist.

  Resolved: the index is gone. Modalities are referenced only by their string id, which is sent once in `Subscribe`
  together with a number the Initiator chooses. All other messages contain that number.

- [ ] **Virtual modality names can never be rendered.** `ClusterMember.modality: Modality`
  (`README.md:2058`) includes `name: LocalizedText`, which resolves against the source peer's
  `scan.i18n` bundle — and `README.md:1615` says bundles "travel only with firmware … generated by
  the vendor as part of the build". A user-defined cluster member's name cannot be in a firmware
  bundle, so it always renders as its raw id. `LocalizedText` is the wrong type for user-authored
  names.

- [x] **Cluster accumulator is per-cluster but members are keyed.** `VirtualModalityCluster` has one
  `accType` accumulator (`README.md:2052`), while each `ClusterMember` is a full `Modality` with
  its own `keyType` and therefore potentially many instances. `transform_m : (acc, input)` has no
  access to the instance key, so all instances share one accumulator with no way to tell them
  apart. `VirtualModalityCluster` also carries no `typeCatalog`, implicitly restricting member
  types to built-ins without saying so.
  *(The last point is resolved: a cluster now has a `types` field with its own definitions.)*

  Resolved: there is no accumulator any more. Whether members may be keyed at all is still open, see "Keyed members" in §9.4.

- [x] **"bounded" is not the same as "no `Stream`".** `README.md:2053` comments `accType` as
  "bounded; must contain no `Stream`". `Array(T)` with `size = All`, or an unconstrained `String`,
  contains no `Stream` and is unbounded. The needed constraint is stronger than the stated one.

  Resolved: there are no unbounded arrays or strings any more, so a type without a `Stream` is bounded.

### Proposal: the identity of a write

**Proposed, not agreed yet. There are still open questions, and nothing of this is in the specification.**

Last-writer-wins only leads to agreement if a `counter` and `writer` stand for exactly one value. This is currently not the case:

| Cause | Example |
|---|---|
| Two instances of one device write before they learn of each other | Two buttons of one panel both write `(6, panel)`, one "on" and one "off". Each lamp keeps what arrives first |
| An instance uses a number again after a restart | A button wrote "on" as `(1, panel)`, restarts, and writes "off" as `(1, panel)` before the lamp is connected again. Each ignores the other |

A restart also breaks the order without any collision. A door contact reported "open" with 5, and the door is closed while it has no power. It then reports "closed" with 1, the
group sends back "open" with 5, and by the current rules the contact takes this over.

**Idea.** The counter represents changes, and a restart breaks its order. One thing is certain, however: whatever an instance wrote before its restart is older than what it has
written since. If an instance sees *itself* as the writer, it can therefore decide objectively that a value is obsolete. The device alone is not enough for this. Of two knobs
on one panel that control the same lamp, one would mistake every change of the other for its own old value.

The `writer` therefore also names the instance, with a number that the device chooses and keeps across restarts. It is still omitted if an instance sends its own value, so this usually
costs one byte, and only where the 32-byte address is sent anyway:

```
Writer { peer: PeerAddress, instance: VariableLengthInteger(2) }
```

**Rules.**

1. **Order.** Writes are ordered by `counter`, then `peer`, then `instance`.
2. **Start.** 0 is only a default, and gives way to everything. If an instance has a value of its own at startup, such as the position of a switch, this is its first write, with 1.
   It does not wait for the group, because it can not know whether anyone will answer.
3. **Own old value.** If an instance has written since its restart, and receives a different value with itself as the `writer` and a `counter` that is not lower than any it has used since
   then, that value is from before the restart. It writes its current value again as a new local write.
4. **Same identity, different value.** Any device that receives a value with the `counter` and `writer` of its current value, but a different content, writes its current value again as a
   new local write. This is only left for the case that an instance reaches the same number again after a restart, and the old value does not get back to it.
5. **Changed values.** A device that changes a value it receives, for example from 37 to 35, sends the result as its own write. Otherwise both have the same identity, and rule 4 never ends.
6. **`Counter` has an optional `writer`.** Otherwise rule 3 does not work for instances with the input type `Nothing`, which only receive a `Counter`.

**After a restart:**

| Situation | The group sends back | Result |
|---|---|---|
| Latching switch S2 is off | on, 5, written by S1 | S2 follows, its position does not matter |
| S1 is on, as before | on, 5, written by S1 | Nothing to do |
| S1 was flipped to off without power | on, 5, written by S1 | S1 writes off with 6 |
| Door was closed while the contact had no power | open, 5, written by the contact | The contact writes closed with 6 |
| Lamp or push button, which only has a default | on, 5, written by anyone | It takes over "on" |
| New group | Only defaults, with 0 | The value with 1 wins immediately |
| Everything restarted, S1 is on and S2 off | Both have 1 | The higher address wins, and all agree |

**Known limits:**

- If S2 is flipped without power, but S1 wrote last, the change is lost. The group still agrees.
- Two parallel vmods that convert the same values differently trigger rule 4 endlessly (HEAL-4). The admin tool knows the wiring, and has to reject this.
- If the types differ per direction, such as in `scan.firmware`, the values can not be compared. A collision then remains until the next write.

**Considered and dropped:**

| Alternative | Reason |
|---|---|
| A random tag in every `counter` and `writer` pair | Out of proportion for something this rare (COST-1) |
| One `counter` for all instances of a device | Does not help after a restart, and gaps in a feed no longer mean lost items |
| Skip numbers that another instance of the device currently holds | Does not help after a restart, and is not needed if the `writer` names the instance |
| On a collision, the greater value wins | Conversions produce different values with the same identity: 69 °F becomes 21 °C, and then 70 °F |
| On a collision, the writer accepts the value it receives | Others may still hold different values, so the group does not converge |
| A sensor always insists on what it measures | Two latching switches in one group may be in different positions, and would overwrite each other endlessly |

---

## 4. Internet and Logical Layer

- [ ] **Solicited replies bump `generation`, which evicts a multi-homed peer's other addresses.**
  `README.md:748-755` issues a new generation for a solicited reply, and receivers evict entries
  "absent from two or more consecutive generations from its emitter" — a rule justified by the
  emitter advertising *on every active interface in every generation*. A solicited reply is a
  unicast on one path carrying one `(IP, port)`. Two solicitations therefore age out every other
  interface of a multi-homed peer, defeating the §Redundancy design that depends on those entries.
  Suggested fix: solicited replies should not bump the generation.

- [ ] **Shared TCP breaks the "only the initiator may close" rule.** `README.md:187` tells devices to
  reuse one TCP between two physical peers; `README.md:496` allows two logical connections between
  two devices. On that shared TCP each side is Initiator for one and Responder for the other.
  `README.md:166-170` then says only the initiator may close intentionally and "a responder does
  not close TCP to go offline" — but A going offline necessarily tears down the connection in
  which A is the Responder. The same setup breaks the "Heartbeats are one-directional" claim
  (`README.md:838`): both ends will emit them.

- [ ] **Heartbeat is not attributable when multiplexed.** `README.md:830-834` has Heartbeat flowing
  "from TCP establishment onward", before any logical connection exists, and `Heartbeat = Unit`
  carries nothing. But `livenessTimeout` is negotiated per subscription per logical connection
  (`README.md:1129-1140`), and a gateway TCP carries many logical peers while the gateway itself
  is none of them. Who emits Heartbeat on a gateway link, and against which timer, is
  unspecified.

- [ ] **DSCP-per-socket collides with the gateway model.** `README.md:2790` requires setting a
  connection's DSCP to the highest effective priority among its subscriptions, justified by device
  pairs having narrow relationships and firmware arriving on a separate connection. A gateway
  multiplexes every peer onto one TCP, so a single `Critical` subscription marks bulk firmware
  traffic EF. The stated justification does not hold for the gateway topology the spec mandates.

- [ ] **The 1200-byte MTU claim overstates its margin.** `README.md:416` and `README.md:465` say
  1200 bytes sits below the 1280-byte IPv6 minimum "after **worst-case** TCP/IP header overhead".
  Worst case is IPv6 40 + TCP 60 (max options) = 1300 > 1280. The real margin is 80 bytes, which
  covers a 40-byte TCP header. The conclusion holds in practice; the wording does not.

- [ ] **`Noise_KKpsk1` is mis-described.** `README.md:559-562` — "The '*KK*' variant comes from the
  fact, that the frame already contains the public static key of both the sender and responder."
  In Noise, KK means both static keys are known out of band *before* the handshake; the frame
  fields are transport metadata explicitly excluded from the end-to-end scheme (`README.md:520`)
  and rewritable by gateways (`README.md:352`). The spec never states that the responder takes
  `sourcePeer` as the remote static key — but it must, or KK cannot run.

- [ ] **Handshake choreography does not match the mandatory pattern.** `README.md:889-893` step 4
  says both devices "continue to send 'Continue Handshake' messages … in turn". `KKpsk1` is a
  two-message pattern: exactly one `ContinueHandshake` (responder → initiator), and none from the
  initiator.

- [ ] **Version/protocol negotiation is ambiguous.** `README.md:551` — on disagreement the responder
  "may respond with an Initiate Handshake of its own with the counter proposal". Since
  `InitiateHandshake` carries handshake bytes, the responder becomes the Noise initiator, which
  inverts the PSK/authorization asymmetry the Modalities Layer rests on. And the prologue must
  bind "the protocol name, as well as the versions" (`README.md:549`) — which of the two proposals
  goes in the prologue is unstated.

- [ ] **`AdvertisementRequest` reply path is described inconsistently.** `README.md:775` says a
  solicited reply is "sent to the solicitor's IP with a small random jitter";
  `README.md:801-809` says it goes over a freshly-opened TCP connection the replier then closes.
  That path also relies on the request's `sourcePeer` being present, but `Frame.sourcePeer` is
  `Option(PeerAddress)` with no rule making it mandatory here — unlike `InitiateHandshake`, where
  `README.md:600` states it explicitly.

- [x] **A single message can not be paused.** A receiver could only stop reading the whole TCP connection (§Network Backpressure), or
  discard the message with `Busy` and start again from the beginning. This had two consequences:
  * A device that writes firmware to flash more slowly than it arrives also held up urgent values from the same sender (FAST-2).
  * A vmod could not reliably read two large inputs interleaved if they arrive over the same connection, from one device or through one
    gateway (§9.4).

  First resolved with `Busy`, `Ready` and `Resume`, which paused a value and continued it at a position. This was replaced by a single message, `Request`,
  meaning "send me your current value again". A slow instance reads slowly, and TCP slows the sender, whose send queue is short. An instance that can not take a value
  at all discards it, and requests it later. Senders always finish what they have started.
  Accepted costs: a critical value can be late (typically about 0.1 s, but up to about 10 s) behind a large one from the same peer, a value that stalls for more than 1 s starts over, and two large values can not be read
  interleaved over one connection. A position in the `Request` would only help if an instance stalls in the middle of a value, and the value does not change meanwhile (COST-1).

  An earlier decision, that the sender transmits a limited number of chunks and then waits until the receiver asks for more, was dropped. It
  requires extra messages for every large value, even if the receiver keeps up (FAST-6).

- [x] **The end of an interrupted message is not visible.** After an `Unsubscribe` the sender stopped without a last chunk, but could
  use the `messageId` again. The receiver could not tell leftover chunks from a new message. Resolved: an interrupted
  message ends with an empty last chunk.

- [x] **What happens if a newer value arrives while another one is in progress?** The first idea, that the newer one replaces the one in progress, was dropped: a
  large value might never be completed if newer ones keep arriving. Resolved: an instance processes one value after the other. A newer value
  waits in TCP for a moment, or is discarded and requested again with `Request`.
  Accepted costs: a slow value holds up newer ones for the same instance, and an outdated large value is transferred in full, and then discarded.

- [x] **Passing on a large value to several peers.** A device that relays a value without storing it can not simply continue if one of the receiving peers is
  slow. Resolved: it passes the value on at the pace of the slowest peer. A peer that accepts nothing for 1 s is interrupted, and gets the value later, after a `Request`
  to the source. A failed peer therefore does not hold up the others for long (HEAL-3).
  Accepted costs: a slow peer delays this value for the others, and the value may be transferred more than once.

---

## 5. Authorization and Security

- [ ] **Read access to `scan.grant`, `scan.keys` or `scan.netconfig` is full privilege escalation,
  and this is never stated.** `Right { modalityId, readOutput, writeInput }` (`README.md:1406`).
  `Rights` contains every PSK in cleartext (`README.md:1399`), `Keys` contains every PSK for every
  peer (`README.md:1436`), and `NetworkConfiguration.Gateway` contains gateway PSKs
  (`README.md:1963`). Granting read on any of these hands over the device — and, via `scan.keys`,
  its peers. Either mark these read-restricted or state the equivalence explicitly.

- [ ] **Rights are per-modality, not per-instance.** `Right.modalityId: String` has no instance key.
  You cannot grant `scan.logs` at `Info` but not `Debug` (keyed by `Severity`), nor grant a tenant
  channels 1–2 of an 8-channel power strip. Given that keyed instances are a core concept, this is
  a coarse mismatch.

- [ ] **Bring-up blobs are replayable to the same device.** `README.md:2379-2391` — AD is the
  device's `peerAddress` only, with no counter, timestamp or one-shot marker. The spec correctly
  scopes its claim ("against a *different* device"), but an attacker in radio range can replay a
  captured blob to the same device once it re-enters bring-up, forcing it onto a stale or
  attacker-chosen SSID.

- [ ] **Bring-up re-arm after a bad `scan.netconfig` write is undefined.** `README.md:1988-1991`
  makes revert optional ("a vendor MAY revert"). `README.md:2467` tears down bring-up channels on
  success, and the re-arm MUST at `README.md:2487` applies only to devices that implemented the
  inactivity timeout. A device that never armed a timeout and is pushed a bad WiFi config has no
  specified recovery path.

- [ ] **§Enroll and §Rights disagree on the administrative PSK's status.** `README.md:1350`
  (Enroll): enrollment installs the administrative PSK and wipes state. `README.md:1417` (Rights):
  "the administrative PSK is not listed here. If this list is empty, the master administrative key
  stays valid" — implying a non-empty list can invalidate it, contradicting `README.md:1338`
  ("must only be possible with the initial enrollment key") and the recovery story that depends on
  the factory PSK being permanent.

---

## 6. Bytecode VM (`TYPES.md`)

- [ ] **Jump offsets have no defined unit and cannot work as written.** `Jmp { offset }` "advances
  the current handler's instruction cursor by `offset`", and `JumpTable.targets` are
  "instruction-relative offsets". But instructions are bit-packed and variable-width — "a `Dup`
  occupies 6 bits; a `LoadSlot 0, 3` is roughly three bytes". You cannot seek to instruction *N*
  without decoding from the handler's start, and the unit (instructions / bits / bytes) is never
  stated. Control flow is unimplementable as specified.

- [ ] **`ReadChunk`'s static `count` cannot match a runtime chunk event.**
  `ReadChunk { depth, slot, count }` "consumes `count` bytes from a `Chunk` event", but
  §Incremental Consumption says bulk-byte batching is "an implementation choice, not pinned by the
  protocol". A compile-time constant cannot match a runtime-variable event size.

- [ ] **Node numbering is required of devices but never specified.** `AtNode { node }` — node IDs
  are "assigned by the compiler in a canonical pre-order walk of the input type", and the runtime
  "maintains the current node as it advances". The device must reproduce the compiler's numbering
  exactly, but the canonical walk is not defined anywhere (unlike the value encoding).

- [x] **The worked example uses the wrong event.** §Worked Example fires
  `AtNode { node = <values stream>, event = OnStartContainer }`, but §Handlers is explicit that
  `OnStartContainer` is for finite containers (`Array`, `Set`) and `OnStartStream` fires on entry
  to a `Stream`.

  Resolved: there are no streams any more, and the example reads an `Array`.

- [x] **The worked example frames fields inconsistently.** The `acc` field is emitted with
  `EmitStartField 0` / `EmitEndField 0` around it, while `Some`'s `value` field is emitted bare.
  One of the two is wrong.

  Resolved: the example is new, and frames every field, including those of a union.

- [ ] **A program can run forever.** `Jmp` may go backwards, and `Restart` allows a value to be read again. The compiler only produces programs that end, but a
  device can not check this. A faulty administrative application could therefore hang it (SAFE-4). *Proposed:* the host runs a program in small steps
  between its other work, and stops one that takes far too long, as if its memory were not sufficient. How long is too long is open.

---

## 7. Cross-Document Drift

- [ ] **`COMPARISON.md:44`** claims discovery via "**periodic** identity advertisements". The
  README model is strictly event-driven (`README.md:757`: "Advertisement is emitted only on
  events, never at a steady periodic rate"), with liveness moved to `Heartbeat`.

- [ ] **`COMPARISON.md:188`** (Device Management table) predates `scan.i18n`, `scan.netconfig` and
  `scan.messages`. Worth a pass now that `scan.netconfig` is mandatory.

- [x] **`TODO.md:52` is stale.** "Rework vmod transform for streaming model" describes a
  `(state: Array<MemberValue>) -> Array<MemberValue>` signature that `README.md` no longer
  contains — §Virtual Modalities is already the streaming/accumulator model. The same goes for "Transformation placement":
  transformations run only in vmods (§9.4). Both entries are corrected.

- [ ] **`TODO.md:95` is stale.** "Messages … does not contain key for modality instance" is done:
  `MessageEvent` carries the key as `Array(Byte)` (`README.md:2010-2016`).

- [ ] **`.claude/CLAUDE.md` is stale.** Its mandatory-modality list omits `scan.i18n` and
  `scan.netconfig`, and its Logical Layer summary still says "advertisements (~1/sec, offline =
  3 missed)". Only the `heartbeatInterval` default of 1 s and `livenessTimeout` of 3 s remain.

---

## 8. Typos

- [ ] `README.md:1396` — "expect the master adminitration key" → *except* / *administration*
- [ ] `README.md:1763` — "the average time packets are acknowledges by TCP/IP" → *acknowledged*
- [ ] `README.md:1858` — "It is expected that this will modality will be used" → duplicated *will*
- [ ] `README.md:2143` — "what modalities on this device is wired to" → *are wired*
- [ ] `README.md:141` — "so that it's list remains ordered" → *its*
- [ ] `README.md:2679` — "it's controller is notified" → *its*

---

## 9. Type System Architecture (`TYPES.md`)

A second pass, over the structure of `TYPES.md` rather than its details. **Line references in this
section are to commit `5ca9cd1`**, not to the commit named at the top. Unlike §1–§8, some items here
end in a design decision rather than a mechanical fix. §9.3 *proposes* a structure for types, of which
only the parts marked as such are agreed so far. §9.4 records the *agreed* model for transformations,
feeds and valid values. It is in the specification now, except for the
details listed there as open. The Java implementation and the VM do not follow it yet.

The core holds up: algebraic data types, a positional wire format, compilation in the admin tool,
and devices that never see the source language. The problems sit above it. `Type` does two jobs, wire
shape and meaning, and the spec erases the half that wiring needs. `Stream` likewise covered two
different things, endless feeds and large finite content, and fitted neither well. It has been removed.

| Component | Assessment |
|---|---|
| Textual type language | Keep, including constraints; `Stream` is removed; shrink parameters |
| Value encoding | Keep positional; reconsider the shared bit byte |
| Membership algorithm | No consumer can use it as written |
| Transformation language | Was solving a harder problem than SCAN has; now one stateless function per vmod |
| Bytecode / VM | Right idea; simpler if it reads wire primitives directly |
| *Was missing:* type descriptions for the admin tool | Added: published as text in `scan.modalities` |
| *Was missing:* type identity and versioning | Added: new types need a new modality id |

### 9.1 Conceptual problems

Most serious first.

- [x] **Types have no wire form, but the protocol still sends them.** `TYPES.md:207` says `Type` has
  no encoding. `scan.modalities` carries three `Type` fields and an `Array(TypeDefinition)`
  (`README.md:1948`, `:1963`), citing a definition that no longer exists, and `scan.vmods` carries
  `accType: Type` (`README.md:2012`). Devices need not *interpret* their own types, but they must
  *deliver* them to the admin tool. A vmod host has a further gap: its decoder "advances
  structurally" through the input type (`TYPES.md:746`), yet a user-defined member type is neither
  in its firmware nor in `CompiledTransformation`.

  Resolved: types are published as text (`TYPES.md` §Publishing Types as Text, `README.md` §Modality Listing). The
  firmware and each vmod cluster have separate definitions, so equal names can not conflict. All types of the
  Application Layer together take roughly 6 KB without comments. The last two points are not resolved by this and are
  listed separately below.

- [ ] **A vmod host does not know the structure of its members' types.** It needs it to run a transformation, but can not
  parse the published text. This disappears with bytecode that reads wire primitives directly (§9.3, not agreed yet).
  *(Partly resolved: `accType`, a `Type` field that could not be encoded, is gone.)*

- [x] **Nothing defines when two modalities can be wired.** `README.md:986` requires
  `A.outputType` to equal `B.inputType`; `TYPES.md:392` says no reasoning relates one type to
  another. Membership cannot fill the gap: it matches constructor names (`TYPES.md:404`), which
  decoded values do not have, while the compiler has types to check rather than values. Aliases also
  erase, so `Voltage`, `Current` and `Temperature` are all plain `FloatingPoint(4)`
  (`README.md:2248` ff.) and compare equal. This generalises the alias item in §1.

  Resolved: `TYPES.md` §Assignability defines the relation, and `README.md` uses it for wiring. Both sides must
  be the same instantiation of the same type, except that the sender's constraints may be narrower. Units
  count, because the physical quantities are now a `Measurement(unit, valueType)`. Everything else needs a
  transformation, which the administrative application may suggest.

- [x] **Type changes are not detected.** The encoding is positional, so a changed type misdecodes
  silently. A firmware update may also renumber modalities until an admin tool rewrites the wiring
  (`README.md:1987`); until then an index can address a different modality, which matters most for
  actuators. Related: `TODO.md` "Wiring stability", and the `IndexedModalityReference` item in §3.

  Resolved without a check between devices: the types behind an id never change, so a modality with changed types
  gets a new id (`README.md` §Modality Listing). An old wire then refers to an id that does not exist. The subscription is ignored and
  logged, without a reply, because the other device could not do anything useful with one. A type fingerprint was
  considered and rejected as unnecessary.

  Accepted weakness: if a vendor changes the types but forgets to change the id, values are misread unnoticed (SAFE-1). An
  administrative application can only warn about this when it reads the types again.

- [x] **The accumulator conflicts with the Resolution Principle.** The worked example,
  `acc + sum(input.values)` (`TYPES.md:859`), changes meaning if a `State` is lost or coalesced,
  which is the delta case `README.md:2468` rules out. In addition, the accumulator advances during
  the message with no roll-back (`README.md:2073`), so a dropped connection leaves it half-updated
  and the transformation is not the pure function it is described as. **Decided: transformations are
  stateless, see §9.4.** The specification now says so, too.

- [x] **An interrupted value is never accepted again.** A receiver replaced the stored `counter` and `writer` before the value had arrived. If
  the connection was then lost, the same value was ignored as a repetition when it was sent again (HEAL-2). Resolved: the pair is stored only when
  the value is complete.

- [x] **Live streams can stall.** Bit state carries across stream items (`TYPES.md:378`), so an
  encoder cannot send an open bit byte, or anything behind it, until that byte fills or the 32-byte
  cap closes it. Measured with the `types-codec` encoder, which follows the spec here:

  | Type | Bytes that can be sent after items 1, 2, 3, … |
  |---|---|
  | `Stream(Boolean)` | 0 0 0 0 0 0 0 1 1 |
  | `Stream(Option(Double))`, all `Some` | 0 0 0 33 33 33 33 66 66 |

  The newest value can be withheld until later ones arrive, contradicting "the newest one at the
  earliest time possible" (`README.md:932`).

  Resolved: each item is a separate message, so nothing carries over to the next one.

- [x] **`Stream` is not compositional.** Whether it is legal depends on the whole enclosing type: at
  most one, always last (`TYPES.md:97`). That is the root cause of the unreadable `scan.info` fields
  in §2. `ClusterOutputs` breaks the rule too: it is a struct with one `Option(outputType)` field per
  member (`README.md:2041`), so any streaming member that is not last is illegal.

  Resolved: `Stream` has been removed. A feed is a modality whose state is its latest item (`README.md` §Modalities
  Layer, *Feeds*). The reasons for having `Stream` were checked one by one. Its only purposes left were content of
  unknown size, older log entries and tracing, and each of them is now covered by a rule.

- [x] **`Stream` covers two different things.** `Logs` and `Messages` are endless feeds of separate
  items. `Media` (firmware, backups, icons) is large but *finite* content that is useless unless
  complete, and should be an `Array(Byte)` (`README.md:2187`). Devices can already process a large
  array piece by piece, so nothing is lost except that the sender must know the size up front.

  Resolved as described: `Log` and `MessageEvent` are sent one by one, and `Media.content` is an `Array(Byte)`.

- [x] **An additive byte stream violates the Resolution Principle.** Some video sends its headers and
  first full frame once, and everything after depends on them. It cannot be joined in progress or
  lose a byte. `README.md:2586` nevertheless tells devices to drop obsolete video frames, which is
  impossible in a `Stream(Byte)`. **Decided: such video is out of band, see §9.4.**
  The specification now says so, too.

### 9.2 Findings by section

- [x] **`Array` and `String` are unbounded by default** (`TYPES.md:77`). This contradicts
  `README.md:939` ("bounded statically by its type") and makes capture sizes in `frame(T, E)`
  unbounded. Bounds should be mandatory. See also the "bounded" item in §3.

  Resolved: `size` has no default, and every published type must have a maximum. The protocol recommends
  no numbers, because it could never change them again. Each device declares its own, and the admin tool
  checks them, together with the memory needed, before it writes a configuration (`README.md` §Size
  Limits and §Wiring).

- [x] **`Constraint` is larger than its use.** Of 11 forms, `README.md` uses only simple bounds
  (`MaxInclusive`, `MinInclusive`, `Range`) and fixed sizes. `Array` encoding needs only a minimum
  and maximum, which is all the Java `Array` stores.

  **Decided: keep all forms.** Types should be as exact as possible, because the admin tool can then
  reject more wiring mistakes. The cost falls on the admin tool only, since devices never see constraints.

- [x] **Runtime constraint checks have no owner.** Constraints are "checked at compile time and
  erased" (`TYPES.md:210`), but values that arrive at runtime cannot be. Devices never receive
  constraints (`TYPES.md:414`), and the VM has no instruction to reject a value. What happens to an
  out-of-range `Percent` is undefined. **Decided: see "Who guarantees valid values" in §9.4.** The specification now
  has this in `README.md` §Valid Values and `TYPES.md` §Compiler Obligation.

- [ ] **Type parameters are misused for message envelopes.** They work for `Option(T)`, but
  `State(keyType, valueType)` binds them from a value read off the wire. Same issue as the
  late-binding item in §1; §9.3 removes it.

- [ ] **The shared bit byte saves little for its cost.** Estimated with a small size model (not the
  codec), compared with packing only adjacent bits:

  | Message | Spec | Adjacent bits only |
  |---|---|---|
  | `State(Boolean)` | 4 B | 5 B |
  | `State(DeviceHealth)`, 20 modalities | 1,340 B | 1,343 B |
  | `State(NetworkConfiguration)`, 2 interfaces | 97 B | 106 B |

  Including roughly 97 bytes of framing, MAC and TCP/IP/Ethernet overhead, that is about 0–5%. The
  price is state that spans the whole value, a wire-visible 32-byte cap, and the stall in §9.1.

- [x] **The streamability rules are wider than needed, and partly wrong.** They list `fold`, `sum` and
  `count` as stream operations that finish at end of input (`TYPES.md:496`), but a stream may never
  end. Under §9.4 these apply to `Array` only, and a stream is only mapped or filtered per item. The
  check is still needed to prove that a program needs only bounded memory.

  Resolved: the operations are defined on arrays only.

- [ ] **12 of the VM's 59 instructions only mirror type structure**: the `Read` and `Emit` forms of
  `Start`/`End` for `Field`, `Item` and `Container`. They keep the bytecode
  aligned with a type walk that §9.3 removes. (`TYPES.md:806` says "roughly 55" instructions.)

- [ ] **The VM cannot write a variable-length array.** `EmitStartContainer { kind }` has no item
  count, but the encoding writes the count before the items. The Java `StartContainer` event does
  carry one. `ReadStartContainer` likewise does not expose the count it consumes.

- [ ] **`Set` is used once** in `README.md`, by `BringUpCapability` (`:2318`). It is cheap and clear,
  but keeping it as a built-in should be a deliberate choice.

### 9.3 Alternative structure: split shape from meaning

1. **Wire shapes (devices).** Integers, floats, structs, unions and bounded arrays. No
   constraints or type parameters. (Constraints stay in the interface description.)
2. **Interface description (agreed and in the specification).** For the admin tool: the TYPES *text*, with names, units, ranges and
   documentation. The device stores and serves it as an opaque string, so no binary type format is
   needed.
3. **A new id for new types (agreed and in the specification).** Devices never compare types. Judging whether two
   types are compatible stays in the admin tool.
4. **Opaque envelope.** The key is sent as bytes, once per subscription (in the specification). `State` carries the
   value as the remaining bytes of the message, so that devices can drop stale values without knowing their type
   (proposed).
5. **No streams (agreed and in the specification).** Every item of a feed is a separate `State`.
6. **Bytecode that reads wire primitives directly** (`ReadBits`, `ReadScalar`, `ReadBytes`), so a
   vmod host needs no type information. Each read names its input (§9.4). The sequential read/emit design stays, including pausing
   between chunks.

**Costs.** Flash for the interface text.

**Assessment.** This fits better than the current structure. It keeps the decision that types are not
encoded, and makes it workable. It removes membership and the structural instructions, and it can be
adopted one part at a time. Together with §9.4 it also settles or makes moot:

| Existing item | Effect |
|---|---|
| §1 late-bound type parameters | Removed by the opaque envelope |
| §1 erased aliases | Done: names survive in the interface text |
| §2 `scan.info` unreadable past the icon | Done: `Media` is an `Array(Byte)` |
| §3 "authoritative" contradicts `scan.vmods` | Outputs can be computed again from the current values at any time |
| §3 "bounded" is not "no `Stream`" | `accType` is gone, and nothing replaces it |
| §6 `ReadChunk` static `count` | Replaced by a bounded `ReadBytes` |

### 9.4 Agreed model: stateless transformations, feeds of items

#### Two kinds of data

| Kind | Which values matter | Examples | Through a vmod | A new subscriber gets |
|---|---|---|---|---|
| Small state | Only the newest | Temperature, switch | Pulled or kept in memory | The current value at once |
| Large state | Only the newest, but complete | Firmware, backup | Pulled and streamed, never kept | The current value, streamed again from its source |

A **feed**, such as logs or message traces, is small state whose value is the latest item. Older items may still be useful, so
a device may keep and send a few of them.

#### Vmods

**A vmod is one pure function from the current values of its members to their outputs.** It is the only place for transformations.

```
transform : current values of all members -> outputs
```

The function knows neither what has changed nor when. If it did, a lost or reordered message could change the result, which
the Resolution Principle forbids (HEAL-1). Time only matters where it already does, in the last-writer-wins rule of a group.

- A vmod has any number of **members**. Each is an ordinary modality that can be wired to several others. Its input type is
  what the function can read from it, and its output type is what the function produces for it. A member may be only read, or only written.
- The **current value** of a member is the newest one according to `counter` and `writer`, no matter whether it came from a device or is an
  output of the vmod itself.
- **An output carries the `counter` and `writer` of the newest value it was computed from.** Like any other `State`, it is
  accepted only if this is newer than what the member already has. The host does not send outputs that would be ignored.
- An accepted output is the new current value of its member, and may in turn change other outputs. This ends by itself, because passing a value on
  never raises its `counter`.
- There is one program per vmod, not one per output. If only some outputs are needed, for example for a new subscriber, the host runs the whole function
  and discards the others.

For example, a °C thermostat and a °F display:

```
C = toC(F)        F = toF(C)
```

If F is changed with counter 59 while C is at 58, output `C` carries 59 and is accepted. Output `F` was computed from the old C, so it carries
58 and is ignored. The function does not have to know which of the two is newer.

#### The function decides about groups

The counters connect the members, but the function decides whether state is shared. If values flow in both directions, the members effectively form
one group. If they flow in one direction only, the groups stay separate.

| Vmod | Function | Groups |
|---|---|---|
| °C and °F | `C = toC(F)`, `F = toF(C)` | One |
| Switch and knob for a lamp `{on, brightness}` | `lamp = { on: switch, brightness: knob }`, `switch = lamp.on`, `knob = lamp.brightness` | One |
| All on or off | `A = master`, `B = master` | Separate. A and B can still be switched individually |
| Main breaker | `lightA = A and master`, `lightB = B and master` | Separate |
| Average of two sensors | `average = (a + b) / 2` | Separate |
| Select one of several camera images | `image = if selector == 1 then camera1 else camera2` | Separate |

If the master of "all on or off" also showed `A or B`, values would flow in both directions, and turning on A would turn on B.

**A member must know the counters it competes with.** Suppose that A is switched on with counter 62, while the "off" of the master has 61. The
old "off" then no longer affects A, as intended. But the next press on the master must be newer than 62. The host therefore sends
the master a `counter` without a value. It raises only the highest counter the device has seen, and does not change its value or the
`counter` and `writer` of that value.
This is only necessary for members whose value flows into a member that others may write as well, and that do not receive the counter
with an output anyway. The sensors of an average do not need it.

**Combined values may need a new counter.** If sensor b is at 5000 and sensor a changes with 1001, the average would carry 5000 again and be
ignored. The same can happen if the selector switches from a camera with a high counter to one with a low counter. If an output combines several values,
one of them arrives, and the result would not be newer than what the host last sent for this output, the host therefore sends it as its own
write, with itself as `writer` and a higher `counter`.

Consequences:

- **Toggles and counters have no effect.** `lamp = not lamp` carries the `counter` the lamp already has, so it is ignored.
- **A restart of the host is harmless.** It stores nothing (SMALL-4). The same values give the same outputs with the same counters, and
  outputs computed from old values are ignored, in whatever order the devices answer. The exception are combined values with a new counter,
  see "Details still open".
- **Circles settle** (HEAL-4), also through several vmods, as long as they contain no combined values with a new counter.
- **Simultaneous changes** within one group follow the usual rule: all devices agree in the end, but one of the changes may be lost. This is also
  true for a switch and a knob that share a lamp.

These properties were checked by hand with the examples above, but not proven in general.

#### How values are read

The function reads values piece by piece. The specification does not say where they come from: the host may *pull* the current value from
the member's device, or keep a copy in memory. Both must give the same result. Small values should be kept, because a
pull costs a round trip (FAST-3).

- A pulled value is treated like a received one: if it is older than what the host last accepted from or sent to this member, it is ignored.
- A program may read values in any order, one after the other or interleaved, and may read the same one again. Each read
  instruction names what it reads. Large values need no special rule, since only the pieces currently in use are in memory.
- The compiler must prove that the working memory is bounded, and state how much it needs (SMALL-3).
- Several large values can only be read *interleaved* if they arrive over different connections, or if all but one fit in memory, see §4. Otherwise the host does not
  run the program, and logs the reason.

| Example | Possible? |
|---|---|
| All vmods in the table above | Yes |
| Pass firmware on only while a switch is on | Yes, if there is a valid output for "off" |
| Convert firmware | Yes, streamed |
| Combine two large values item by item | Only if they arrive over different connections, or one fits in memory |
| A master that only switches off | No. If "on" did nothing, a lost "off" would change the result |
| Merge two feeds | No, the function can not know which item is newer. Use one instance per source |
| Filter a feed | No, there is no output that means "nothing new" |
| Toggle, count, hysteresis | No, this belongs in native device firmware |

#### No transformations on wires

An earlier version of this section attached programs to wires for one-to-one conversions. They are not needed:

- Their main advantage was that both ends share one state, so that a °C thermostat and a °F display can not overwrite each other. A vmod
  whose values flow in both directions has the same property.
- `Wire` stays a pair of references, there is only one place for programs, and the question of what happens if both ends convert disappears.

An admin tool may still show a conversion as if it were part of the wire, and create the vmod for it in the background. Accepted costs:
each conversion takes two members and two wires, and a large value is converted by a vmod on one of the two devices, over a wire to itself.

This replaces the "Transformation placement" decision recorded in `TODO.md`.

#### Feeds

> Every item of a feed is finite and makes sense on its own. Anything that cannot meet this cannot be sent as a feed.

- This follows from the Resolution Principle: a missing item leaves a gap but does not change what the others mean.
- Transformations need no special case: one item in, one out. Running sums and windows are excluded, because
  their result depends on when the subscriber joined.
- `counter` and `writer` apply to an item as to any other state. A repeated item is ignored automatically.

#### Who guarantees valid values

Two failures must be kept apart. If the sides *disagree on the type*, the receiver misreads
everything that follows, and the garbage may look valid, so no check on values can catch it reliably.
If they *agree on the type* but the sender writes a value it does not allow, the receiver notices
only if the encoding has spare room: `0..100` in one byte leaves 101–255 unused, `0..255` leaves
nothing. Validation by the receiver therefore cannot be relied on.

| Who | Responsible for |
|---|---|
| Id of the modality | Both sides mean the same types, because the types behind an id never change |
| Sender | Writing only values the type allows |
| Receiver | Surviving bad input, not judging whether it is right |

- **Id.** Constraints belong to the types as well, because they decide which values are valid. Any type change therefore
  breaks the wire until the admin tool defines it again, even a harmless one such as widening `0..100` to `0..200`.
  This is accepted: a control that stops is safer than one acting on misread values. The only
  exception are the maximums a device chooses for `scan.*` modalities.
- **Sender, transformations.** The input and output types of a program are known from the interface
  descriptions. The compiler must prove that every output is within
  the target's constraint. If it cannot, the author has to say what happens, for example
  `clamp(x, 0, 100)`. The proof also covers integer overflow and division by zero. The VM therefore
  needs no instruction to reject a value.
- **Sender, native modalities.** The firmware must ensure it.
- **Receiver.** Whatever arrives, it must never read or write outside its buffers. An unknown union
  variant, too many array items, a message that ends early or an unused value such as 200 for
  `0..100` makes the message malformed. `README.md` already covers this: on an error interpreting a
  message, close the logical connection (`README.md:477`).

The proof assumes that the source respects its own type. It has to handle every `Constraint` form, not
only ranges. Where the compiler cannot prove a result, the author has to say what happens, as above.

#### Video

Video whose items stand alone, such as motion JPEG or self-contained segments, may be sent as a feed.
Additive video and audio go out of band: SCAN carries a description, and each viewer opens its own
session with the source.

```
VideoSource {
   uri:       URI,
   mimeType:  String,
   accessKey: Option(Array(Byte, size = 32))
}
```

The description is ordinary small state, so it can be wired and transformed. A camera selector simply
forwards one description or the other. The exact fields are a sketch.

Accepted costs: SCAN does not encrypt the video itself; its priorities and backpressure do not cover
it; both ends must support the same video protocol; and the viewer needs its own network path, so
such video does not work through a SCAN gateway.

#### Changes this requires in the specification

- [x] **Rewrite §Virtual Modalities**: replace `accType` and `transform_m` with a single function. Outputs carry the `counter` and
  `writer` of the values they were computed from, instead of always being new writes by the host.
- [x] **Allow a `counter` without a value** for every modality. `README.md` has such frames for `Nothing` types, but there the receiver also replaces the
  stored `counter` and `writer`. They must only raise `seenCounter`; otherwise the device would present its old value as if it were the newest.
  Done with a new message, `Counter`.
- [x] **Rewrite the transformation language in `TYPES.md`** accordingly: no accumulator, and reads that name one of several values. The one-pass
  restrictions remain only where the memory would otherwise be unbounded.
- [x] **Allow a request at any time**, meaning "send me your current value". This is how a host pulls an input. An Initiator could
  repeat its `Subscribe`, but a Responder had no way to ask, because `Ready` was only allowed after a `Busy`. Done with `Request`.
- [x] **Process values per member, not per cluster.** Otherwise a large input on one member blocks
  all others until it is complete. The per-cluster rule existed only to protect the accumulator.
- [x] **Define wires within one device.** A vmod that converts for a modality of its own host needs one. `RemoteModalityReference` allows
  the local peer, but nothing says how such a wire works. It should need neither a connection nor a PSK.
- [x] **Make type changes break the wire.** Done with ids that change together with the types, see §9.1.
- [x] **State the sender's and receiver's duties** for valid values in the Modalities Layer. Done in §Valid Values.
- [x] **Allow one-way observation of a two-way modality.** A member that is only read has nothing to send back to an ordinary switch, but
  the wiring rule requires a `Boolean` in that direction. A `counter` without a value is enough, also for a restarted
  switch. Done: a direction with the type `Nothing` on the sending side always matches. `Nothing` is still not defined in `TYPES.md`, see §2.
- [x] **Change `Media.content` to `Array(Byte)`.** Each device declares its own maximum.
- [x] **Correct the video claims** at `README.md:945` and `:2586`, `TYPES.md:93` and
  `COMPARISON.md:92`, which presents native video streaming as a strength.

#### Details still open

- [x] **May an item of a feed be an input?** Yes, like any other state. For example, a warning light can follow the
  latest log entry.
- [ ] **How do subscribers learn that a value is unavailable?** *Proposed:* the value of a member is missing until there is a first one, and again when no
  device that has it is reachable. The function may handle this, for example by using the other sensor. If it does not, the output has no value,
  but subscribers still see a healthy host and keep the old one (SAFE-3). SCAN has no message for this. A native sensor with a broken probe has
  the same problem. *Proposed:* add one. Until this is decided, the specification only says that the host sends nothing for an output as long
  as a value it needs is not known. It does not say what happens if a source disappears later.
- [x] **Simultaneous changes.** They need no special rule, see "Consequences" above.
- [ ] **Combined values with a new counter.** The rule above is only a sketch:
  * A restarted host no longer knows the counter it used, so its outputs may be ignored (see also §3). *Proposed:* a device that learns of a higher
    counter with itself as `writer` writes its current value again above it. This is now rule 3 of the proposal at the end of §3.
  * A circle that contains such an output may never settle. *Proposed:* the admin tool rejects it, since it knows the wiring. Until then this breaks
    HEAL-4, which rules out writing to a shared state because that state changed.
- [ ] **How does the host know which values an output was computed from?** Everything about `counter` and `writer` depends on this, but the function computes all outputs
  together, and nothing in the compiled program says which reads belong to which output. In the °C and °F example the host sees that both values were read, but not that `C`
  was only computed from `F`. The host must know it before it sends the first byte of an output, because the `counter` comes before the value.
  * A fixed list for each output is not enough. In the camera example it would contain both cameras, so every image of the camera that is *not* selected would cause the selected one to
    be sent again (FAST-4).
  * *Proposed:* `EmitStart` lists the members its output is computed from. The compiler places it after the decision, so each branch has its own list: `selector` and `camera1`, or
    `selector` and `camera2`. Conditions count as well. `and` and `or` always count both sides, so that `A and master` does not depend on which of the two is evaluated first.
- [ ] **An output can depend on its own member.** "Toggles and counters have no effect" is only true if the output is computed from nothing else. `lamp = lamp xor button` carries the `counter` of the
  button, so it is accepted, and toggles the lamp with every new "on" of the button. Whether a lost message matters then depends on the history (HEAL-1). Counting (`sum = sum + x`) and hysteresis
  work the same way.
  * *Proposed:* the compiler rejects an output that is computed from its own member together with others.
  * This does not cover detours, such as `a = b xor button` with `b = a`. A rule against all circles would also forbid the switch and knob that share a lamp. A rule
    that separates the two is still missing.
- [ ] **Two different values can have the same `counter` and `writer`.** Every instance counts on its own, but the `writer` is the whole device. If two instances of one device are in the same group, and both
  are written before they learn of each other, both writes may be, for example, 6 by the same device. The others then keep whichever arrives first, and the group does not agree in the end (HEAL-1). Two
  buttons of one panel that are wired to the same lamp already have this problem. Local wires, and hosts that write to several members, make it more likely.
  The same happens after a restart, if an instance reaches a number again that it had already used before. See "Proposal: the identity of a write" at the end of §3.
- [ ] **Does `Counter` break FAST-6?** It allows extra messages "only once a receiver can not keep up". The host of a vmod sends a `Counter` in normal operation, for example to the
  master each time one of its lamps is switched individually. It does not control the flow, and nobody waits for it. *Proposed:* limit FAST-6 to messages that control the flow. Otherwise it has to
  be listed under *Accepted trade-offs*.
- [ ] **Confirm what the specification adds to this model.** These details were necessary to write it down, but have not been discussed:
  * `Counter` is a separate message instead of a `State` with an optional value. It contains no `writer`, because only the number is needed. The first proposal
    for "Combined values with a new counter" would need it, since a device has to recognise its own writes.
  * A program writes its outputs one after the other, not interleaved. A large value that goes to two outputs is therefore read twice.
  * The instructions `Restart` (read a value again) and `EmitStart` (begin the output of a member) are new.
  * `zip` is allowed for arrays of different members, and `filter` may fill an output array by reading its input twice.
  * The cluster keeps its name, `VirtualModalityCluster`. "Vmod" in this section means the same thing.
- [ ] **What if the input and output types of a member differ?** An output is then not a value the function can read. The host would have to
  wait until the device reports its new state.
- [ ] **What if converting back and forth loses precision?** Both values then have the same `counter`, but do not match exactly. After a restart, a
  device may restore the slightly different one.
- [ ] **What if a value changes between two reads in the same run?** One output may then contain parts of both values, for example
  an item count from the first and the items from the second. The host can notice this from the `counter`. *Proposed:* it starts the run again. It can cancel
  an output it has already partly sent with an empty last chunk, see §4.
- [ ] **How does the admin tool know which values a device keeps in memory?** It needs this to check the memory before it installs a vmod.
- [ ] **How are conversions marked?** Another admin tool should be able to recognise a vmod that was only created to convert between two modalities.
- [ ] **When does a vmod subscribe to its sources?** *Proposed:* always. The source may be the one that holds the wire, so the host can not
  always choose, and it must learn about changes and missing sources. A large source, however, then also sends every new value in full,
  even if the function does not need it, such as the image that is not selected (FAST-4). The host can only read and discard it.
- [x] **Which type changes require a new id?** Everything that *Assignability* in `TYPES.md` compares:
  names, parameters (and with them units), constraints and structure. A change from V to mV alters the
  meaning but not the encoding, and needs a new id too. Alias names and documentation text do not count.
- [ ] **What does a device do with a program that does not fit?** The admin tool checks memory before writing (`README.md` §Wiring), so
  this should not happen. *Proposed:* ignore the vmod and log it, as for an invalid wire.
- [ ] **What limits the strings in `BringUpBlob`?** `ssid`, `passphrase` and `ciphertext` need a maximum, but
  the admin tool sends them before it can read any published type. They could follow from the WiFi standard.
- [x] **What if both devices hold a wire for the same pair?** No longer a problem for conversions, since wires do not convert.
- [x] **How do feeds relate to `counter`, `writer` and `Request`?** Exactly like any other state, because each item is a separate `State`.
  With several writers on one instance, items with a lower counter are lost. A collector therefore needs one instance per source.
- [ ] **Keyed members.** The accumulator item in §3 carries over: a member can have many instances, and the function can not tell them
  apart. *Proposed:* members are not keyed. A wire can still select one instance of a keyed modality on another device.

### 9.5 Comparison with similar languages

The closest relative is [BARE](https://datatracker.ietf.org/doc/html/draft-devault-bare-15): also
positional, with the schema agreed in advance and tagged unions, but much smaller. Built-in
transformations are the main thing that sets TYPES apart. Rows without a link are from general
knowledge and were not checked against a source.

| Idea to borrow | From | Effect here |
|---|---|---|
| Range as the integer type: `Integer(0..100)`, `Array(T, 0..16)` | [ASN.1 PER](https://www.itu.int/ITU-T/2001-2004/com17/languages/X.691-0207.pdf) | Not adopted: the constraint algebra stays (§9.2) |
| Hash of path and schema as identity (not adopted, a new id is enough) | [postcard-rpc](https://docs.rs/postcard-rpc/latest/postcard_rpc/struct.Key.html), [ROS 2](https://roscon.ros.org/2023/talks/ROS_2_Types_On-the-wire_Type_Descriptions_and_Hashing_in_Iron_and_onwards.pdf) | Detects type changes |
| `stream` on the method, not in the type | gRPC | Not needed: every item is a separate message |
| Annotations the codec ignores but tools see | Avro logical types | Units are now a parameter of `Measurement`; still a possible home for the "Metrics" item in `TODO.md` |
| Small, terminating expression language | [CEL](https://codelabs.developers.google.com/codelabs/cel-go/index.html) | Model for the unwritten transformation syntax |

Not recommended: Protobuf-style field numbers. They add bytes to every message to support independent
evolution, whereas SCAN can re-wire or transform.

---

## Suggested Starting Point

Four items are unambiguous bugs with a mechanical fix rather than open design questions, and
everything else is easier to reason about once they are settled:

1. ~~Union-of-named-types grammar (§1, first item)~~ — done: the unions are flat.
2. Late-bound type parameters (§1, second item) — mostly done: only `valueType` is left
3. ~~`scan.info` stream ordering (§2, first item)~~ — done: `Media` is an array.
4. `Wire` field types (§2, second item) — partly done: only `localModality` is left

For the type system, §9 suggests this order. It changes how items 2 and 3 above are best fixed, so
settle §9.3 first:

1. ~~Serve the interface as text, and detect type changes.~~ Done. A changed type needs a new id.
2. ~~Adopt the stream definition in §9.4.~~ Done by removing `Stream`. The Java `Stream` type still has to follow.
3. ~~Replace `Constraint` with ranges and make array bounds mandatory.~~ Done, except that `Constraint` stays.
   The Java `Array` still has to follow: write the count as `VariableLengthInteger(8)` without subtracting
   the minimum (`computeCountVarintBytes`).
4. ~~Rewrite the transformation language, §Wiring and §Virtual Modalities to the model in §9.4.~~ Done.
5. Settle the open details in §9.4 before writing any VM code, starting with how the host knows which values an output was
   computed from.

# Proposal: Two-Wire CAN Support

*Draft proposal — for decision. Not normative.*

Written against `README.md` as of commit `5ca9cd1`. Line references are to that commit.

## 1. Question

Should SCAN support the two-wire CAN bus (classical CAN 2.0, CAN FD, and by extension the
NMEA 2000 / SAE J1939 networks built on it), and if so, how?

The question matters mostly for the *Marine* and *Automotive* goals (`README.md:20-22`).
Boats and vehicles already have a CAN backbone. It is cheap, two-wire, carries power,
tolerates electrical noise, and arbitrates by priority in hardware. Today the spec defines
the Internet Layer as TCP/IP only (`README.md:95-104`), so a SCAN device cannot sit on a
CAN bus at all.

## 2. Constraints from the current spec

Any option has to keep these properties:

1. **End-to-end Noise between logical peers.** The 32-byte `PeerAddress` is the identity
   (`README.md:524`). Nothing below the Logical Layer may need keys.
2. **No central component.** That rules out a bus master, a central address allocator, and
   a registry.
3. **The Internet Layer contract is small.** It provides two primitives
   (`README.md:97-104`):
   - a reliable, ordered byte stream between two physical peers (today TCP), and
   - a segment-wide datagram broadcast for `Advertisement` / `AdvertisementRequest`
     (today UDP multicast).

   Everything else (framing, chunking, multiplexing, liveness via `Heartbeat`) is already
   in the Logical Layer. That is what makes a non-IP binding thinkable at all.
4. **In-order delivery per logical connection.** Noise uses counter nonces, so a payload
   frame that arrives out of order or is silently lost fails decryption and closes the
   connection (`README.md:656-658`). Under the Resolution Principle this is *correct*
   (reconnect, resend current state). But it has to be rare, not routine.
5. **Logical frames are at most 1200 bytes** (`README.md:466-470`). The cap is justified by
   the IPv6 minimum MTU, but it is also the Logical Layer's buffer-size contract.
6. **Priority is per connection on the wire.** DSCP is set per socket to the highest
   effective priority of the connection's subscriptions (`README.md:2748-2750`).

## 3. What CAN offers and costs

| | Classical CAN (2.0B) | CAN FD | CAN XL |
|---|---|---|---|
| Max payload / frame | 8 B | 64 B | 2048 B |
| Typical bit rate | 250-500 kbit/s (NMEA 2000: 250) | 500 kbit/s arbitration, 2-5 Mbit/s data | up to ~10-20 Mbit/s data |
| Addressing | none, 11/29-bit identifier = priority + meaning | same | same, plus an 8-bit SDU type field |
| Delivery | link-level ACK and auto-retransmit; in order per identifier; a full receive buffer drops silently | same | same |
| Hardware today | everywhere, incl. ESP32 (TWAI) | common on newer MCUs (STM32G4/H7, NXP S32K, ...) | early silicon |

CAN has no node addresses and no broadcast/unicast distinction: every frame reaches
every node, and the identifier is both the arbitration priority and the meaning. Every
higher protocol (J1939, NMEA 2000, CANopen, ISO-TP) defines its own address scheme inside
the identifier.

### 3.1 Cost of SCAN messages on CAN

A typical small `State` (float value, short modality reference) is about **27 bytes on
the wire**: 1 byte of `Frame` header (both peer options absent, 4-bit discriminator),
about 2 bytes of payload length, about 8 bytes of plaintext `State`, and a **16-byte
AES-GCM tag**. The tag alone is two classical CAN frames.

| Message | Size | Classical CAN frames (ISO-TP) | CAN FD frames |
|---|---|---|---|
| Small `State` | ~27 B | 4 + 1 flow control | 1 |
| `InitiateHandshake` (both peer keys, protocol name, `e` + tag) | ~150 B | ~22 + flow control | 3 |
| `ContinueHandshake` (peers omitted) | ~50 B | ~8 | 1 |
| `Advertisement`, one identity | ~38 B | 6 | 1 |
| 1 MiB firmware image | | ~90 s, bus saturated at 250 kbit/s | ~5-10 s at 2 Mbit/s data phase |

For comparison, an NMEA 2000 wind or heading PGN is **one** 8-byte frame.

### 3.2 No payload broadcast

NMEA 2000 sends each reading once and every node reads it. SCAN cannot do that: each
subscriber has its own Noise session, so **N subscribers cost N encrypted copies**. On
switched Ethernet that is invisible. On a shared bus it multiplies the load. A GPS at
10 Hz with three subscribers (chartplotter, autopilot, display) is 30 messages/s. On
classical CAN that is ~150 frames/s, about 8% of a 250 kbit/s bus for one sensor. On CAN
FD it is 30 frames/s.

This follows directly from per-device authorization and end-to-end encryption. It is the
price of the security that `COMPARISON.md` §11 lists as SCAN's main advantage over NMEA
2000, and no CAN binding can remove it.

## 4. Options

### Option A: Not supported. Use 10BASE-T1S for two-wire installs

Keep the Internet Layer IP-only. Point every "I want a two-wire multidrop bus" use case at
10BASE-T1S, which the spec already recommends (`README.md:2694-2698`). 10BASE-T1S is
also a single twisted pair, multidrop, and has deterministic PLCA access. It is Ethernet,
so SCAN runs on it unchanged. The newly published IEEE 802.3da (2026) amendment improves
10BASE-T1S multidrop segments, including power delivery over the data pair. Check its
final length and node-count figures before quoting them in the spec.

- **Addressing, security, discovery:** unchanged. Multicast advertisements work because
  a T1S segment is an Ethernet L2 segment.
- **Pros:** zero spec change. One protocol everywhere. Keeps the "single network"
  argument in `COMPARISON.md` intact.
- **Cons:** does nothing for the installed CAN base. A classic 10BASE-T1S segment is much
  shorter than a 250 m NMEA 2000 backbone, so long runs need switches. T1S PHYs are newer
  and less common in the hobby/DIY space than a CAN transceiver.

### Option B: Application-layer bridge to legacy CAN protocols

A *bridge device* is an ordinary SCAN device with its own identity, enrolled like any
other. It sits on both networks. On the CAN side it speaks NMEA 2000, J1939 or CANopen
natively. On the SCAN side it exposes the decoded data as modalities: a `heading`
modality backed by PGN 127250, an `engineRpm` modality backed by PGN 127488, and so on.
Writes to its modalities become CAN messages where the legacy protocol allows control.

This is the same pattern the spec already uses for radio devices (`README.md:39-40`).
Signal K and the many NMEA 2000-to-WiFi gateways do the same job today.

- **Addressing:** the bridge has one `PeerAddress`. Legacy devices behind it have no
  SCAN identity. They show up as modalities of the bridge (or as modality instances
  keyed by NMEA NAME / source address).
- **Security:** honest about its limits. The SCAN side is end-to-end secure up to the
  bridge. The CAN side keeps NMEA 2000's zero security, so a spoofed PGN on the bus
  becomes a correctly signed SCAN `State`. The bridge is the trust boundary, and admin
  tools should mark its modalities that way (compare the "safety flags" item in
  `TODO.md`).
- **Discovery:** normal SCAN discovery for the bridge. The bridge discovers legacy
  devices through the legacy protocol (address claim, product information PGNs) and may
  expose them through `scan.vmods` / modality listing.
- **Resolution Principle:** PGNs are mostly periodic "current value" broadcasts, so they
  map cleanly onto `State`. Command-style PGNs (NMEA 2000 group function 126208) do not,
  and the bridge has to wrap them in a state-shaped modality.
- **Pros:** no core spec change. Uses the whole installed base. Brings data from legacy
  devices into SCAN wiring and transforms, which is where SCAN adds value.
- **Cons:** not end-to-end. The PGN-to-modality mapping is a large catalog. NMEA 2000's
  spec is paywalled, so a reference mapping would lean on canboat's reverse engineering.

### Option C: Native SCAN-over-CAN transport binding

Define a second Internet Layer binding next to TCP/IP, so a SCAN device with only a CAN
transceiver is a full SCAN peer: Noise, modalities, wiring and all. The Logical Layer and
everything above stay byte-for-byte the same. The binding has to supply the two
primitives from §2.3.

**Bus addressing.** Each physical node claims an 8-bit *bus address*, and that address
goes into the 29-bit identifier. A node announces its claim in an `Advertisement`
broadcast that carries its `PeerAddress`. On collision, the numerically lower
`PeerAddress` keeps the address, and the other node picks a new one. This is J1939
address claiming with the 32-byte key as the NAME. It needs no allocator, so it stays
inside the "no central component" rule.

**Identifier layout (29-bit, sketch):**

```
 28..27  priority      (00 Critical, 01 Normal, 10 Management, 11 Bulk; lower wins)
 26      kind          (0 = connection stream, 1 = presence broadcast)
 25..16  reserved / protocol tag (lets SCAN share a bus with other protocols)
 15..8   destination bus address (0xFF = broadcast)
  7..0   source bus address
```

Because source and destination are both in the identifier, no two nodes ever transmit
the same identifier with different data. CAN requires that.

**Reliable ordered stream (TCP replacement).** Use ISO-TP (ISO 15765-2) per
(source, destination) pair to segment each logical frame of up to 1200 bytes. ISO-TP
works on classical CAN and CAN FD, provides receiver flow control (block size, STmin) as
the analogue of the TCP window, and is already in Linux SocketCAN (`CAN_ISOTP`) and most
automotive stacks. CAN's link-level ACK and retransmit covers bit errors. A silent drop
from a full receive buffer becomes an ISO-TP timeout or a Noise decryption failure.
Either way the connection closes and the Resolution Principle recovery runs.

**Ordering and priority.** CAN controllers send the lowest identifier first, so frames
with different priorities overtake each other. That would break Noise nonces (§2.4). The
binding therefore fixes priority *per logical connection*, set to the highest effective
priority of its subscriptions. That is exactly the DSCP rule (`README.md:2748`), so the
spec's semantics do not change. The gain over Tier 1 DSCP is that arbitration is real
and per frame: a Critical frame waits at most one frame time, about 0.5 ms on classical
CAN and less on CAN FD, behind a Bulk transfer.

**Discovery.** `Advertisement` and `AdvertisementRequest` go out as broadcast frames
(destination 0xFF). The birth burst, generation counter and solicitation rules carry
over unchanged. The `port` field has no meaning on CAN (see §6).

**Liveness.** `Heartbeat` is unchanged. At the 1 s default, 100 connections on one bus
cost ~100 frames/s, about 5% of a 250 kbit/s bus. Busy connections suppress heartbeats
anyway.

**Reaching IP.** A *CAN-IP gateway* is a gateway in the existing sense
(`README.md:250-335`): CAN on the inside face, TCP+TLS-PSK on the outside. It advertises
the bus's identities, relays logical frames, and has no keys, so end-to-end encryption is
preserved. Only the inside-face cache changes, from `(IP, port)` to bus address.

**Bring-up.** Zero-configuration in the same sense as Ethernet: plug in, claim an
address, advertise, get enrolled over the bus. No credential delivery is needed.

Sub-variants:

- **C1: classical CAN (8-byte frames).** Works on paper. In practice every small `State`
  becomes 5 frames, the handshake ~25, and fan-out multiplies both (§3.1-3.2). It would
  deliver a fraction of NMEA 2000's useful throughput on the same wire.
- **C2: CAN FD (64-byte frames).** A small `State` is one frame and a handshake is four.
  Bulk transfers are slow but usable. This is the only variant where SCAN-native on CAN
  is efficient.
- **C3: CAN XL.** A 2048-byte frame holds a whole SCAN frame. CAN XL can also tunnel
  Ethernet frames directly (CiA 611-1 SDU types), which turns it into Option D for free.
  Hardware is too early to design for.
- **C-shared: tenant on an existing NMEA 2000 / J1939 bus.** Use J1939 proprietary
  addressable PGNs (Proprietary A, PGN 0xEF00) with the J1939-21 transport protocol
  (RTS/CTS, up to 1785 bytes, enough for a 1200-byte SCAN frame). Take part in J1939
  address claiming with a NAME. Certified devices ignore the unknown proprietary
  traffic. This adds SCAN devices to an existing boat backbone without new cable. But it
  is classical CAN at 250 kbit/s (C1's costs) on a bus already loaded by NMEA traffic,
  and it depends on NMEA's address space and conventions.

### Option D: IP over CAN, SCAN unchanged

Carry IPv6 over CAN and run SCAN on top without changes. The only concrete proposal,
6LoCAN (draft-wachter-6lo-can, 2019), was an individual IETF draft that was never
adopted. Zephyr's experimental implementation did not survive. TCP/IPv6 headers on 8- or
64-byte frames make Option C's overhead worse, and the IPv6 minimum MTU of 1280 needs
heavy fragmentation. The only form of this that makes sense is CAN XL Ethernet tunneling
(see C3), and that is not available yet.

## 5. Comparison

| | A: T1S only | B: Bridge | C1: CAN native | C2: CAN FD native | C-shared | D: IP over CAN |
|---|---|---|---|---|---|---|
| Core spec change | none | none (informative section) | new binding | new binding | new binding | none |
| End-to-end security | yes | **no** (ends at bridge) | yes | yes | yes | yes |
| Uses legacy CAN devices | no | **yes** | no | no | coexists only | no |
| Reuses existing CAN cable | no | yes | yes | if FD-capable | **yes** | yes |
| Small-`State` efficiency | high | n/a | poor (~5 frames) | good (1 frame) | poor | very poor |
| Hardware arbitration | PLCA (deterministic) | n/a | yes | yes | yes | yes |
| Implementation cost | none | per protocol catalog | high | high | high | medium + unmaintained |
| Fits "no central component" | yes | yes | yes | yes | yes | yes |

## 6. Spec changes Option C would force

If C2 is adopted later, these spots in `README.md` assume IP and would need work. They are
flagged here, not fixed:

1. **Internet Layer is defined as TCP/IP** (`README.md:95-104`). It needs to become
   "transport binding" with TCP/IP as the mandatory binding and CAN FD as an optional one.
   The two-primitive contract is already written that way, so this is mostly reframing.
2. **`Advertisement.port` / `AdvertisementRequest.port` are IP-specific**
   (`README.md:512-516`). On CAN the bus address is in the identifier and the port is
   meaningless. Options: an optional field, a binding-specific "locator" union, or
   defining `port` as ignored on non-IP bindings.
3. **The 1200-byte rationale cites the IPv6 MTU** (`README.md:466-470`, `:416-422`). The
   cap should stay as the Logical Layer's buffer contract, with a rationale that does not
   depend on IP.
4. **DSCP table** (`README.md:2741-2746`) needs a sibling mapping to CAN priority bits.
5. **Gateway inside-face cache** is described in `(IP, port)` terms (`README.md:316-321`).
6. **Bring-Up Requirements** (`README.md:2286-2301`) list only Ethernet and WiFi. A CAN
   line would be "no additional requirement", like Ethernet.
7. **`COMPARISON.md` §11** says SCAN replaces NMEA 2000's dual-network split by running on
   TCP/IP. With a CAN binding, the deterministic-delivery and physical-robustness
   arguments there would change.

Changes 2 and 3 are worth making on their own merits, since they only remove an
accidental IP dependency from the Logical Layer. They can be done without committing to a
CAN binding.

## 7. Recommendation

1. **Adopt Option B now.** Add a short informative section that defines the
   *legacy-bus bridge* pattern: a normal SCAN device, an explicit trust boundary, and
   modalities marked as unauthenticated-origin. A reference NMEA 2000 bridge is the
   fastest way to make SCAN useful on real boats, and it needs no normative change. The
   PGN-to-modality catalog belongs in a wiring/transform repository, not in the core spec.
2. **Keep Option A as the answer for new two-wire installs.** Strengthen the existing
   10BASE-T1S paragraph with the 802.3da update once its final figures are checked.
3. **Reject C1, C-shared and D.** Classical CAN cannot carry per-connection encrypted
   traffic efficiently (§3), and sharing an NMEA 2000 bus inherits its 250 kbit/s budget
   and address-claim politics. IP over CAN has no maintained standard.
4. **Defer C2 (CAN FD native), and prepare for it cheaply.** Do the two decoupling edits
   from §6 (port field, 1200-byte rationale) so the Logical Layer has no IP assumption
   left. Then a CAN FD binding can later be written as a separate, optional binding
   document without touching the Logical Layer. Write it once there is a concrete target:
   a vehicle or boat retrofit where Ethernet/T1S cannot be routed and CAN FD hardware is
   available. Revisit C3 when CAN XL silicon is common, because Ethernet tunneling over
   CAN XL would make it Option A on CAN wiring.

## 8. Decisions needed

- Is B (bridge) acceptable given that it is explicitly **not** end-to-end secure on the
  CAN side?
- Should the two decoupling edits (§6 items 2 and 3) go ahead now, independent of CAN?
- Is there a concrete deployment that needs SCAN-native devices on CAN (C2) soon, or can
  it wait for demand?

If accepted, the follow-ups are: a `TODO.md` entry for the CAN FD binding, the
informative bridge section in `README.md`, and a `COMPARISON.md` note.

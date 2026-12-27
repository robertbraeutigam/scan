# SCAN Requirements

*Draft Version*

What SCAN must achieve, separate from how it does so. `README.md` and `TYPES.md` describe the solution.
This document is what a design decision is checked against, much like a unit test.

## Checking a decision

1. State the decision in one sentence.
2. Go through the table below, and open a section only if the decision touches it.
3. If a requirement is broken, do one of three things: change the design, list the case under
   [Accepted trade-offs](#accepted-trade-offs), or change the requirement.
4. If the solution costs more than the problem justifies (COST-1), look for a cheaper one that still meets the other
   requirements.

| Code | SCAN is | Meaning |
|---|---|---|
| **DO** | useful | Devices can observe, control and manage each other |
| **OWN** | independent | The owner needs no server, company or authority |
| **SEC** | secure | It is safe on a network that cannot be trusted |
| **SAFE** | careful | A device never acts on something it may have misunderstood |
| **HEAL** | self-healing | After a fault, everything returns to the right state by itself |
| **JOIN** | open-ended | Devices that were not designed for each other can be connected |
| **SMALL** | small | It runs on cheap microcontrollers |
| **EASY** | easy | An ordinary person can set it up and find out what is wrong |
| **FAST** | fast | The newest value arrives as soon as possible, without wasted traffic |
| **COST** | proportionate | Nothing costs more than it is worth |

**Everything under DO must be possible. The rest is in order of priority:** if two requirements pull in
different directions, the higher one wins. A decision may go against the order, but only if it is listed
as an exception.

**COST is outside this order.** It is never a reason to break another requirement, but a reason to look for a better
solution.

*(proposed)* marks a requirement that the other documents do not state.

## DO: observe, control and manage

In homes, buildings, vehicles and boats:

- **DO-1** A device can observe the state of another, and is told when it changes.
- **DO-2** A device can set the state of another.
- **DO-3** Several devices can act as one: any of three switches controls both lamps, and all five agree.
- **DO-4** Values from several devices can be combined, such as the average of two sensors.
- **DO-5** A value can be a single bit, content larger than the device's memory (firmware), or a feed
  that never ends (logs).
- **DO-6** Every device is managed the same way, whoever made it: take ownership, reset, configure, grant
  access, update, diagnose, back up.
- **DO-7** Devices reach each other across networks, including over the internet and from behind a
  firewall.

## OWN: no server, company or authority

- **OWN-1** Once set up, two devices work together with nothing else on the network.
  *Rules out: brokers, coordinators, hubs, a converter in the middle.*
- **OWN-2** Anyone can build, sell and use a device without permission, fees or special parts.
  *Rules out: certificate authorities, assigned identifiers, certification.*
- **OWN-3** Devices never need the internet.
  *Rules out: cloud accounts, looking up types or translations online.*

## SEC: safe on an untrusted network

- **SEC-1** Only the two devices talking can read or change what they say, whatever lies between them.
  *Rules out: encryption that ends at a gateway.*
- **SEC-2** Recorded traffic stays secret even if keys leak later.
  *Rules out: encrypting directly with long-lived keys.*
- **SEC-3** A device does only what the caller has the right to, decided per function.
  *Rules out: all-or-nothing access, trusting everyone on the local network.*
- **SEC-4** A compromised device gives away only its own access *(proposed)*.
  *Rules out: showing stored keys to anyone who may read the settings.*
- **SEC-5** Whoever holds the device can start over with it, but learns nothing about its past.
  *Rules out: lockout after losing a key, a reset that keeps data.*

## SAFE: never act on a misunderstanding

- **SAFE-1** If two devices disagree on the format of a value, neither acts on it and the user is told.
  *Rules out: decoding after an unnoticed type change.*
- **SAFE-2** The sender guarantees that a value is valid, and the receiver survives one that is not.
  *Rules out: relying on the receiver to notice bad values.*
- **SAFE-3** A device finds out within seconds, or faster on request, that one it relies on is gone.
  *Rules out: treating the last known value as good forever.*
- **SAFE-4** Nothing a user installs on a device can hang it or exhaust its memory.
  *Rules out: general-purpose scripts, programs whose memory use is only known while running.*

## HEAL: recover without help

- **HEAL-1** Losing, repeating or reordering messages costs detail, never meaning. This is the
  *Resolution Principle*. *Rules out: commands, increments, toggles, running totals.*
- **HEAL-2** After a crash, power cut or network failure, devices return to the right state on their own.
  *Rules out: resynchronizing by hand.*
- **HEAL-3** A failed device affects only what depends on it.
  *Rules out: elected leaders, membership lists.*
- **HEAL-4** Devices connected in a circle settle down.
  *Rules out: writing to a shared state because that state changed.*

## JOIN: connect what was not designed to fit

- **JOIN-1** A new kind of device works with existing ones without changing their firmware or a standard.
  *Rules out: an agreed catalogue of messages or device classes.*
- **JOIN-2** What a device offers, and what it means, can be learned from the device itself.
  *Rules out: separate schema files, dropping names and units.*
- **JOIN-3** Adding a function to a device does not break connections to its other functions.
  *Rules out: numbering that shifts with a firmware update.*

## SMALL: run on cheap microcontrollers

- **SMALL-1** A complete device fits a microcontroller with 64 KB of RAM *(proposed)*.
  *Rules out: a second set of cryptographic algorithms, large buffers per connection.*
- **SMALL-2** A simple device stays simple.
  *Rules out: making every device carry what only complex ones need.*
- **SMALL-3** No value has to fit in memory as a whole, and the memory needed is known in advance.
  *Rules out: arrays without an upper bound, collecting a whole message before processing it.*
- **SMALL-4** The protocol never needs permanent storage for what changes in normal operation.
  *Rules out: saving counters, sessions or shared state.*
- **SMALL-5** Hard work happens in the admin tool, not on the device.
  *Rules out: devices that parse type definitions, compile or translate.*

## EASY: set up by an ordinary person

- **EASY-1** Getting a device running takes a scan of its code and a choice of network.
  *Rules out: typing addresses, editing files.*
- **EASY-2** Ordinary connections are drag and drop, and writing a transformation is the exception.
  *Rules out: types so specific that a switch rarely fits a lamp.*
- **EASY-3** When something does not work, the device says what and why, in the user's language
  *(proposed)*. *Rules out: silent failures, bare error codes.*
- **EASY-4** A broken device can be replaced without setting up its neighbours again *(proposed)*.
  *Rules out: backups that only the original device can read.*

## FAST: the newest value, soon

- **FAST-1** The newest value goes out as soon as the network and the receiver allow.
  *Rules out: queues of old values, encodings that hold a value back until more data follows.*
- **FAST-2** A large transfer never holds up an urgent value.
  *Rules out: one message at a time per connection.*
- **FAST-3** It can steer a boat: under 10 ms one way, with under 1 ms jitter, on a suitable network.
  *Rules out: waiting for a confirmation before sending the next value.*
- **FAST-4** Values are sent only to those who want them, and no more often than they asked.
  *Rules out: periodic broadcasts, polling, confirming every message.*
- **FAST-5** Messages are compact, and what both sides already know is not sent.
  *Rules out: types, names or text identifiers with every value.*
- **FAST-6** In normal operation, when network and receiver keep up, values are simply sent, and nothing but
  TCP controls the flow. Extra messages are allowed only once a receiver can not keep up.
  *Rules out: acknowledgements, asking before sending, waiting for permission to continue.*

## COST: in proportion

- **COST-1** What a solution costs is in proportion to the problem it solves. The cost is complexity, traffic, memory and
  computation. The size of the problem is how often it occurs, and how much harm it does.
  *Rules out: extra bytes in every message, or a mechanism of its own, for something that almost never happens.*

A rare problem still has to be solved. If the solution is out of proportion, the design is not finished, and the search
continues until a proportionate one is found. Ideally a rare case costs nothing until it occurs. FAST-6 applies the same idea
to flow control.

## Accepted trade-offs

Requirements that a decision knowingly breaks. The last two are **exceptions**: they go against the order
of priority.

| Decision | Gains | Gives up |
|---|---|---|
| No agreed message formats; differences are bridged when connecting | JOIN-1, OWN-2 | EASY-2: someone may have to write a transformation |
| Keys that stand for a role and can be shared, instead of certificates | OWN-2 | SEC-4: devices that share a key fall together |
| Every device carries wiring, transformations and all management functions | OWN-1, JOIN-1, DO-6 | SMALL-2 |
| Any change to a type stops the connection until it is renewed | SAFE-1 | EASY-2: even harmless changes need the admin tool |
| A slow instance slows down its connection, instead of being paused by messages of its own | SMALL-2, FAST-6 | FAST-2, FAST-3: a critical value can be late, typically about 0.1 s, but up to about 10 s, if the same peer also sends a large value to a slow instance |
| **Exception:** continuous video runs outside SCAN, which only says where to find it | HEAL-1 | SEC-1, DO-7: SCAN neither encrypts it nor carries it through gateways |
| **Exception:** changed rights apply only to new connections | Keys can be replaced without interruption, which is not itself a requirement | SEC-3: withdrawn rights last until the caller reconnects |

## Not required

A design is not at fault for lacking these:

- Delivering every value, or confirming that one arrived. Only the newest counts.
- Counting, toggling or remembering in a transformation. That belongs in firmware.
- Direct participation of devices without IP, such as Bluetooth or LoRaWAN. They need a gateway.
- Guaranteed timing on ordinary network hardware.
- Switching to another network path without a noticeable gap.
- Hiding which devices exist from others on the same local network, or keeping those from disrupting it.

## Not decided yet

Until these are settled, the related requirements cannot really be tested:

- **Smallest device.** Is 64 KB of RAM right, and how much flash? Decides SMALL-1, and whether every
  device can carry all mandatory functions.
- **Largest network.** No document says how many devices one network must support. Affects discovery and
  gateways.
- **Sleeping devices.** Must a battery sensor that wakes for a few milliseconds be supported? Affects
  SAFE-3, connection setup, and which side connects.

## Changing this document

A requirement says what must be true, not how. If no design could break it, it does not
belong here. Codes are never reused, so that commits and reviews can refer to them.

# GPRS Packet Core Analysis

This two-host lab uses **Osmocom sgsnemu**, **OsmoGGSN**, and **Wireshark** to trace a GPRS packet data context from activation to routed traffic. The capture shows GTP control signalling on the Gn interface, an ICMP exchange inside GTP-U, and a second exchange forwarded through the GGSN with source NAT.

[Packet analysis](docs/packet-analysis.md) · [Wireshark evidence](evidence/README.md) · [Download the sanitised capture](evidence/captures/gprs-gn-public.pcapng)

## Findings

| Finding | Evidence |
| --- | --- |
| The GGSN accepted the PDP context and assigned `172.16.222.5` for the run used in the traffic analysis. | [Public frames 3–4](docs/packet-analysis.md#pdp-context-activation) show APN `internet`, NSAPI `0` as sent by the emulator, and success cause `128`. |
| The subscriber’s ICMP packet travelled inside a GTP-U tunnel. | [Public frames 5–6](docs/packet-analysis.md#gtp-u-encapsulation) show the request and reply. The outer IPv4, UDP and GTP-U headers add **40 bytes** to the inner IPv4 packet. |
| The GGSN forwarded the subscriber’s traffic using NAT. | [Public frames 7–10](docs/packet-analysis.md#forwarding-and-nat) show the same ping before and after source translation and on its return. |

## Packet path

```mermaid
sequenceDiagram
    participant S as SGSN emulator
    participant G as GGSN
    participant H as ICMP destination
    S->>G: Create PDP Context Request
    G-->>S: Accepted with assigned PDP address
    S->>G: GTP-U echo request
    G->>H: Forwarded ICMP with translated source
    H-->>G: ICMP echo reply
    G-->>S: GTP-U echo reply
```

The two Gn endpoints were the SGSN emulator at `192.168.137.183` and the GGSN at `192.168.137.44`. The subscriber address was in a separate PDP pool. The experiment used software endpoints and a local WLAN. The capture covers the Gn interface and the forwarding visible from the lab host.

## Reproduce the checks

Open the [public capture](evidence/captures/gprs-gn-public.pcapng) in Wireshark. Start with `gtp || icmp`, then use the frame numbers in the table. The [frame map](evidence/frame-map.csv) connects the public excerpt to the original recording. The [evidence notes](evidence/README.md) describe the fields removed before publishing.

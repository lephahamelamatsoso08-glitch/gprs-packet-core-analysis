# Packet analysis

The public frame numbers below refer to [gprs-gn-public.pcapng](../evidence/captures/gprs-gn-public.pcapng). The [frame map](../evidence/frame-map.csv) includes the original numbers and timestamps.

## PDP context activation

The captured Gn link uses **GTPv1-C over UDP 2123**. In the last activation exchange before the selected traffic, the SGSN emulator and GGSN exchange Echo messages at original frames **550–551** before creating the PDP context.

| Public frame | Original frame | Direction | Packet evidence |
| ---: | ---: | --- | --- |
| 3 | 552 | SGSN emulator → GGSN | Create PDP Context Request with header TEID `0`, sequence number `0x6401`, APN `internet`, and NSAPI `0`. The End User Address IE indicates IPv4 and contains no requested address. |
| 4 | 553 | GGSN → SGSN emulator | Create PDP Context Response with sequence number `0x6401`, cause `128` (accepted), and End User Address `172.16.222.5`. |

The request and response are **203.666 µs** apart in this capture. Both peers advertised `0x00000001` for user-plane traffic addressed to them in this run. A TEID identifies the receiving tunnel endpoint. The same numeric value at both peers therefore describes two endpoints.

Earlier successful exchanges at frames **33–34** and **317–318** assigned `172.16.222.4` and `172.16.222.5` respectively. The activation at **552–553** assigns the `.5` address used by the selected traffic.

The request genuinely carries NSAPI **0**. That is the emulator’s observed behaviour. In the mobile-side signalling specification, the normal PDP-context NSAPI range is **5–15**. An NSAPI identifies an active context within a mobile station’s scope. The same subscriber needs distinct NSAPIs for simultaneous contexts, and a released value can be reused later.

## GTP-U encapsulation

Public frames **5–6** are an ICMP Echo Request and Echo Reply, identifier **9** and sequence **6**. Both use **UDP 2152** and the receiving endpoint’s GTP-U TEID `0x00000001`.

| Layer | Request (public frame 5) | Reply (public frame 6) |
| --- | --- | --- |
| Outer IPv4 | `192.168.137.183` → `192.168.137.44` | `192.168.137.44` → `192.168.137.183` |
| Inner IPv4 | `172.16.222.5` → `172.16.222.0` | `172.16.222.0` → `172.16.222.5` |

Frame 5 has an outer IPv4 total length of **124 bytes** and an inner IPv4 total length of **84 bytes**. The difference is **40 bytes**, made up of outer IPv4 (**20**), UDP (**8**), and GTP-U (**12**). The GTP-U sequence flag adds a four-byte optional header block. The ICMP payload is **56 bytes**, including the ping timestamp area and padding.

The two frames are **0.277125 ms** apart at the capture point. This measurement describes the observed request-to-reply interval in this sample.

## Forwarding and NAT

The public capture includes four views of an ICMP exchange with identifier **14** and sequence **1**.

| Public frame | Original frame | Observed packet | Inner or plain source → destination |
| ---: | ---: | --- | --- |
| 7 | 85183 | Echo Request inside GTP-U | `172.16.222.5` → `8.8.8.8` |
| 8 | 85184 | Forwarded Echo Request | `192.168.137.44` → `8.8.8.8` |
| 9 | 85185 | Incoming Echo Reply | `8.8.8.8` → `192.168.137.44` |
| 10 | 85186 | Echo Reply inside GTP-U | `8.8.8.8` → `172.16.222.5` |

The request’s source changes from the assigned PDP address to the GGSN’s WLAN address. The returning packet is translated back to the subscriber address and re-encapsulated. These packets support source NAT and return forwarding through the lab GGSN. The captured request-to-reply interval between frames **7** and **10** is **14.782473 ms**.

## Wireshark display filters

| Goal | Display filter |
| --- | --- |
| Review GTP and ICMP traffic | `gtp \|\| icmp` |
| Compare the activation request and response | `frame.number == 3 \|\| frame.number == 4` |
| Inspect the local tunneled ping | `frame.number >= 5 && frame.number <= 6` |
| Follow the NAT exchange | `frame.number >= 7 && frame.number <= 10` |

For a GTP-U packet, expand **outer IPv4 → UDP → GTP → inner IPv4 → ICMP**. Read the outer and inner endpoints separately.

## References

- [Osmocom OsmoGGSN user manual](https://downloads.osmocom.org/docs/osmo-ggsn/master/osmoggsn-usermanual.pdf)
- [ETSI TS 129 060 — GTP on Gn and Gp](https://www.etsi.org/deliver/etsi_ts/129000_129099/129060/17.02.00_60/ts_129060v170200p.pdf)
- [3GPP TS 24.008 §10.5.6.2 — NSAPI](https://www.itecspec.com/3gpp/24.008/s/10.5.6.2)

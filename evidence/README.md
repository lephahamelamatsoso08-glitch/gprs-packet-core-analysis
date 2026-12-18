# Capture evidence

Open the [10-packet public capture](captures/gprs-gn-public.pcapng) in Wireshark. The [frame map](frame-map.csv) ties the public frame numbers to the original 112,982-frame recording.

| Public frames | Evidence |
| --- | --- |
| 1–2 | GTP-C Echo Request and Response |
| 3–4 | PDP context request and response, including APN, NSAPI, success cause, and assigned IPv4 address |
| 5–6 | Local tunneled ICMP request and reply |
| 7–10 | Four views of one ICMP exchange across the tunnel and GGSN forwarding path |

The public capture contains selected packets. It uses replacement Ethernet MAC addresses and a replacement capture start date, while preserving inter-packet timing. The PDP context packets omit IMSI, MSISDN, and Protocol Configuration Options. Their lengths and checksums were updated after removing those fields. The APN, NSAPI, TEIDs, sequence numbers, and assigned address were preserved.

The original recording and report remain private. The original screenshots include host MAC addresses or subscriber details. This repository uses the sanitised Wireshark capture and frame references as evidence.

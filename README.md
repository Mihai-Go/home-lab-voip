# VoIP Home Lab - Asterisk, PJSIP, SIP Analysis

A hands-on voice infrastructure lab built on Apple Silicon, running Asterisk 22 with PJSIP, two registered softphones, and full SIP trace analysis using sngrep and Wireshark.

## What This Is

This lab replicates a core subset of what a voice support engineer deals with day to day: setting up a PBX, registering endpoints, making calls, and diagnosing failures from protocol traces.

It is not a tutorial project. It is a working lab with real failure scenarios introduced and diagnosed from the packet level up.

## Stack

| Component | Version | Role |
|---|---|---|
| Apple M4 MacBook Air | macOS 26 | Host |
| UTM | latest | ARM virtualization |
| Ubuntu Server | 26.04 LTS ARM64 | Guest OS |
| Asterisk | 22.5.2 | SIP PBX (PJSIP) |
| Linphone | 6.1.2 | Softphone - extension 1001 |
| Zoiper | free | Softphone - extension 1002 |
| sngrep | latest | Live SIP monitoring |
| Wireshark | latest | PCAP capture and analysis |
| tcpdump | latest | Server-side packet capture |

## Why Ubuntu and Not Something Else

Ubuntu 26.04 LTS ARM64 has the best package support and documentation coverage for Asterisk, Docker, and the rest of the tooling used here. Asterisk 22 ships cleanly from the Ubuntu repos with no compilation required. For a lab focused on protocol behaviour rather than OS administration, this removes unnecessary friction.

---

## Lab Setup

### VM Configuration

2048 MB RAM, 2 CPU cores, 20 GiB storage. Network handled automatically by UTM's DHCP, which assigned 192.168.64.9.

![VM IP address confirmed via ip a](screenshots/vm-ip-address.png)

### Asterisk Install

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install asterisk -y
sudo systemctl start asterisk
sudo systemctl enable asterisk
```

![Asterisk active and running](screenshots/asterisk-status.png)

Ubuntu 26.04 ships Asterisk 22, which uses **PJSIP** as its SIP channel driver. The legacy `chan_sip` module was removed in Asterisk 21. All endpoint configuration is in `pjsip.conf`, not `sip.conf`. Commands like `sip reload` and `sip show peers` do not exist in this version.

The `radcli` errors on startup are harmless. Asterisk looks for a RADIUS config file by default. Not using RADIUS, so these are safely ignored.

Confirming PJSIP stack is loaded:

```bash
sudo asterisk -rx "module show like pjsip"
```

![PJSIP modules loaded](screenshots/pjsip-modules.png)

### PJSIP Configuration

`/etc/asterisk/pjsip.conf` (appended to bottom of existing file):

```
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

[1001]
type=endpoint
context=default
disallow=all
allow=ulaw
allow=alaw
auth=auth1001
aors=1001

[auth1001]
type=auth
auth_type=userpass
username=1001
password=pass1001

[1001]
type=aor
max_contacts=1

[1002]
type=endpoint
context=default
disallow=all
allow=ulaw
allow=alaw
auth=auth1002
aors=1002

[auth1002]
type=auth
auth_type=userpass
username=1002
password=pass1002

[1002]
type=aor
max_contacts=1
```

After reload, both endpoints show as Unavailable until a softphone registers:

![Endpoints loaded, awaiting registration](screenshots/endpoints-unavailable.png)

### Dial Plan

`/etc/asterisk/extensions.conf` (appended to bottom):

```
[default]
exten => 1001,1,Dial(PJSIP/1001,20)
exten => 1001,2,Hangup()

exten => 1002,1,Dial(PJSIP/1002,20)
exten => 1002,2,Hangup()
```

**Note:** dial strings must use `PJSIP/` not `SIP/`. Using `SIP/` with Asterisk 22 produces `cause 66 - Channel not implemented` because chan_sip does not exist. This was the first failure encountered and diagnosed using `sudo asterisk -rvvv`.

### Softphone Configuration

**Linphone (extension 1001)**
- Username: 1001
- SIP Domain: 192.168.64.9
- Password: pass1001
- Transport: UDP

**Zoiper (extension 1002)**
- Username: 1002
- Hostname: 192.168.64.9
- Password: pass1002
- STUN: disabled

STUN must be disabled on Zoiper. With STUN enabled, Zoiper advertises the host's public IP in its SIP Contact header instead of the local UTM network address, which causes Asterisk to attempt media delivery to the wrong destination and results in a call failure before any audio path is established.

---

## Labs

### Lab 1 - Basic Call Setup and Registration

After configuring both softphones, the first call attempt failed:

![First call failure before fix](screenshots/first-call-failure.png)

Root cause identified via `sudo asterisk -rvvv`: dial plan was using `SIP/1002` instead of `PJSIP/1002`. Fixed extensions.conf, reloaded, calls connected bidirectionally.

![Linphone outgoing, Zoiper incoming - calls working](screenshots/calls-working.png)

---

### Lab 2 - Live SIP Monitoring with sngrep

```bash
sudo apt install sngrep -y
sudo sngrep
```

![sngrep main view showing call list](screenshots/sngrep-main-view.png)

Selecting a call and pressing Enter opens the ladder diagram with full SIP header detail on the right:

![sngrep clean call flow with SDP detail](screenshots/sngrep-clean-call.png)

The ladder shows the complete flow: INVITE, 100 Trying, 180 Ringing, 200 OK with SDP answer (codec negotiated: PCMU/G711U), ACK, re-INVITE for media renegotiation, and BYE. The SDP section on the right shows exactly what Asterisk offered back to the caller.

---

### Lab 3 - Codec Mismatch

Modified extension 1001's endpoint in `pjsip.conf` to only allow G.729:

![pjsip.conf with g729 only on endpoint 1001](screenshots/pjsip-g729-config.png)

sngrep immediately shows the failure on the next call attempt:

![sngrep showing REJECTED and CANCELLED](screenshots/codec-mismatch-rejected.png)

Opening the call in sngrep shows the full ladder with 603 Decline and the SDP mismatch:

![sngrep 603 Decline ladder with SDP offer](screenshots/sngrep-603-decline.png)

Linphone offered `opus/48000`, `speex/16000`, `speex/8000` in its SDP. The endpoint only accepted G.729. No codec overlap, so Asterisk sent 603 Decline. In a real ticket this maps directly to checking codec configuration on the SBC or endpoint against what the far side accepts.

Reverted to `allow=ulaw` / `allow=alaw` after confirming the failure pattern.

---

### Lab 4 - Authentication Failure

Changed extension 1001's password in `pjsip.conf`:

![auth1001 with wrongpassword set](screenshots/wrong-password-config.png)

![auth1001 with wrongpassword set](screenshots/wrong-password-config.png)

After `pjsip reload`, Linphone attempted registration with its cached credentials:

![Linphone showing authentication required](screenshots/auth-failure-linphone.png)

![Linphone showing authentication required](screenshots/auth-failure-linphone.png)

sngrep captured the repeated 401 challenge cycle:

![sngrep showing repeated 401 Unauthorized](screenshots/sngrep-auth-failure.png)

![sngrep showing repeated 401 Unauthorized](screenshots/sngrep-auth-failure.png)

Three INVITE attempts, each met with 401 Unauthorized, before Linphone gave up. Real-world causes for this pattern: password changed on the server without updating the endpoint, SBC trunk credentials misconfigured, phone factory reset and lost config.

Triage procedure: see repeated 401s in trace, compare credentials configured on the endpoint against what the server expects, fix the mismatch.

---

### Lab 5 - PCAP Capture and Wireshark Analysis

Captured SIP traffic server-side using tcpdump:

```bash
sudo tcpdump -i enp0s1 -w /tmp/sip-capture.pcap port 5060
```

Copied to host and opened in Wireshark with `sip` display filter:

![Wireshark SIP packet list](screenshots/wireshark-packet-list.png)

Used Telephony > VoIP Calls > Flow Sequence to generate the SIP ladder diagram:

![Wireshark flow sequence diagram](screenshots/wireshark-flow-sequence.png)

The negotiated codec in the 200 OK SDP answer is G.711U. The re-INVITE after the first ACK is standard PJSIP behaviour, renegotiating the media path once the call is established. Note that Wireshark traffic had to be captured on `bridge100`, not `en0` or `utun0`, because UTM routes VM traffic through its own virtual bridge interface on macOS.

---

### Lab 6 - Packet Loss Simulation

Applied 20% packet loss to the VM's network interface:

```bash
sudo tc qdisc add dev enp0s1 root netem loss 20%
```

Made a call and held it for 15-20 seconds. Audio degradation was clearly audible, consistent with what users describe as "choppy" or "breaking up" calls. In production, anything above 1-2% packet loss causes noticeable quality issues. 20% represents a severely degraded WAN link or heavily congested network path.

```bash
sudo tc qdisc del dev enp0s1 root netem
```

---

## Key Observations

The SIP `chan_sip` vs PJSIP distinction matters immediately in practice. Any guide written before Asterisk 21 will give the wrong config format and the wrong CLI commands. Knowing which stack you are dealing with before you start is the first real diagnostic step.

The Zoiper STUN issue is a direct real-world parallel. In production, SIP devices behind NAT advertising incorrect contact addresses is a common source of one-way audio or call failures. The fix is the same in principle: ensure the device is advertising the correct IP for the network path being used.

Codec negotiation failures produce different SIP response codes depending on server implementation. Asterisk PJSIP sent `603 Decline` here rather than the more commonly documented `488 Not Acceptable Here`. Both mean the same thing at the diagnostic level: check the SDP offer against the server's accepted codec list.

---

## Repo Structure

```
.
├── config/
│   ├── pjsip.conf
│   └── extensions.conf
├── screenshots/
└── README.md
```

---

## What Is Next

- TLS SIP listener with self-signed cert and Wireshark handshake analysis
- SRTP configuration and encrypted media verification
- RTCP quality metrics during packet loss
- Docker-based monitoring stack (Grafana + Zabbix)
- Python scripts for Asterisk AMI automation
- sngrep filter reference for common triage scenarios

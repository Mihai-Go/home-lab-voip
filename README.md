# VoIP Home Lab - Asterisk, PJSIP, SIP Analysis

A hands-on voice infrastructure lab built on Apple Silicon, running Asterisk 22 with PJSIP, two registered softphones, and full SIP trace analysis using sngrep and Wireshark.

## What This Is

This lab replicates a core subset of what a voice support engineer deals with day to day: setting up a PBX, registering endpoints, making calls, and diagnosing failures from protocol traces.

It is not a tutorial project. It is a working lab with real failure scenarios introduced and diagnosed from the packet level up.

## Stack

| Component            | Version         | Role                       |
| -------------------- | --------------- | -------------------------- |
| Apple M4 MacBook Air | macOS 26        | Host                       |
| UTM                  | latest          | ARM virtualization         |
| Ubuntu Server        | 26.04 LTS ARM64 | Guest OS                   |
| Asterisk             | 22.5.2          | SIP PBX (PJSIP)            |
| Linphone             | 6.1.2           | Softphone - extension 1001 |
| Zoiper               | free            | Softphone - extension 1002 |
| sngrep               | latest          | Live SIP monitoring        |
| Wireshark            | latest          | PCAP capture and analysis  |
| tcpdump              | latest          | Server-side packet capture |
| OpenSSL              | latest          | Certificate authority and TLS client testing |

## Why Ubuntu and Not Something Else

Ubuntu 26.04 LTS ARM64 has the best package support and documentation coverage for Asterisk, Docker, and the rest of the tooling used here. Asterisk 22 ships cleanly from the Ubuntu repos with no compilation required. For a lab focused on protocol behaviour rather than OS administration, this removes unnecessary friction.

---

## Lab Setup

### VM Configuration

2048 MB RAM, 2 CPU cores, 20 GiB storage. Network handled automatically by UTM's DHCP, which assigned 192.168.64.9.

![VM IP address confirmed via ip a](screenshots/vm-ip-address.png)

### Asterisk Install

```
sudo apt update && sudo apt upgrade -y
sudo apt install asterisk -y
sudo systemctl start asterisk
sudo systemctl enable asterisk
```

![Asterisk active and running](screenshots/asterisk-status.png)

Ubuntu 26.04 ships Asterisk 22, which uses **PJSIP** as its SIP channel driver. The legacy `chan_sip` module was removed in Asterisk 21. All endpoint configuration is in `pjsip.conf`, not `sip.conf`. Commands like `sip reload` and `sip show peers` do not exist in this version.

The `radcli` errors on startup are harmless. Asterisk looks for a RADIUS config file by default. Not using RADIUS, so these are safely ignored.

Confirming PJSIP stack is loaded:

```
sudo asterisk -rx "module show like pjsip"
```

![PJSIP modules loaded](screenshots/pjsip-modules.png)

### PJSIP Configuration

`/etc/asterisk/pjsip.conf` (appended to bottom of existing file):

```ini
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

```ini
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

```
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

After `pjsip reload`, Linphone attempted registration with its cached credentials:

![Linphone showing authentication required](screenshots/auth-failure-linphone.png)

sngrep captured the repeated 401 challenge cycle:

![sngrep showing repeated 401 Unauthorized](screenshots/sngrep-auth-failure.png)

Three INVITE attempts, each met with 401 Unauthorized, before Linphone gave up. Real-world causes for this pattern: password changed on the server without updating the endpoint, SBC trunk credentials misconfigured, phone factory reset and lost config.

Triage procedure: see repeated 401s in trace, compare credentials configured on the endpoint against what the server expects, fix the mismatch.

---

### Lab 5 - PCAP Capture and Wireshark Analysis

Captured SIP traffic server-side using tcpdump:

```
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

```
sudo tc qdisc add dev enp0s1 root netem loss 20%
```

Made a call and held it for 15-20 seconds. Audio degradation was clearly audible, consistent with what users describe as "choppy" or "breaking up" calls. In production, anything above 1-2% packet loss causes noticeable quality issues. 20% represents a severely degraded WAN link or heavily congested network path.

```
sudo tc qdisc del dev enp0s1 root netem
```

---

### Lab 7 - SIP over TLS (Self-Signed CA)

Encrypting the SIP signaling path between Asterisk and a softphone, using a self-signed CA, a PJSIP TLS transport, and Wireshark handshake analysis. This lab covers signaling encryption only; media (RTP) is still unencrypted at this stage, that's the next lab (SRTP).

#### Generating the CA and Server Certificate

```bash
sudo mkdir -p /etc/asterisk/keys
cd /etc/asterisk/keys

# Root CA key and self-signed CA certificate (10 year validity for lab use)
sudo openssl genrsa -out ca.key 2048
sudo openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 \
  -subj "/O=VoIP Home Lab/CN=VoIP Home Lab CA" -out ca.crt
```

`-x509` outputs a certificate directly instead of a signing request, since a CA cert is self-signed with no third party involved. `-nodes` skips passphrase-encrypting the private key, fine for a lab, never in production. `-days 3650` gives it a 10 year window so expiry isn't a concern mid-project.

![CA certificate generated and verified](screenshots/tls-01-ca-cert-verify.png)

Server key, CSR, and signing the server cert with the CA:

```bash
sudo openssl genrsa -out asterisk.key 2048
sudo openssl req -new -key asterisk.key \
  -subj "/O=VoIP Home Lab/CN=192.168.64.9" -out asterisk.csr
```

![Server key and CSR generated](screenshots/tls-02-server-key-csr.png)

```bash
sudo openssl x509 -req -in asterisk.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out asterisk.crt -days 3650 -sha256
```

The server certificate's CN is set to the VM's IP (`192.168.64.9`), since that's what the softphones actually dial, not a hostname. This has to match exactly or clients will flag a certificate mismatch.

![Server certificate signed by the CA, subject/issuer verified](screenshots/tls-03-server-cert-signed.png)

Locked down ownership and permissions so Asterisk (running as `asterisk:asterisk`) can read the keys:

```bash
sudo chown asterisk:asterisk /etc/asterisk/keys/*
sudo chmod 640 /etc/asterisk/keys/*.key
```

![Keys directory with correct ownership and permissions](screenshots/tls-04-keys-permissions.png)

#### PJSIP TLS Transport

Added a TLS transport in `/etc/asterisk/pjsip.conf` alongside the existing UDP transport (kept both, for a clean encrypted-vs-unencrypted comparison):

```ini
[transport-tls]
type=transport
protocol=tls
bind=0.0.0.0:5061
cert_file=/etc/asterisk/keys/asterisk.crt
priv_key_file=/etc/asterisk/keys/asterisk.key
ca_list_file=/etc/asterisk/keys/ca.crt
method=tlsv1_2
verify_client=no
verify_server=no
require_client_cert=no
```

Extension 1001 was pointed at the new transport:

```ini
[1001]
type=endpoint
...
transport=transport-tls
```

![pjsip.conf with transport-tls block added](screenshots/tls-05-pjsip-transport-config.png)

```bash
sudo asterisk -rx "pjsip reload"
sudo asterisk -rx "pjsip show transports"
```

![Both transport-udp and transport-tls bound and active](screenshots/tls-06-pjsip-reload-transports.png)

![Endpoint 1001 showing transport-tls assigned](screenshots/tls-07-endpoint-1001-tls.png)

#### Configuring Linphone for TLS

In Linphone's account settings, the Registrar URI was updated with the TLS transport parameter and port:

```
sip:192.168.64.9:5061;transport=tls
```

(Linphone expects `sip:` here even for TLS, the encryption comes from the `transport=tls` parameter, not the URI scheme.)

![Linphone account settings](screenshots/tls-08-linphone-account-settings.png)

![Registrar URI configured for TLS on port 5061](screenshots/tls-09-linphone-registrar-uri.png)

![Third-party SIP account form with TLS transport selected](screenshots/tls-10-linphone-thirdparty-form.png)

#### Troubleshooting Log: Linphone TLS Trust Failure

Registration attempts consistently failed with:

```
SSL SSL_ERROR_SSL (Handshake): Level: 0 err: <167773208>
error:0A000418:SSL routines::tlsv1 alert unknown ca
```

**What was confirmed working:**

- The `transport-tls` PJSIP transport bound correctly on `0.0.0.0:5061` (`pjsip show transports`)
- The TCP connection and TLS handshake initiation succeeded. Linphone's own client log (`linphone1.log`) shows it reaching the server and printing both certificates in the chain:

```
Found certificate depth=[1], flags=[not-trusted]:
  issuer name  : O=VoIP Home Lab, CN=VoIP Home Lab CA
  subject name : O=VoIP Home Lab, CN=VoIP Home Lab CA

Found certificate depth=[0], flags=[]:
  issuer name  : O=VoIP Home Lab, CN=VoIP Home Lab CA
  subject name : O=VoIP Home Lab, CN=192.168.64.9
```

- The server cert (depth 0) was accepted. The CA cert (depth 1) was flagged `not-trusted`, triggering the fatal alert back to Asterisk.

**Root cause:** Linphone Desktop maintains its own TLS trust store, separate from both the macOS System Keychain and the legacy `linphonerc`-based `root_ca` setting documented for older Linphone versions. Adding the CA to the macOS Keychain (`security add-trusted-cert`) had no effect. Editing `linphonerc` directly (`root_ca=`, `verify_server_certs=0`) also had no effect, current-generation Linphone Desktop manages TLS trust through a mechanism not exposed via those legacy config keys.

**Takeaway:** this is a client-compatibility finding, not a server misconfiguration. The Asterisk-side TLS transport, certificate, and PJSIP config were all correct and functioning as expected. The failure is entirely in how a given SIP client chooses to trust (or not trust) a private CA, exactly the kind of client-specific quirk a voice support engineer has to isolate in the field: confirm the server side is healthy first, then narrow the problem to client-side trust configuration rather than assuming a broken certificate.

#### Capturing the Failure in Wireshark

Captured on `bridge100`, filtered to `tcp.port == 5061`, while retrying the Linphone connection:

![Wireshark capture showing the full TLS handshake ending in a fatal alert](screenshots/tls-11-wireshark-unknown-ca-alert.png)

Sequence captured on the wire:

- TCP handshake, then Client Hello (SNI=192.168.64.9)
- Server Hello
- Certificate, Server Key Exchange, Certificate Request, Server Hello Done, Asterisk sending both certs in the chain
- **Alert (Level: Fatal, Description: Unknown CA)**, the client rejecting the CA
- Connection torn down (FIN/ACK, then RST)
- Linphone's refresher immediately retries registration on a new port, same failure pattern repeats

This confirms the failure at the wire level matches exactly what the client log reported, real evidence of a certificate trust failure, not a guess.

#### Extending TLS to Extension 1002

With 1001 serving as the documented failure case, 1002 was configured for TLS as well, to attempt a successful registration for direct comparison:

```bash
sudo sed -i '/aors=1002/a transport=transport-tls' /etc/asterisk/pjsip.conf
sudo grep -A 8 "^\[1002\]" /etc/asterisk/pjsip.conf
```

![1002 endpoint updated with transport-tls](screenshots/tls-12-1002-transport-tls-config.png)

```bash
sudo asterisk -rx "pjsip reload"
sudo asterisk -rx "pjsip show endpoint 1002"
```

![PJSIP reloaded, transports confirmed active for 1002](screenshots/tls-13-pjsip-reload-1002.png)

![Endpoint 1002 showing transport-tls assigned](screenshots/tls-14-endpoint-1002-tls.png)

#### Zoiper's TLS Limitation, and a Cleaner Successful Case

Zoiper's free tier locks TLS transport entirely behind Zoiper Pro. Rather than purchase a license for one test, `openssl s_client` was used directly as the TLS client instead. It doesn't place an actual call, but it produces a complete, real TLS handshake with proper certificate validation, arguably a cleaner demonstration than a softphone, since it isolates the server-side TLS configuration from any particular client's cert-trust quirks.

```bash
openssl s_client -connect 192.168.64.9:5061 -CAfile ~/Desktop/ca.crt
```

![openssl s_client output showing full certificate chain verification](screenshots/tls-15-openssl-sclient-output.png)

Result: `Verification: OK`, `Verify return code: 0 (ok)`. Both certificates in the chain verified (`verify return:1` at depth 0 and depth 1). TLS 1.2 negotiated with `ECDHE-RSA-AES256-GCM-SHA384`.

Captured on `bridge100` with filter `tcp.port == 5061` during the same test:

![Wireshark capture of the successful TLS handshake, no alert](screenshots/tls-16-wireshark-successful-handshake.png)

![Encrypted Application Data flowing after the handshake completes](screenshots/tls-17-wireshark-application-data.png)

![Full handshake detail, Client Key Exchange through Finished, both sides](screenshots/tls-18-wireshark-handshake-detail.png)

Sequence: TCP handshake, Client Hello, Server Hello, Certificate/Server Key Exchange/Server Hello Done, Client Key Exchange + Change Cipher Spec + Encrypted Handshake Message (client Finished), Change Cipher Spec + Encrypted Handshake Message (server Finished), then **Application Data**, the encrypted channel actually carrying data. No fatal alert anywhere, a clean contrast against the Linphone failure captured above.

#### Lab 7 Summary

| Scenario | Client | Result |
|---|---|---|
| Untrusted CA | Linphone Desktop | TLS handshake reaches Certificate exchange, client rejects the CA, fatal alert (`Unknown CA`), connection torn down |
| Trusted CA | `openssl s_client` | Full handshake completes, chain verified, encrypted Application Data flows |

Both cases were confirmed at two independent levels, client-side log output and a Wireshark packet capture, rather than relying on either alone. The server-side PJSIP TLS transport, certificate, and configuration were correct and consistent throughout; the only variable between the two outcomes was whether the connecting client trusted the CA. That distinction, isolating a certificate trust failure from a server misconfiguration, is a core diagnostic skill for anyone supporting encrypted voice infrastructure.

---

## Key Observations

The SIP `chan_sip` vs PJSIP distinction matters immediately in practice. Any guide written before Asterisk 21 will give the wrong config format and the wrong CLI commands. Knowing which stack you are dealing with before you start is the first real diagnostic step.

The Zoiper STUN issue is a direct real-world parallel. In production, SIP devices behind NAT advertising incorrect contact addresses is a common source of one-way audio or call failures. The fix is the same in principle: ensure the device is advertising the correct IP for the network path being used.

Codec negotiation failures produce different SIP response codes depending on server implementation. Asterisk PJSIP sent `603 Decline` here rather than the more commonly documented `488 Not Acceptable Here`. Both mean the same thing at the diagnostic level: check the SDP offer against the server's accepted codec list.

A working TLS transport on the server side is not the same thing as a working TLS client. Certificate trust is negotiated and enforced independently by each client, and different softphones manage their trust stores in genuinely different ways (OS keychain, legacy config file, internal database). Diagnosing an "untrusted CA" failure means confirming the server first, then treating the client's trust configuration as a separate, isolated variable, not assuming a broken certificate.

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

- SRTP configuration and encrypted media verification
- RTCP quality metrics during packet loss
- Docker-based monitoring stack (Grafana + Zabbix)
- Python scripts for Asterisk AMI automation
- sngrep filter reference for common triage scenarios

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

### Lab 8 - Media Encryption with SRTP (SDES)

#### Objective

Lab 07 secured *signaling* (SIP registration/INVITE traffic) with TLS. This lab secures the *media* — the actual RTP audio stream — using SRTP with SDES key exchange (`media_encryption=sdes`), and proves encryption is genuinely active rather than just configured.

Deliberately kept on `transport-udp` for signaling in this lab (not `transport-tls`), which creates the specific, documented vulnerability this README is built around: SDES negotiates the SRTP session key *inside* the SDP body, so if signaling itself isn't encrypted, that key travels across the wire in cleartext.

#### Enabling SRTP

Confirm the module is available:

```bash
sudo asterisk -rx "module show like srtp"
```

Back up the working config, then add `media_encryption=sdes` to both endpoint blocks:

```bash
sudo cp /etc/asterisk/pjsip.conf /etc/asterisk/pjsip.conf.bak-udp

sudo sed -i '/^\[1001\]/,/^\[auth1001\]/{/^type=endpoint/a media_encryption=sdes
}' /etc/asterisk/pjsip.conf

sudo sed -i '/^\[1002\]/,/^\[auth1002\]/{/^type=endpoint/a media_encryption=sdes
}' /etc/asterisk/pjsip.conf
```

Verify, reload, and re-verify from Asterisk's own view of the config (not just the file):

```bash
sudo grep -A10 "^\[1001\]" /etc/asterisk/pjsip.conf | head -11
sudo grep -A10 "^\[1002\]" /etc/asterisk/pjsip.conf | head -11

sudo asterisk -rx "pjsip reload"
sudo asterisk -rx "pjsip show endpoint 1001" | grep media_encryption
sudo asterisk -rx "pjsip show endpoint 1002" | grep media_encryption
```

Both endpoints confirmed `media_encryption: sdes`.

![Endpoint 1001 showing media_encryption=sdes in pjsip.conf](screenshots/lab08-01-srtp-endpoint-config.png)

#### Client substitution: baresip in place of Zoiper

Zoiper's free tier gates SRTP behind a paid plan (same pattern as the TLS-gating that forced the `openssl s_client` workaround in Lab 07). Rather than skip SRTP client-side testing entirely, **baresip** (Homebrew, macOS) was substituted as the 1002 test client:

```bash
brew install baresip
ls /opt/homebrew/lib/baresip/modules/ 2>/dev/null | grep -i srtp
```

#### Gotcha: tab-delimited config, not space-delimited

baresip's default config comments out modules using tab characters (`#module\t\t\tsrtp.so`), not the single-space format `sed` was initially targeting. Several `sed` attempts against `#module srtp.so` (literal space) silently no-op'd — `sed` found no match, exited 0, and gave no indication anything was wrong; the file just never changed.

**Diagnosis:** `grep -n` confirmed the line number but not the actual byte content. Two tools resolved the ambiguity:
- `cat -et` (BSD/macOS syntax, not GNU's `-A`) renders non-printing characters — tabs showed as `^I`
- `od -c` dumped the raw bytes unambiguously, confirming `\t\t\t` between `#module` and `srtp.so`

**Fix:** once the actual byte content was known, targeting the specific line number and stripping only the leading `#` sidestepped the whitespace-matching problem entirely:

```bash
sed -i '' '158s/^#//' ~/.baresip/config
grep srtp ~/.baresip/config
```

![baresip SRTP module enabled after correcting the config line](screenshots/lab08-02-baresip-srtp-module-enabled.png)

#### Gotcha: stray blank line breaks the accounts file

After editing `~/.baresip/accounts` to add the 1002 account, baresip failed to launch with `error parsing SIP address: ' '`. `cat -et ~/.baresip/accounts | tail -20` revealed a lone tab character (`^I$`) sitting on its own trailing line — baresip was trying to parse that as a second, empty account entry.

```bash
sed -i '' '$ { /^\t*$/d; }' ~/.baresip/accounts
tail -3 ~/.baresip/accounts
```

#### Gotcha: max_contacts / stale registration conflict

With both Zoiper and baresip attempting to register as 1002 simultaneously, calls failed with **403 Forbidden**. Root cause: `remove_existing` was not set on the AORs, and `max_contacts=1` meant Asterisk kept rejecting new registrations rather than evicting the stale one.

**Real fix:** set `remove_existing=yes` on both AOR blocks so a new registration automatically evicts a stale contact instead of erroring out. For this lab, Zoiper was also exited entirely so baresip could hold the single 1002 contact cleanly:

```bash
sudo cp /etc/asterisk/pjsip.conf /etc/asterisk/pjsip.conf.bak-presrtp
sudo grep -n "^\[1001\]\|^\[1002\]" /etc/asterisk/pjsip.conf
```

**Sub-gotcha — sed line-number drift:** the first `sed -i` insert against 1001's AOR block shifted every subsequent line number in the file by +1. The second `sed`, still targeting 1002's *original* line range, silently missed its target as a result. Re-running `grep -n` against the *post-edit* file to find 1002's new, shifted line number before re-running the insert fixed it:

```bash
sudo sed -i '1790a\
remove_existing=yes' /etc/asterisk/pjsip.conf

sudo asterisk -rx "pjsip reload"
sudo asterisk -rx "pjsip show aor 1001" | grep remove_existing
sudo asterisk -rx "pjsip show aor 1002" | grep remove_existing
```

![Asterisk confirms remove_existing=yes on both AORs](screenshots/lab08-03-remove-existing-confirmed.png)

#### Capturing and verifying the call

```bash
sudo asterisk -rx "rtp show settings"
sudo tcpdump -i any -w /tmp/srtp_test.pcap 'udp port 5060 or (udp portrange 10000-20000)'
```

Placed a call from Linphone (1001) to baresip (1002) during the capture window.

#### Confirming a clean signaling arc

```bash
tcpdump -r /tmp/srtp_test.pcap -n -A 'udp port 5060' | grep -A2 "INVITE sip"
tcpdump -r /tmp/srtp_test.pcap -n 'udp port 5060' | grep "200 OK"
tcpdump -r /tmp/srtp_test.pcap -n 'udp port 5060' | tail -20
```

Full arc confirmed: `INVITE → 401 → INVITE (authenticated) → 100 Trying → 180 Ringing → 200 OK (answered) → ACK → ~90s hold → BYE → 200 OK`. Both directions of signaling routed through Asterisk — the call wasn't bypassing the PBX — and lasted long enough to carry real media.

#### Confirming SRTP negotiation (the documented vulnerability)

```bash
tcpdump -r /tmp/srtp_test.pcap -n -A 'udp port 5060' | grep -A3 "a=crypto"
```

**Finding — cleartext key in SDP:** both Linphone and baresip offered multiple crypto suites (`AEAD_AES_128_GCM`, `AES_CM_128_HMAC_SHA1_80`, `AEAD_AES_256_GCM`, `AES_256_CM_HMAC_SHA1_80`). The negotiated/answered suite settled on `AES_CM_128_HMAC_SHA1_80`, with the plaintext session key sitting directly in the `a=crypto ... inline:` field of the SDP. This is the core finding of this lab: **SDES protects the media stream, but the key exchange itself is only as secure as the signaling channel carrying it.** Because this lab intentionally ran signaling over `transport-udp`, that key was fully visible on the wire — this is exactly the gap Lab 10 (combined TLS + SRTP) closes.

![tcpdump showing SDES a=crypto lines with inline key material](screenshots/lab08-04-sdes-crypto-inline-key.png)

#### Confirming the payload is genuinely encrypted

```bash
tcpdump -r /tmp/srtp_test.pcap -n 'udp portrange 10000-20000' | head -20
```

182-byte UDP packets at ~20ms intervals — the classic G.711 packetization cadence — flowed in both directions between the Mac and the VM. `tcpdump` alone can't distinguish SRTP ciphertext from plain RTP (it just sees UDP), so this was confirmed two further ways:

**Wireshark RTP Player:** the decoded waveform is dense, uniform, high-amplitude noise across the full duration — no pauses, no rise-and-fall pattern consistent with speech. Wireshark's own "Wrong Timestamps" flag on the player is a second independent signal that the payload isn't decoding as coherent G.711 — exactly what's expected when SRTP ciphertext is fed to a plain-RTP decoder.

![Wireshark RTP Player showing unplayable SRTP noise](screenshots/lab08-05-wireshark-rtp-player-noise.png)

**RTCP identification (closing an open question from initial capture):** the first pass over this capture flagged a short burst of small 20/24/32-byte packets right at call setup, tentatively noted as "possibly ICE/STUN checks or early comfort-noise/RTCP, worth confirming." Every SDP exchanged in this lab and the follow-on IVR lab consistently carries `a=rtcp-mux` alongside an explicit `a=rtcp:<port>` line, and ICE was never negotiated (`ice_support: false` on both endpoints per `pjsip show endpoint`). That rules out ICE/STUN and confirms RTCP is multiplexed onto the same port as RTP rather than sent as a separate stream — so those small early packets are RTCP sender/receiver reports sharing the RTP port, not a separate connectivity-check protocol. Worth noting for a future lab: because `rtcp-mux` is in play, RTCP control traffic (SSRC, jitter, loss stats) rides the same encrypted SRTP-capable path as the audio itself, so quality/monitoring tooling that expects RTCP on a separate port won't find it here.

#### Payload hex comparison (outstanding)

A byte-level hex dump comparison (SRTP ciphertext vs. Lab 06/07 plain-RTP capture) was planned as a visual for this README but skipped for time — the Wireshark RTP Player result above was treated as sufficient proof of encryption for this pass. Can revisit later if a side-by-side hex diff adds value to the writeup.

#### Findings summary

| Area | Finding |
|---|---|
| Media encryption | `media_encryption=sdes` active and confirmed on both endpoints; negotiated suite `AES_CM_128_HMAC_SHA1_80` |
| Client compatibility | Zoiper free tier gates SRTP (PRO-only), same pattern as its TLS gap in Lab 07; baresip substituted as a real SRTP-capable client |
| Config editing | Tab- vs. space-delimited config files can cause silent `sed` no-ops; `cat -et` / `od -c` are the reliable way to confirm actual byte content before writing a match pattern |
| Registration conflicts | `remove_existing=yes` is required on AORs when multiple clients may register the same extension over time, otherwise stale contacts block new ones with 403 |
| Tooling pitfall | In-place `sed -i` line-number inserts shift every subsequent line by the inserted line count — always re-`grep -n` after the first edit before targeting a second location by line number |
| Security gap (by design) | Signaling stayed on `transport-udp` for this lab, so the SRTP key exchange itself was visible in cleartext SDP — this is the explicit motivation for Lab 10 |
| RTCP | Confirmed multiplexed via `a=rtcp-mux`; resolves the "small packets at call setup" question left open from the initial capture |

---

### Lab 9 - IVR / Dialplan

#### Objective

Build a basic IVR (Interactive Voice Response) menu in `extensions.conf`: caller dials in, hears a greeting, and can press a digit to be routed to one of the two lab extensions — with proper handling for invalid input and timeout, rather than just the flat `exten => 1001,1,Dial(...)` entries used in earlier labs.

#### Dialplan design

```
[ivr-menu]
exten => s,1,Answer()
 same => n,Background(demo-congrats)
 same => n,WaitExten(5)

exten => 1,1,Goto(default,1001,1)
exten => 2,1,Goto(default,1002,1)

exten => i,1,Playback(invalid)
 same => n,Goto(ivr-menu,s,1)

exten => t,1,Playback(vm-goodbye)
 same => n,Hangup()
```

`demo-congrats` is a stock Asterisk core-sound file used as a placeholder greeting — no custom recording needed for a lab. `1` routes to 1001, `2` routes to 1002, `i` (invalid input) loops back to the menu, `t` (timeout) plays a goodbye and hangs up. Extension `600` in `[default]` is the entry point that drops any caller into `ivr-menu`.

#### Build process

#### Backup first

```bash
sudo find /etc/asterisk -maxdepth 1 -name "extensions.conf"
sudo cp /etc/asterisk/extensions.conf /etc/asterisk/extensions.conf.bak.lab09
ls -l /etc/asterisk/extensions.conf*
```

#### Locating the live context

`extensions.conf` is the stock Asterisk sample file, which ships with a lot of boilerplate (dundi, IAX2 trunk examples, a `demo` context, etc.) left over from earlier labs never having stripped it down. A `grep -n '^\['` context listing revealed `[default]` appears **twice** in the file — this isn't a conflict (Asterisk merges same-named contexts), but it meant care was needed to know which block held the real 1001/1002 extensions before adding anything.

![extensions.conf context header listing](screenshots/lab09-01-extensions-context-list.png)

#### Gotcha: stray editor artifact saved into the config

While verifying the second `[default]` block with `cat -A`, a line reading `Save: Ctrl+X, Y, Enter.` turned up sitting **inside the actual file**, between `exten => 1002,2,Hangup()` and the following blank line — not terminal scrollback as first assumed. An earlier `nano` session had apparently left that literal prompt text saved into the config, with no comment prefix, which would have broken dialplan parsing on reload.

```bash
grep -n "Save: Ctrl+X, Y, Enter." /etc/asterisk/extensions.conf
sudo sed -i '888d' /etc/asterisk/extensions.conf
sudo sed -n '880,905p' /etc/asterisk/extensions.conf | cat -A
```

Confirmed unique before deleting by line number, then re-verified with `cat -A` that the block was clean.

![cat -A showing the stray nano save artifact](screenshots/lab09-02-stray-nano-artifact.png)

![Clean IVR block verified with cat -A](screenshots/lab09-03-clean-ivr-block-cat-a.png)

#### Adding the IVR context

Appended non-interactively via heredoc (avoiding `nano` entirely, per the sed/heredoc-only workflow this lab series uses):

```bash
sudo tee -a /etc/asterisk/extensions.conf > /dev/null << 'EOF'

[ivr-menu]
exten => s,1,Answer()
 same => n,Background(demo-congrats)
 same => n,WaitExten(5)

exten => 1,1,Goto(default,1001,1)
exten => 2,1,Goto(default,1002,1)

exten => i,1,Playback(invalid)
 same => n,Goto(ivr-menu,s,1)

exten => t,1,Playback(vm-goodbye)
 same => n,Hangup()
EOF

sudo tail -n 20 /etc/asterisk/extensions.conf | cat -A
```

`cat -A` verification is standard practice throughout this lab series (not just this step) — silent whitespace mismatches from editors and heredocs don't throw errors, so every edit gets a byte-level check before moving on.

#### Gotcha: sed insert matching both `[default]` blocks

Wiring the entry point:

```bash
sudo sed -i '/^\[default\]$/a exten => 600,1,Goto(ivr-menu,s,1)' /etc/asterisk/extensions.conf
```

`sed -i '/pattern/a ...'` inserts after **every** match, and since `[default]$` matched both context headers in the file, this landed the new `exten => 600` line in *both* blocks — including the boilerplate one that was never meant to hold real extensions. Confirmed with:

```bash
grep -n "exten => 600,1,Goto(ivr-menu,s,1)" /etc/asterisk/extensions.conf
```

which returned two line numbers. Asterisk merges same-named contexts, so this wasn't fatal, but a duplicate `exten => 600` would throw a "duplicate extension" warning on reload and is messy to leave in a portfolio repo. Removed the boilerplate copy, kept the one next to the real 1001/1002 extensions:

```bash
sudo sed -i '668d' /etc/asterisk/extensions.conf
```

Re-verified both locations afterward to confirm only the intended copy remained.

![Duplicate exten 600 insertion cleaned up](screenshots/lab09-04-exten-600-duplicate-cleanup.png)

#### Reload and confirm

```bash
sudo asterisk -rx "dialplan reload"
sudo asterisk -rx "dialplan show ivr-menu"
sudo asterisk -rx "dialplan show 600@default"
```

`dialplan reload` completed cleanly, and `dialplan show ivr-menu` confirmed all 5 extensions / 9 priorities registered exactly as designed.

**Gotcha noted, not fixed (informational):** `dialplan show 600@default` revealed extension `600` is technically defined *twice* in the merged `default` context — once as the new IVR entry point, and once via the included stock `demo` context (its built-in echo-test extension also uses `600`). Asterisk always checks the local context before included ones, so the IVR entry wins and the demo's echo test is shadowed — but this is a direct consequence of building on top of Asterisk's stock sample file rather than a blank dialplan, and worth knowing about if extension `600` behaves unexpectedly in a later lab.

![dialplan show ivr-menu output](screenshots/lab09-05-dialplan-show-ivr-menu.png)

#### Testing all four paths

All four were exercised against a live `asterisk -rvvv` console.

#### Greeting + option 1 (self-call, expected given the test setup)

Dialed `600` from Linphone (1001), waited for the greeting, pressed `1`. Trace confirmed the full sequence: `Executing [600@default:1] Goto(...)` → `Answer()` → `Background(demo-congrats)` → digit `1` matched mid-playback → `Goto(default,1001,1)`. Since option `1` routes to extension 1001, and the call originated *from* 1001, this rang the caller's own client — not a bug, just a consequence of testing option 1 from the 1001 client itself.

![Linphone self-call artifact after choosing option 1](screenshots/lab09-06-linphone-self-call.png)

#### Option 2 — cross-endpoint, first attempt failed on registration

First attempt at pressing `2` failed instantly with:

```
ERROR[...]: res_pjsip.c:993 ast_sip_create_dialog_uac: Endpoint '1002': Could not create dialog to invalid URI '1002'.
```

`pjsip show contacts` confirmed only 1001 had an active registration — baresip wasn't currently running on the Mac (it doesn't persist/auto-reconnect across sessions the way a GUI softphone does). Relaunching baresip and re-registering:

```bash
sudo asterisk -rx "pjsip show contacts"
```

confirmed both 1001 and 1002 as active contacts. Worth noting as a real-world parallel: routing a call to an unregistered endpoint is a common day-2 VoIP support scenario, not just a lab artifact.

![pjsip show contacts before 1002 re-registration](screenshots/lab09-07-contacts-before-1002-unregistered.png)

![pjsip show contacts after 1002 re-registration](screenshots/lab09-08-contacts-after-1002-registered.png)

#### Option 2 — retested, full success

```
Executing [2@ivr-menu:1] Goto("...", "default,1002,1")
Executing [1002@default:1] Dial("...", "PJSIP/1002,20")
... 180 Ringing ... 200 Answering (baresip v4.9.0) ...
PJSIP/1002-00000010 answered PJSIP/1001-0000000f
Channel PJSIP/1002-00000010 joined 'simple_bridge' basic-bridge
Channel PJSIP/1001-0000000f joined 'simple_bridge' basic-bridge
```

Full cross-endpoint bridge, two-way audio confirmed.

![Asterisk trace showing the bridged IVR option 2 call](screenshots/lab09-09-asterisk-bridge-trace.png)

#### Invalid input

Pressed an unmapped digit (`8`). Trace:

```
Invalid extension '8' in context 'ivr-menu' on PJSIP/1001-...
Executing [i@ivr-menu:1] Playback("...", "invalid")
Executing [i@ivr-menu:2] Goto("...", "ivr-menu,s,1")
Executing [s@ivr-menu:1] Answer()
Executing [s@ivr-menu:2] BackGround("...", "demo-congrats")
```

Clean loop back to the start of the menu, no errors.

#### Timeout

No digit pressed within the `WaitExten(5)` window. Trace:

```
Executing [s@ivr-menu:3] WaitExten("...", "5")
Timeout on PJSIP/1001-..., going to 't'
Executing [t@ivr-menu:1] Playback("...", "vm-goodbye")
Executing [t@ivr-menu:2] Hangup("...", "")
```

#### Results summary

| Path | Extension | Trigger | Result |
|---|---|---|---|
| Greeting | `s` | Call answered | `Answer()` → `Background(demo-congrats)` → `WaitExten(5)` |
| Option 1 | `1` | Press `1` | `Goto(default,1001,1)` — proven (rang self, expected given test setup) |
| Option 2 | `2` | Press `2` | `Goto(default,1002,1)` — proven, fully bridged with baresip, two-way audio confirmed |
| Invalid | `i` | Press unmapped digit | `Playback(invalid)` → loops back to `s` — proven |
| Timeout | `t` | No input for 5s | `Playback(vm-goodbye)` → `Hangup()` — proven |

#### Findings summary

| Area | Finding |
|---|---|
| Config hygiene | A stray `nano` editor artifact was found saved verbatim inside `extensions.conf`; caught via routine `cat -A` verification before it could break a reload |
| `sed` global matching | `sed -i '/pattern/a ...'` inserts after *every* match, not just the intended one — confirmed and cleaned up a resulting duplicate `exten => 600` entry |
| Stock dialplan reuse | Building on Asterisk's sample `extensions.conf` instead of a blank file means extension numbers can silently collide with built-in demo extensions (shadowed correctly here, but worth watching) |
| DTMF | RFC4733 (`dtmf_mode: rfc4733`, the modern name for RFC2833) worked correctly once a digit was actually pressed in-call — the first "instant timeout" wasn't a DTMF bug, just no digit having been sent |
| Endpoint registration | Routing to an unregistered endpoint fails at the PJSIP dialog layer (`Could not create dialog to invalid URI`), not the dialplan — a useful distinction to keep in mind when debugging "call doesn't go through" reports |
| Media encryption | `media_encryption=sdes` from Lab 08 remained active throughout — every call in this lab ran encrypted media, carried over rather than reverted |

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

- Combined TLS + SRTP validation
- NAT traversal (STUN/TURN/ICE)
- RTCP quality metrics during packet loss
- Docker-based monitoring stack (Grafana + Zabbix)
- Python scripts for Asterisk AMI automation
- sngrep filter reference for common triage scenarios

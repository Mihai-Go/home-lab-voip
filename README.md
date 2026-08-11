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
| AudioCodes Mediant VE | 7.40A.604.080 | Software SBC (client-facing and PBX-facing SIP/media legs) |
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

Lab 07 secured *signaling* (SIP registration/INVITE traffic) with TLS. This lab secures the *media*, the actual RTP audio stream, using SRTP with SDES key exchange (`media_encryption=sdes`), and proves encryption is genuinely active rather than just configured.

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

baresip's default config comments out modules using tab characters (`#module\t\t\tsrtp.so`), not the single-space format `sed` was initially targeting. Several `sed` attempts against `#module srtp.so` (literal space) silently no-op'd, `sed` found no match, exited 0, and gave no indication anything was wrong; the file just never changed.

**Diagnosis:** `grep -n` confirmed the line number but not the actual byte content. Two tools resolved the ambiguity:
- `cat -et` (BSD/macOS syntax, not GNU's `-A`) renders non-printing characters, tabs showed as `^I`
- `od -c` dumped the raw bytes unambiguously, confirming `\t\t\t` between `#module` and `srtp.so`

**Fix:** once the actual byte content was known, targeting the specific line number and stripping only the leading `#` sidestepped the whitespace-matching problem entirely:

```bash
sed -i '' '158s/^#//' ~/.baresip/config
grep srtp ~/.baresip/config
```

![baresip SRTP module enabled after correcting the config line](screenshots/lab08-02-baresip-srtp-module-enabled.png)

#### Gotcha: stray blank line breaks the accounts file

After editing `~/.baresip/accounts` to add the 1002 account, baresip failed to launch with `error parsing SIP address: ' '`. `cat -et ~/.baresip/accounts | tail -20` revealed a lone tab character (`^I$`) sitting on its own trailing line, baresip was trying to parse that as a second, empty account entry.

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

**Sub-gotcha, sed line-number drift:** the first `sed -i` insert against 1001's AOR block shifted every subsequent line number in the file by +1. The second `sed`, still targeting 1002's *original* line range, silently missed its target as a result. Re-running `grep -n` against the *post-edit* file to find 1002's new, shifted line number before re-running the insert fixed it:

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

Full arc confirmed: `INVITE → 401 → INVITE (authenticated) → 100 Trying → 180 Ringing → 200 OK (answered) → ACK → ~90s hold → BYE → 200 OK`. Both directions of signaling routed through Asterisk, the call wasn't bypassing the PBX, and lasted long enough to carry real media.

#### Confirming SRTP negotiation (the documented vulnerability)

```bash
tcpdump -r /tmp/srtp_test.pcap -n -A 'udp port 5060' | grep -A3 "a=crypto"
```

**Finding, cleartext key in SDP:** both Linphone and baresip offered multiple crypto suites (`AEAD_AES_128_GCM`, `AES_CM_128_HMAC_SHA1_80`, `AEAD_AES_256_GCM`, `AES_256_CM_HMAC_SHA1_80`). The negotiated/answered suite settled on `AES_CM_128_HMAC_SHA1_80`, with the plaintext session key sitting directly in the `a=crypto ... inline:` field of the SDP. This is the core finding of this lab: **SDES protects the media stream, but the key exchange itself is only as secure as the signaling channel carrying it.** Because this lab intentionally ran signaling over `transport-udp`, that key was fully visible on the wire, this is exactly the gap Lab 10 (combined TLS + SRTP) closes.

![tcpdump showing SDES a=crypto lines with inline key material](screenshots/lab08-04-sdes-crypto-inline-key.png)

#### Confirming the payload is genuinely encrypted

```bash
tcpdump -r /tmp/srtp_test.pcap -n 'udp portrange 10000-20000' | head -20
```

182-byte UDP packets at ~20ms intervals, the classic G.711 packetization cadence, flowed in both directions between the Mac and the VM. `tcpdump` alone can't distinguish SRTP ciphertext from plain RTP (it just sees UDP), so this was confirmed two further ways:

**Wireshark RTP Player:** the decoded waveform is dense, uniform, high-amplitude noise across the full duration, no pauses, no rise-and-fall pattern consistent with speech. Wireshark's own "Wrong Timestamps" flag on the player is a second independent signal that the payload isn't decoding as coherent G.711, exactly what's expected when SRTP ciphertext is fed to a plain-RTP decoder.

![Wireshark RTP Player showing unplayable SRTP noise](screenshots/lab08-05-wireshark-rtp-player-noise.png)

**RTCP identification (closing an open question from initial capture):** the first pass over this capture flagged a short burst of small 20/24/32-byte packets right at call setup, tentatively noted as "possibly ICE/STUN checks or early comfort-noise/RTCP, worth confirming." Every SDP exchanged in this lab and the follow-on IVR lab consistently carries `a=rtcp-mux` alongside an explicit `a=rtcp:<port>` line, and ICE was never negotiated (`ice_support: false` on both endpoints per `pjsip show endpoint`). That rules out ICE/STUN and confirms RTCP is multiplexed onto the same port as RTP rather than sent as a separate stream, so those small early packets are RTCP sender/receiver reports sharing the RTP port, not a separate connectivity-check protocol. Worth noting for a future lab: because `rtcp-mux` is in play, RTCP control traffic (SSRC, jitter, loss stats) rides the same encrypted SRTP-capable path as the audio itself, so quality/monitoring tooling that expects RTCP on a separate port won't find it here.

#### Payload hex comparison (outstanding)

A byte-level hex dump comparison (SRTP ciphertext vs. Lab 06/07 plain-RTP capture) was planned as a visual for this README but skipped for time, the Wireshark RTP Player result above was treated as sufficient proof of encryption for this pass. Can revisit later if a side-by-side hex diff adds value to the writeup.

#### Findings summary

| Area | Finding |
|---|---|
| Media encryption | `media_encryption=sdes` active and confirmed on both endpoints; negotiated suite `AES_CM_128_HMAC_SHA1_80` |
| Client compatibility | Zoiper free tier gates SRTP (PRO-only), same pattern as its TLS gap in Lab 07; baresip substituted as a real SRTP-capable client |
| Config editing | Tab- vs. space-delimited config files can cause silent `sed` no-ops; `cat -et` / `od -c` are the reliable way to confirm actual byte content before writing a match pattern |
| Registration conflicts | `remove_existing=yes` is required on AORs when multiple clients may register the same extension over time, otherwise stale contacts block new ones with 403 |
| Tooling pitfall | In-place `sed -i` line-number inserts shift every subsequent line by the inserted line count, always re-`grep -n` after the first edit before targeting a second location by line number |
| Security gap (by design) | Signaling stayed on `transport-udp` for this lab, so the SRTP key exchange itself was visible in cleartext SDP, this is the explicit motivation for Lab 10 |
| RTCP | Confirmed multiplexed via `a=rtcp-mux`; resolves the "small packets at call setup" question left open from the initial capture |

---

### Lab 9 - IVR / Dialplan

#### Objective

Build a basic IVR (Interactive Voice Response) menu in `extensions.conf`: caller dials in, hears a greeting, and can press a digit to be routed to one of the two lab extensions, with proper handling for invalid input and timeout, rather than just the flat `exten => 1001,1,Dial(...)` entries used in earlier labs.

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

`demo-congrats` is a stock Asterisk core-sound file used as a placeholder greeting, no custom recording needed for a lab. `1` routes to 1001, `2` routes to 1002, `i` (invalid input) loops back to the menu, `t` (timeout) plays a goodbye and hangs up. Extension `600` in `[default]` is the entry point that drops any caller into `ivr-menu`.

#### Build process

#### Backup first

```bash
sudo find /etc/asterisk -maxdepth 1 -name "extensions.conf"
sudo cp /etc/asterisk/extensions.conf /etc/asterisk/extensions.conf.bak.lab09
ls -l /etc/asterisk/extensions.conf*
```

#### Locating the live context

`extensions.conf` is the stock Asterisk sample file, which ships with a lot of boilerplate (dundi, IAX2 trunk examples, a `demo` context, etc.) left over from earlier labs never having stripped it down. A `grep -n '^\['` context listing revealed `[default]` appears **twice** in the file, this isn't a conflict (Asterisk merges same-named contexts), but it meant care was needed to know which block held the real 1001/1002 extensions before adding anything.

![extensions.conf context header listing](screenshots/lab09-01-extensions-context-list.png)

#### Gotcha: stray editor artifact saved into the config

While verifying the second `[default]` block with `cat -A`, a line reading `Save: Ctrl+X, Y, Enter.` turned up sitting **inside the actual file**, between `exten => 1002,2,Hangup()` and the following blank line, not terminal scrollback as first assumed. An earlier `nano` session had apparently left that literal prompt text saved into the config, with no comment prefix, which would have broken dialplan parsing on reload.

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

`cat -A` verification is standard practice throughout this lab series (not just this step), silent whitespace mismatches from editors and heredocs don't throw errors, so every edit gets a byte-level check before moving on.

#### Gotcha: sed insert matching both `[default]` blocks

Wiring the entry point:

```bash
sudo sed -i '/^\[default\]$/a exten => 600,1,Goto(ivr-menu,s,1)' /etc/asterisk/extensions.conf
```

`sed -i '/pattern/a ...'` inserts after **every** match, and since `[default]$` matched both context headers in the file, this landed the new `exten => 600` line in *both* blocks, including the boilerplate one that was never meant to hold real extensions. Confirmed with:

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

**Gotcha noted, not fixed (informational):** `dialplan show 600@default` revealed extension `600` is technically defined *twice* in the merged `default` context, once as the new IVR entry point, and once via the included stock `demo` context (its built-in echo-test extension also uses `600`). Asterisk always checks the local context before included ones, so the IVR entry wins and the demo's echo test is shadowed, but this is a direct consequence of building on top of Asterisk's stock sample file rather than a blank dialplan, and worth knowing about if extension `600` behaves unexpectedly in a later lab.

![dialplan show ivr-menu output](screenshots/lab09-05-dialplan-show-ivr-menu.png)

#### Testing all four paths

All four were exercised against a live `asterisk -rvvv` console.

#### Greeting + option 1 (self-call, expected given the test setup)

Dialed `600` from Linphone (1001), waited for the greeting, pressed `1`. Trace confirmed the full sequence: `Executing [600@default:1] Goto(...)` → `Answer()` → `Background(demo-congrats)` → digit `1` matched mid-playback → `Goto(default,1001,1)`. Since option `1` routes to extension 1001, and the call originated *from* 1001, this rang the caller's own client, not a bug, just a consequence of testing option 1 from the 1001 client itself.

![Linphone self-call artifact after choosing option 1](screenshots/lab09-06-linphone-self-call.png)

#### Option 2, cross-endpoint, first attempt failed on registration

First attempt at pressing `2` failed instantly with:

```
ERROR[...]: res_pjsip.c:993 ast_sip_create_dialog_uac: Endpoint '1002': Could not create dialog to invalid URI '1002'.
```

`pjsip show contacts` confirmed only 1001 had an active registration, baresip wasn't currently running on the Mac (it doesn't persist/auto-reconnect across sessions the way a GUI softphone does). Relaunching baresip and re-registering:

```bash
sudo asterisk -rx "pjsip show contacts"
```

confirmed both 1001 and 1002 as active contacts. Worth noting as a real-world parallel: routing a call to an unregistered endpoint is a common day-2 VoIP support scenario, not just a lab artifact.

![pjsip show contacts before 1002 re-registration](screenshots/lab09-07-contacts-before-1002-unregistered.png)

![pjsip show contacts after 1002 re-registration](screenshots/lab09-08-contacts-after-1002-registered.png)

#### Option 2, retested, full success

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
| Option 1 | `1` | Press `1` | `Goto(default,1001,1)`, proven (rang self, expected given test setup) |
| Option 2 | `2` | Press `2` | `Goto(default,1002,1)`, proven, fully bridged with baresip, two-way audio confirmed |
| Invalid | `i` | Press unmapped digit | `Playback(invalid)` → loops back to `s`, proven |
| Timeout | `t` | No input for 5s | `Playback(vm-goodbye)` → `Hangup()`, proven |

#### Findings summary

| Area | Finding |
|---|---|
| Config hygiene | A stray `nano` editor artifact was found saved verbatim inside `extensions.conf`; caught via routine `cat -A` verification before it could break a reload |
| `sed` global matching | `sed -i '/pattern/a ...'` inserts after *every* match, not just the intended one, confirmed and cleaned up a resulting duplicate `exten => 600` entry |
| Stock dialplan reuse | Building on Asterisk's sample `extensions.conf` instead of a blank file means extension numbers can silently collide with built-in demo extensions (shadowed correctly here, but worth watching) |
| DTMF | RFC4733 (`dtmf_mode: rfc4733`, the modern name for RFC2833) worked correctly once a digit was actually pressed in-call, the first "instant timeout" wasn't a DTMF bug, just no digit having been sent |
| Endpoint registration | Routing to an unregistered endpoint fails at the PJSIP dialog layer (`Could not create dialog to invalid URI`), not the dialplan, a useful distinction to keep in mind when debugging "call doesn't go through" reports |
| Media encryption | `media_encryption=sdes` from Lab 08 remained active throughout, every call in this lab ran encrypted media, carried over rather than reverted |

---
---
### Lab 10 - Introducing an AudioCodes SBC (Client → SBC → PBX)

#### Objective

Every lab up to this point put softphones directly against Asterisk. This lab introduces a real AudioCodes Mediant Software SBC between the clients and the PBX, the topology an actual voice deployment uses: the SBC terminates the client-facing leg, applies its own routing/media policy, and relays into the PBX on a separate leg. Goal for this lab: stand up the SBC, build the two-leg topology, wire up SIP routing on the SBC itself, and get a real call mediated end-to-end (not just proxied) between two softphones.

#### Why Emulated x86_64

The Mediant VE SBC only supports x86_64 hypervisors (VMware/KVM/Hyper-V). The Mac is Apple Silicon (ARM64), so the SBC VM runs under UTM's QEMU **emulation** (TCG), not native ARM virtualization like the Asterisk VM. Slower to boot and install, but the only option for running this appliance on Apple Silicon.

- ISO: Mediant SBC `sbc-c8-F7.40A.604.080` (CentOS 8 base)
- 8192 MB RAM, 4 CPU cores, 40 GB disk
- Install method: **Install Mediant SBC (VGA)** from the boot menu (the RS232 option is for real hardware over serial, not applicable here)

After install completes, reboot into **Local Boot**, and log in with the factory default `Admin` / `Admin`. `show system version` confirmed the base install (`7.40A.604.080`), `Chassis: Standard PC (Q35 + ICH9, 2009) unsupported` (expected, since this is generic emulated hardware rather than a real appliance or a supported hypervisor), single network interface, `Board IP: 192.168.0.2/24`, factory default and not yet reachable from the Mac.

#### Target Topology

```
Linphone (1001) ─┐
                  ├─→ [SBC client leg] → [SBC PBX leg] → Asterisk PBX (1001, 1002)
baresip  (1002) ─┘
```

Two logical legs on the SBC, each its own subnet:

| Leg | Interface | Subnet | Role |
|---|---|---|---|
| PBX-facing | `network-if-0` (GE_1) | `192.168.64.0/24` | O+M+C (management + PBX-side signaling), same subnet as the Asterisk PBX (`192.168.64.9`) |
| Client-facing | `network-if-1` (GE_2) | `192.168.128.0/24` | Media+Control only, softphones register here |

#### Adding the Second NIC

The SBC ships with one NIC (`GE_1`). Added a second (`GE_2`) in UTM, same driver (`Intel Gigabit Ethernet e1000`) as the first, before touching any SBC-side config:

[![Second NIC added in UTM, matching driver, random MAC](screenshots/lab10-01-utm-nic2-added.png)](screenshots/lab10-01-utm-nic2-added.png)

```
Mediant SW# show network physical-port
```

[![Both GE_1 and GE_2 confirmed UP](screenshots/lab10-02-physical-ports-initial.png)](screenshots/lab10-02-physical-ports-initial.png)

```
Port Num  Port Name  MAC Address        Speed  Duplexity  Link Status  Native VLAN  Driver
1         GE_1       5e:2a:b3:3d:e7:5a  1Gbps  FULL       UP           1            e1000
2         GE_2       16:40:66:cc:be:e5  1Gbps  FULL       UP           1            e1000
```

#### Re-IP'ing the PBX-Facing Leg

CLI navigation for this firmware: `configure network` → `interface network-if <index>` (not `network interface`, and `show`/`configure` don't share the same sub-argument names, worth knowing before assuming `?` output is complete).

`network-if-0` was still on the factory default before any changes:

[![network-if-0 default state, 192.168.0.2/24](screenshots/lab10-03-network-if0-before.png)](screenshots/lab10-03-network-if0-before.png)

```
enable
configure network
interface network-if 0
ip-address 192.168.64.20
activate
```

[![ip-address set and activated](screenshots/lab10-04-network-if0-ip-set.png)](screenshots/lab10-04-network-if0-ip-set.png)

```
exit
exit
ping 192.168.64.9
```

[![41/41 successful pings from the SBC to the PBX](screenshots/lab10-05-pbx-leg-ping.png)](screenshots/lab10-05-pbx-leg-ping.png)

PBX leg confirmed live, 0% packet loss.

#### Gotcha: UTM's Shared Network is one subnet, not one-per-NIC

The client leg was first built the "obvious" way: `network-if-1` on `GE_2`, tagged VLAN 2, subnet `192.168.65.0/24`.

[![First client-leg attempt: tagged VLAN 2, 192.168.65.20/24](screenshots/lab10-06-client-leg-tagged-attempt.png)](screenshots/lab10-06-client-leg-tagged-attempt.png)

Unreachable from the Mac. Attaching a second NIC to a VM doesn't create a second subnet by itself: both `GE_1` and `GE_2`, left on UTM's default **Shared Network** mode, land on the *same* underlying bridge regardless of NIC count.

```
ifconfig | grep -A2 bridge100
```

[![bridge100 showing both vmenet0 and vmenet1 as members, one shared subnet](screenshots/lab10-07-bridge100-shared-discovery.png)](screenshots/lab10-07-bridge100-shared-discovery.png)

There was no route at all to `192.168.65.0/24` anywhere on the Mac. The client leg's address wasn't unreachable because of an SBC misconfiguration, it was unreachable because the hypervisor network topology didn't actually provide two separate segments.

**Fix:** switched `GE_2`'s UTM adapter from Shared Network to **Host-Only**:

[![GE_2 UTM adapter switched to Host-Only](screenshots/lab10-08-utm-nic2-hostonly.png)](screenshots/lab10-08-utm-nic2-hostonly.png)

This created a genuinely isolated segment, with the Mac itself gaining a real interface on it:

[![bridge101 appears, a new isolated segment, Mac side 192.168.128.1/24](screenshots/lab10-09-bridge101-isolated.png)](screenshots/lab10-09-bridge101-isolated.png)

Client leg re-IP'd to match this actual subnet, `192.168.128.20/24`.

#### Gotcha: VLAN tagging only makes sense when a leg shares a physical link

The original `tagging tagged` / `vlan-id 2` config (seen above) made sense back when both NICs looked like they might share one physical wire. Once `GE_2` became its own dedicated Host-Only link with nothing else on it, that tagging actively broke things: UTM's Host-Only bridge isn't 802.1Q-aware and only passes untagged frames, so ARP for the SBC's client IP never resolved (an unanswered ARP entry with no MAC, not a routing problem).

```
configure network
network-dev 1
tagging untagged
activate
```

Ping to `192.168.128.20` from the Mac succeeded immediately after.

#### Gotcha: `activate` isn't `write`, and the GUI's per-form Apply isn't its top-right Save

Lost a full round of client-leg config once to a VM reboot before running `write` on the CLI. Later lost a full round of GUI-built SIP routing config (Media Realms, SIP Interfaces, IP Groups, Proxy Set) to the Mac going into standby, having only clicked each form's **Apply** and never the GUI's separate top-right **Save** button. Neither `activate` (CLI) nor per-form **Apply** (GUI) persists to flash by itself.

```
Mediant SW# write
Writing configuration...done
```

Redid the GUI work with a **Save** click after each major step going forward.

#### Firmware Upgrade

Uploaded the separately-obtained LTS `.cmp` package via the Web GUI's Software Upgrade Wizard rather than fighting CLI `copy`/TFTP syntax. SBC rebooted cleanly on the new version afterward.

Web GUI reachable at `https://192.168.64.20` (self-signed cert). Brave blocked it outright on its strict default cert handling; Safari and `curl -k` both worked fine, confirming it was a browser quirk, not an SBC or network issue.

#### Building SIP Routing on the SBC

Done through the Web GUI (Setup → Signaling & Media) rather than CLI table syntax for this part, faster to validate visually with dropdowns than guess at table sub-commands blind.

**Media Realms** — one per leg:

[![Media Realms table, DefaultRealm and ClientRealm](screenshots/lab10-10-media-realms-table.png)](screenshots/lab10-10-media-realms-table.png)

| Name | Interface | Ports |
|---|---|---|
| `DefaultRealm` | O+M+C | 6000–65535 |
| `ClientRealm` | Client-Interface | 6000–6399 |

**SIP Interfaces** — one per leg, each bound to its own Media Realm:

[![SIP Interfaces table, SIPInterface_0 and Client-SIP](screenshots/lab10-11-sip-interfaces-table.png)](screenshots/lab10-11-sip-interfaces-table.png)

| Name | Network Interface | Media Realm |
|---|---|---|
| `SIPInterface_0` | O+M+C | `DefaultRealm` |
| `Client-SIP` | Client-Interface | `ClientRealm` |

**Proxy Set** (`ProxySet_0`), given the PBX's actual address:

[![Proxy Address confirmed, 192.168.64.9:5060 UDP](screenshots/lab10-12-proxy-address-confirmed.png)](screenshots/lab10-12-proxy-address-confirmed.png)

**IP Groups:**

[![IP Groups table, Default_IPG, PBX-Group, Client-Group](screenshots/lab10-13-ip-groups-table.png)](screenshots/lab10-13-ip-groups-table.png)

| Name | Type | Media Realm | Notes |
|---|---|---|---|
| `PBX-Group` | Server | `DefaultRealm` | Fixed proxy address, the PBX doesn't register |
| `Client-Group` | User | `ClientRealm` | No Proxy Set, softphones register dynamically |

**IP-to-IP Routing**, two rules for the two directions:

[![IP-to-IP Routing menu context, full topology tree built so far](screenshots/lab10-14-ip-to-ip-routing-menu.png)](screenshots/lab10-14-ip-to-ip-routing-menu.png)

[![PBX-to-Client routing rule](screenshots/lab10-15-pbx-to-client-route.png)](screenshots/lab10-15-pbx-to-client-route.png)

| Name | Source IP Group | Destination |
|---|---|---|
| `Client-to-PBX` | `Client-Group` | IP Group: `PBX-Group` |
| `PBX-to-Client` | `PBX-Group` | IP Group: `Client-Group` |

#### Getting the Softphones Registered

Linphone's registration kept failing even after updating the Registrar URI field. The SBC's syslog showed a repeated SIP parser error on every REGISTER attempt, and the actual Request-URI gave it away:

[![Linphone's SIP identity still showing sip:1001@[192.168.64.9:5060], invalid bracket syntax](screenshots/lab10-16-linphone-bracket-bug.png)](screenshots/lab10-16-linphone-bracket-bug.png)

The account's underlying SIP identity/domain field was separately still pointing at the old PBX IP, wrapped in `[ ]` (only valid syntax for an IPv6 literal), so the SBC's SIP parser correctly rejected every attempt. Editing the Registrar URI alone doesn't touch this deeper field. Deleted and recreated the 1001 account from scratch against `192.168.128.20` over UDP.

#### Gotcha: a `User`-type IP Group with no Proxy Set needs an explicit Classification rule

baresip's registration to the client leg failed with `500 Server Internal Error`. The SBC's syslog showed the real cause directly:

```
[WARNING] Classification failed.
[ERROR] SIPAppEngine::NewSBCCallArrived - CMR process FAILED
```

`Client-Group` is a `User`-type group (correct, since softphones register dynamically rather than sit at a known address), so it has no Proxy Set for the SBC to classify inbound traffic against. It had **Classify By Proxy Set** enabled by default, with nothing to actually match:

[![Client-Group showing Classify By Proxy Set: Enable, with no Proxy Set assigned](screenshots/lab10-17-classify-by-proxy-set.png)](screenshots/lab10-17-classify-by-proxy-set.png)

Disabling that setting alone doesn't add a classification path, it just removes one, so `Client-Group` needs an explicit `SBC > Classification` rule instead. The rule's `Source IP Address` field takes a match pattern, not a group name (a validation check catches an incorrect value before it's applied):

[![Classification rule, Source IP Address field validation](screenshots/lab10-18-classification-rule-error.png)](screenshots/lab10-18-classification-rule-error.png)

Set to `*` (match any), added the rule correctly:

```
Source SIP Interface: Client-SIP
Source IP Address: *
Action Type: Allow
IP Group Selection: Source IP Group → Client-Group
```

[![Classification rule fixed and applied](screenshots/lab10-19-classification-rule-fixed.png)](screenshots/lab10-19-classification-rule-fixed.png)

baresip registered successfully immediately after.

#### First Call Attempt, and the Codec/Encryption Chain

With both endpoints registered, the first call (1001 → 1002) failed:

[![baresip: no common audio or video codecs - rejected](screenshots/lab10-20-baresip-codec-error.png)](screenshots/lab10-20-baresip-codec-error.png)

Traced end-to-end with `sngrep` on the PBX (`sudo sngrep`, plain `sngrep` fails with a `CAP_NET_RAW` permissions error) and Wireshark on the Mac. Three separate causes, found and fixed in sequence.

**1. Codec restriction, applied through the standard `Coders Group → IP Profile → IP Group` chain.** The default Coders Group only carried G.711 A-law, too narrow for this pairing:

[![Coders Group table showing only G.711A-law configured](screenshots/lab10-21-coders-group-before.png)](screenshots/lab10-21-coders-group-before.png)

Extended it to include G.711 U-law as well:

[![Allowed Audio Coders sub-table with both G.711 A-law and U-law](screenshots/lab10-22-allowed-audio-coders.png)](screenshots/lab10-22-allowed-audio-coders.png)

Built `Default-Codec-Profile` (Allowed Audio Coders → an `Allowed-Codecs` group containing both G.711 variants, Allowed Coders Mode: Restriction) and assigned it to both `PBX-Group` and `Client-Group`, since the Coders Group itself only takes effect once it's referenced by an IP Profile applied to the relevant IP Groups:

[![Default-Codec-Profile IP Profile created](screenshots/lab10-23-ip-profile-created.png)](screenshots/lab10-23-ip-profile-created.png)

[![PBX-Group with Default-Codec-Profile assigned](screenshots/lab10-24-ip-profile-assigned.png)](screenshots/lab10-24-ip-profile-assigned.png)

**2. Still failed, now `488 Not Acceptable Here` from Asterisk.** `sngrep` on the INVITE showed the actual issue wasn't codecs at all:

[![sngrep call flow showing RTP/SAVP and a=crypto lines in the SDP offer](screenshots/lab10-25-sngrep-srtp-mismatch.png)](screenshots/lab10-25-sngrep-srtp-mismatch.png)

```
m=audio 6088 RTP/SAVP 0 8 100
a=crypto:1 AEAD_AES_128_GCM inline:...
```

Linphone was offering `RTP/SAVP`, mandatory SRTP, left over from the Lab 07/08 config, while baresip's SRTP had been deliberately stripped for this plain-RTP test. Disabled media encryption in Linphone's settings to match.

**3. Still failed, same error.** `sngrep` on the retry confirmed the SDP was now clean plain RTP (`RTP/AVP`, no crypto lines), and it was *still* rejected:

[![sngrep call flow, retry, plain RTP/AVP offered, still 488](screenshots/lab10-26-sngrep-plain-rtp-still-488.png)](screenshots/lab10-26-sngrep-plain-rtp-still-488.png)

Root cause was on the PBX itself: `/etc/asterisk/pjsip.conf` still had `media_encryption=sdes` on both `[1001]` and `[1002]` endpoints from Lab 08, so Asterisk required SRTP regardless of what either softphone or the SBC offered.

```
sudo sed -n '1740,1780p' /etc/asterisk/pjsip.conf   # confirmed exact line numbers first
sudo sed -i '1751s/media_encryption=sdes/media_encryption=no/' /etc/asterisk/pjsip.conf
sudo sed -i '1773s/media_encryption=sdes/media_encryption=no/' /etc/asterisk/pjsip.conf
```

```
voip-lab*CLI> pjsip reload
```

Call between 1001 and 1002, through the SBC, succeeded.

#### Confirming the Mediated Call

**Flow 1, client → SBC** (`192.168.128.1` ↔ `192.168.128.20`, captured on `bridge101`), Linphone's full codec offer visible: `opus speex speex g711U g711A ...`.

[![Wireshark flow graph, client leg, full codec list offered](screenshots/lab10-28-wireshark-client-leg-success.png)](screenshots/lab10-28-wireshark-client-leg-success.png)

**Flow 2, SBC → PBX** (`192.168.64.20` ↔ `192.168.64.9`, captured on `bridge100`), codec list narrowed to exactly `g711U g711A telephone-event`, the SBC's coder restriction visibly at work, not a passthrough:

[![Wireshark flow graph, PBX leg, restricted codec list](screenshots/lab10-27-wireshark-pbx-leg-success.png)](screenshots/lab10-27-wireshark-pbx-leg-success.png)

The contrast between the two captures, a broad codec offer on the client side narrowed to a fixed pair on the PBX side, is the clearest single piece of evidence that the SBC is actually mediating the session rather than proxying it untouched. Full call flow on both legs: INVITE → auth challenge → 100 Trying → 180 Ringing → 200 OK → ACK → RTP flowing both directions → clean BYE/200 OK teardown.

#### Findings Summary

| Area | Finding |
|---|---|
| Hypervisor networking | UTM's Shared Network mode puts every VM adapter on one subnet regardless of NIC count; a genuinely separate segment requires Host-Only (or an equivalent isolated network), not just a second NIC |
| VLAN tagging | Only meaningful when a leg shares a physical link with other traffic; tagging a dedicated isolated NIC breaks ARP resolution since the bridge won't pass 802.1Q frames |
| Config persistence | `activate` (CLI) and per-form `Apply` (GUI) both stage changes but don't persist them; `write` (CLI) and the GUI's top-right `Save` are the actual commit step, lost a full round of config to each once before learning this |
| Softphone config depth | Editing a client's Registrar/proxy field doesn't always touch its deeper SIP identity/domain field; a stale value there can keep generating malformed requests even after the visible setting looks fixed |
| SBC classification | A `User`-type IP Group with no Proxy Set needs an explicit `SBC > Classification` rule mapping its SIP Interface to the IP Group; disabling `Classify By Proxy Set` alone isn't sufficient |
| Codec/coder groups | A Coders Group has no effect until referenced by an IP Profile, which then has to be explicitly assigned to the relevant IP Groups |
| Media security chain | A `488`/no-common-codec failure can stack multiple independent causes (SBC coder restriction, client-side SRTP mismatch, PBX-side mandatory SRTP); traced with `sngrep`/Wireshark rather than guessing, each layer confirmed before moving to the next |
| Troubleshooting tooling | `sngrep` needs `sudo` for raw packet capture (`CAP_NET_RAW`); Wireshark on macOS needs the ChmodBPF helper installed to capture local interfaces without running as root each time |

---

## What Is Next

- Re-add TLS + SRTP end-to-end through the SBC (reusing the Lab 07 self-signed CA, or possibly Let's Encrypt via DNS-01 if a suitable domain is available), closing the plain-RTP gap deliberately left open in this lab
- Webex Calling Local Gateway and Microsoft Teams Direct Routing, side-by-side SBC trunk integrations into two cloud UC platforms
- A second Mediant SBC as an Active/Redundant HA pair
- NAT traversal (STUN/TURN/ICE)
- RTCP quality metrics during packet loss
- Docker-based monitoring stack (Grafana + Zabbix)
- Python scripts for Asterisk AMI automation
- sngrep filter reference for common triage scenarios

## What Is Next

- Re-add TLS + SRTP end-to-end through the SBC (reusing the Lab 07 self-signed CA, or possibly Let's Encrypt via DNS-01 if a suitable domain is available), closing the plain-RTP gap deliberately left open in this lab
- Webex Calling Local Gateway and Microsoft Teams Direct Routing, side-by-side SBC trunk integrations into two cloud UC platforms
- A second Mediant SBC as an Active/Redundant HA pair
- NAT traversal (STUN/TURN/ICE)
- RTCP quality metrics during packet loss
- Docker-based monitoring stack (Grafana + Zabbix)
- Python scripts for Asterisk AMI automation
- sngrep filter reference for common triage scenarios

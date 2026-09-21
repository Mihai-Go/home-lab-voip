# VoIP Home Lab - Asterisk, PJSIP, SIP Analysis

A hands-on voice infrastructure lab built on Apple Silicon, running Asterisk 22 with PJSIP, two registered softphones, and full SIP trace analysis using sngrep and Wireshark.

## What This Is

This lab replicates a core subset of what a voice support engineer deals with day to day: setting up a PBX, registering endpoints, making calls, and diagnosing failures from protocol traces.

It is not a tutorial project. It is a working lab with real failure scenarios introduced and diagnosed from the packet level up.

## Stack

| Component            | Version / Build       | Role                              |
| -------------------- | --------------------- | --------------------------------- |
| Apple M4 MacBook Air | macOS 26              | Host                              |
| UTM                  | latest                | ARM virtualization + x86 emulation |
| Ubuntu Server        | 26.04 LTS ARM64       | Asterisk PBX guest OS             |
| Rocky Linux          | minimal ARM64         | Kamailio SIP router guest OS      |
| Debian               | 12 bookworm amd64     | FreeSWITCH simulated carrier OS   |
| Asterisk             | 22.5.2                | SIP PBX (PJSIP)                   |
| AudioCodes Mediant SW | 7.40A.604/605         | Session Border Controller         |
| Kamailio             | 6.1.4                 | SIP router / signaling proxy      |
| FreeSWITCH           | SignalWire packages   | Simulated PSTN carrier trunk      |
| Linphone             | 6.1.2                 | Softphone - extension 1001        |
| baresip              | Homebrew              | Softphone - extension 1002        |
| Zoiper               | free                  | Early softphone testing           |
| sngrep               | latest / where available | Live SIP monitoring             |
| Wireshark            | latest                | PCAP capture and analysis         |
| tcpdump / nc / sipsak | distro/source builds  | Packet and SIP test tooling       |
| OpenSSL              | latest                | Certificate authority and TLS testing |
| fs_cli / ESL / CDR   | FreeSWITCH tooling    | Trunk observability               |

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

### Lab 10 - Introducing an AudioCodes SBC (Client → SBC → PBX)

#### Objective

Every lab up to this point put softphones directly against Asterisk. This lab introduces a real AudioCodes Mediant Software SBC between the clients and the PBX, the topology an actual voice deployment uses: the SBC terminates the client-facing leg, applies its own routing/media policy, and relays into the PBX on a separate leg. Goal for this lab: stand up the SBC, build the two-leg topology, wire up SIP routing on the SBC itself, and get a real call mediated end-to-end (not just proxied) between two softphones.

#### Why Emulated x86_64

The Mediant VE SBC only supports x86_64 hypervisors (VMware/KVM/Hyper-V). The Mac is Apple Silicon (ARM64), so the SBC VM runs under UTM's QEMU **emulation** (TCG), not native ARM virtualization like the Asterisk VM. Slower to boot and install, but the only option for running this appliance on Apple Silicon.

- ISO: Mediant SBC `sbc-c8-F7.40A.604.080` (CentOS 8 base)
- 8192 MB RAM, 4 CPU cores, 40 GB disk
- Install method: **Install Mediant SBC (VGA)** from the boot menu (the RS232 option is for real hardware over serial, not applicable here)

![AudioCodes Web GUI after base install](screenshots/lab10-01-application-status.png)

After install completes, reboot into **Local Boot**, and log in with the factory default `Admin` / `Admin`.

```
Mediant SW> show system version
```

![show system version output](screenshots/lab10-02-show-system-version.png)

Confirmed base install version `7.40A.604.080`, `Chassis: Standard PC (Q35 + ICH9, 2009) unsupported` (expected, since this is generic emulated hardware rather than a real appliance or a supported hypervisor), single network interface, `Board IP: 192.168.0.2/24`, factory default and not reachable from the Mac.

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

The SBC ships with one NIC (`GE_1`). Added a second (`GE_2`) in UTM, same driver (`Intel Gigabit Ethernet e1000`), before touching any SBC-side config:

```
Mediant SW# show network physical-port
```

![Both GE_1 and GE_2 confirmed UP](screenshots/lab10-03-physical-ports.png)

```
Port Num  Port Name  MAC Address        Speed  Duplexity  Link Status  Native VLAN  Driver
1         GE_1       5e:2a:b3:3d:e7:5a  1Gbps  FULL       UP           1            e1000
2         GE_2       16:40:66:cc:be:e5  1Gbps  FULL       UP           1            e1000
```

#### Re-IP'ing the PBX-Facing Leg

CLI navigation for this firmware: `configure network` → `interface network-if <index>` (not `network interface`, and `show`/`configure` don't share the same sub-argument names, worth knowing before assuming `?` output is complete).

```
enable
configure network
interface network-if 0
ip-address 192.168.64.20
activate
```

```
exit
exit
ping 192.168.64.9
```

![41/41 successful pings from the SBC to the PBX](screenshots/lab10-04-pbx-leg-ping.png)

PBX leg confirmed live, 0% packet loss.

#### Gotcha: UTM's Shared Network is one subnet, not one-per-NIC

Attaching a second NIC to a VM doesn't create a second subnet by itself. Both `GE_1` and `GE_2`, left on UTM's default **Shared Network** mode, land on the *same* underlying bridge (`bridge100`, `192.168.64.0/24`) regardless of NIC count. Confirmed on the Mac side:

```
ifconfig | grep -A2 bridge100
netstat -rn | grep 192.168
```

`bridge100` showed both `vmenet0` and `vmenet1` as members, and there was no route at all to the intended client-leg subnet (`192.168.65.0/24` at the time). The client leg's address wasn't unreachable because of an SBC misconfiguration, it was unreachable because the hypervisor network topology didn't actually provide two separate segments.

**Fix:** switched `GE_2`'s UTM adapter from Shared Network to **Host-Only**. This creates a genuinely isolated segment with the Mac itself gaining a real interface on it:

```
inet 192.168.128.1 netmask 0xffffff00 broadcast 192.168.128.255   (bridge101)
```

Client leg re-IP'd to match this actual subnet, `192.168.128.20/24`.

#### Gotcha: VLAN tagging only makes sense when a leg shares a physical link

The client-leg's logical interface (`network-dev`) was originally built with `tagging tagged`, `vlan-id 2`, reasoning that made sense back when both NICs looked like they might share one physical wire. Once `GE_2` became its own dedicated Host-Only link with nothing else on it, that tagging actively broke things: UTM's Host-Only bridge isn't 802.1Q-aware and only passes untagged frames, so ARP for the SBC's client IP never resolved (`link#28` with no MAC in the Mac's ARP table, a clear sign of an unanswered ARP, not a routing problem).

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

| Name | Interface | Ports |
|---|---|---|
| `DefaultRealm` | O+M+C | 6000–65535 |
| `ClientRealm` | Client-Interface | 6000–6399 |

**SIP Interfaces** — one per leg, each bound to its own Media Realm:

| Name | Network Interface | Media Realm |
|---|---|---|
| `SIPInterface_0` | O+M+C | `DefaultRealm` |
| `Client-SIP` | Client-Interface | `ClientRealm` |

**IP Groups:**

| Name | Type | Media Realm | Notes |
|---|---|---|---|
| `PBX-Group` | Server | `DefaultRealm` | Fixed proxy address, the PBX doesn't register |
| `Client-Group` | User | `ClientRealm` | No Proxy Set, softphones register dynamically |

**Proxy Set** (`ProxySet_0`), given the PBX's actual address:

```
Proxy Address: 192.168.64.9:5060, Transport: UDP
```

**IP-to-IP Routing**, two rules for the two directions:

| Name | Source IP Group | Destination |
|---|---|---|
| `Client-to-PBX` | `Client-Group` | IP Group: `PBX-Group` |
| `PBX-to-Client` | `PBX-Group` | IP Group: `Client-Group` |

![Client-to-PBX IP-to-IP routing rule](screenshots/lab10-05-client-to-pbx-routing.png)

#### Gotcha: a `User`-type IP Group with no Proxy Set needs an explicit Classification rule

baresip's registration to the client leg failed with `500 Server Internal Error`. The SBC's syslog showed the real cause directly:

```
[WARNING] Classification failed.
[ERROR] SIPAppEngine::NewSBCCallArrived - CMR process FAILED
```

`Client-Group` is a `User`-type group (correct, since softphones register dynamically rather than sit at a known address), so it has no Proxy Set for the SBC to classify inbound traffic against. It had **Classify By Proxy Set** enabled by default, with nothing to actually match. Disabling that setting alone wasn't sufficient, it just removed one matching option without providing another.

**Fix:** added an explicit rule under SBC → Classification:

```
Source SIP Interface: Client-SIP
Source IP Address: *
Action Type: Allow
IP Group Selection: Source IP Group → Client-Group
```

baresip registered successfully immediately after.

![Classification rule mapping the client SIP interface to Client-Group](screenshots/lab10-06-classification-rule.png)

![baresip registered successfully after the classification fix](screenshots/lab10-07-baresip-registered.png)

Linphone's registration needed a separate fix: editing the account's Registrar URI field alone wasn't enough, the account's underlying SIP identity/domain field was still pointing at the old PBX IP wrapped in invalid `[ ]` bracket syntax (only valid for IPv6 literals), causing the SBC's SIP parser to correctly reject every REGISTER attempt. Deleted and recreated the 1001 account from scratch against `192.168.128.20` over UDP.

#### First Call Attempt, and the Codec/Encryption Chain

With both endpoints registered, the first call (1001 → 1002) failed:

```
call: no common audio or video codecs - rejected
```

Traced end-to-end with `sngrep` on the PBX (`sudo sngrep`, plain `sngrep` fails with a `CAP_NET_RAW` permissions error) and Wireshark on the Mac. Three separate causes, found and fixed in sequence:

**1. SBC's default Coders Group only had G.711 A-law.** Added G.711 U-law alongside it. Discovered a Coders Group does nothing on its own until referenced by an **IP Profile**, which then has to be assigned to the IP Groups. Built `Default-Codec-Profile` (Allowed Audio Coders → an `Allowed-Codecs` group containing both G.711 variants, Allowed Coders Mode: Restriction), assigned it to both `PBX-Group` and `Client-Group`.

![Default codec profile restricting calls to the allowed G.711 coders](screenshots/lab10-08-codec-profile.png)

**2. Still failed, now `488 Not Acceptable Here` from Asterisk.** `sngrep` on the INVITE showed the actual issue wasn't codecs at all:

```
m=audio 6088 RTP/SAVP 0 8 100
a=crypto:1 AEAD_AES_128_GCM inline:...
```

Linphone was offering `RTP/SAVP`, mandatory SRTP, left over from the Lab 07/08 config, while baresip's SRTP had been deliberately stripped for this plain-RTP test. Disabled media encryption in Linphone's settings to match.

![sngrep showing the SRTP offer and 488 Not Acceptable Here](screenshots/lab10-09-srtp-mismatch-sngrep.png)

**3. Still failed, same error.** Root cause was on the PBX itself: `/etc/asterisk/pjsip.conf` still had `media_encryption=sdes` on both `[1001]` and `[1002]` endpoints from Lab 08, so Asterisk required SRTP regardless of what either softphone or the SBC offered.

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

![Wireshark flow graph, client leg, full codec list offered](screenshots/lab10-10-wireshark-client-leg.png)

**Flow 2, SBC → PBX** (`192.168.64.20` ↔ `192.168.64.9`, captured on `bridge100`), codec list narrowed to exactly `g711U g711A telephone-event`, the SBC's coder restriction visibly at work, not a passthrough:

![Wireshark flow graph, PBX leg, restricted codec list](screenshots/lab10-11-wireshark-pbx-leg.png)

The contrast between the two captures, a broad codec offer on the client side narrowed to a fixed pair on the PBX side, is the clearest single piece of evidence that the SBC is actually mediating the session rather than proxying it untouched. Full call flow on both legs: INVITE → auth challenge → 100 Trying → 180 Ringing → 200 OK → ACK → RTP flowing both directions → clean BYE/200 OK teardown.

#### Findings Summary

| Area | Finding |
|---|---|
| Hypervisor networking | UTM's Shared Network mode puts every VM adapter on one subnet regardless of NIC count; a genuinely separate segment requires Host-Only (or an equivalent isolated network), not just a second NIC |
| VLAN tagging | Only meaningful when a leg shares a physical link with other traffic; tagging a dedicated isolated NIC breaks ARP resolution since the bridge won't pass 802.1Q frames |
| Config persistence | `activate` (CLI) and per-form `Apply` (GUI) both stage changes but don't persist them; `write` (CLI) and the GUI's top-right `Save` are the actual commit step, lost a full round of config to each once before learning this |
| SBC classification | A `User`-type IP Group with no Proxy Set needs an explicit `SBC > Classification` rule mapping its SIP Interface to the IP Group; disabling `Classify By Proxy Set` alone isn't sufficient |
| Codec/coder groups | A Coders Group has no effect until referenced by an IP Profile, which then has to be explicitly assigned to the relevant IP Groups |
| Media security chain | A `488`/no-common-codec failure can stack multiple independent causes (SBC coder restriction, client-side SRTP mismatch, PBX-side mandatory SRTP); traced with `sngrep`/Wireshark rather than guessing, each layer confirmed before moving to the next |
| Troubleshooting tooling | `sngrep` needs `sudo` for raw packet capture (`CAP_NET_RAW`); Wireshark on macOS needs the ChmodBPF helper installed to capture local interfaces without running as root each time |

---

### Lab 11 - SRTP/TLS Through the SBC

Lab 10 proved the client-to-SBC-to-PBX call path end to end, but deliberately left media in the clear (`media_encryption=no` on both softphone endpoints) as a clean plain-RTP baseline. This lab closes that gap: TLS on SIP signaling and SRTP on media, re-introduced through the SBC rather than directly between the endpoints.

#### Topology recap

- **PBX leg** (`network-if-0` / GE_1): `192.168.64.20/24`, O+M+C
- **Client leg** (`network-if-1` / GE_2): `192.168.128.20/24`, Media+Control, UTM Host-Only bridge
- Softphones: Linphone (1001), baresip (1002)
- SBC: AudioCodes Mediant SW, evaluation license (3-minute call cap)

#### 1. Rebuilding the CA and issuing certificates

The Lab 07 CA's certificate (`ca.crt`) was still on disk, but its private key had never been saved anywhere retrievable. A CA without its key is dead weight - it can't sign anything new - so rather than chase a lost key, a fresh root CA was generated:

```
openssl req -x509 -new -nodes -newkey rsa:4096 \
  -keyout ca.key -out ca.crt \
  -days 3650 -sha256 \
  -subj "/CN=Home Lab Root CA"
```

Three leaf certificates were then issued against the new CA, one per identity that needs to present a certificate in this design:

| Certificate | CN | Used by |
|---|---|---|
| `sbc-client.crt` | `192.168.128.20` | SBC's client-facing TLS Context |
| `sbc-pbx.crt` | `192.168.64.20` | SBC's PBX-facing TLS Context |
| `asterisk.crt` | `192.168.64.9` | Asterisk's own TLS transport |

The PBX's existing Lab 07 server cert was replaced with `asterisk.crt`, since its old chain no longer validated against anything once the CA was regenerated. Confirmed live with a direct TLS probe against the PBX:

```
openssl s_client -connect 192.168.64.9:5061 -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

```
subject=CN=192.168.64.9
issuer=CN=Home Lab Root CA
```

#### 2. TLS Contexts on the SBC

Two TLS Contexts were built, one per leg, each with its own key/cert pair plus the shared CA as a trusted root:

- **Client-TLS** (`#1`) - key + cert for `192.168.128.20`, CA imported as trusted root
- **PBX-TLS** (`#2`) - key + cert for `192.168.64.20`, CA imported as trusted root

![Certificate upload form](screenshots/lab11-image07.png)

Certificate Information confirms each context is carrying the correct identity, signed by the new CA:

![TLS Context #1 - Client-TLS certificate, CN=192.168.128.20](screenshots/lab11-image21.png)
![TLS Context #2 - PBX-TLS certificate, CN=192.168.64.20](screenshots/lab11-image16.png)

The CA itself was imported into each context's Trusted Root Certificate store separately - trust isn't shared automatically between contexts just because the same root was used for both:

![Trusted Root Certificates on PBX-TLS, showing Home Lab Root CA imported](screenshots/lab11-image19.png)

One format note worth keeping for next time: the certificate upload dialog only accepted `.pem`, not `.crt` - functionally identical content, different extension filter on that specific field.

#### 3. SIP Interfaces - dual transport, not dual interfaces

This SBC's SIP Interface config exposes UDP, TCP, and TLS ports on the *same* interface entry, so there was no need to stand up separate interfaces per transport. The existing `Client-SIP` and `SIPInterface_0` interfaces were each pointed at their matching TLS Context, with UDP left untouched on port 5060:

![Client-SIP: TLS Context set to Client-TLS, port 5061](screenshots/lab11-image09.png)
![SIPInterface_0: TLS Context set to PBX-TLS, port 5061](screenshots/lab11-image08.png)

#### 4. Media Security - two switches, not one

Getting SRTP working through the SBC (rather than just relayed transparently) took two separate settings, and the second one isn't obvious from the per-profile config alone.

**Per-IP-Profile setting:** `Default-Codec-Profile` → Media Security → **SBC Media Security Mode** set to `Secured`, which makes the SBC actively negotiate and enforce SRTP on each leg rather than passing whatever the endpoints offer straight through.

That alone wasn't enough. Every call still failed with a `488 Not Acceptable Here`, and the SBC's own Message Log pointed at something upstream of the per-profile setting entirely:

![SBC CDR History showing repeated NO_MATCH terminations](screenshots/lab11-image05.png)

> `SBCSDPSecurityFeature::EnforceRestrictions: Reject media#0 because media security feature key or the parameter ENABLEMEDIASECURITY is disabled`

The License Key page confirmed Media Encryption was fully licensed on this device, so this wasn't a licensing gate - it's a separate, device-wide toggle that sits above the per-profile policy: **Setup → Signaling & Media → Media → General Media Settings → Media Security = Enable**. Flipping that flag also required a graceful device reset before it actually took effect; Apply + Save alone left the running process on the old value, which the Message Log kept confirming with identical rejections until the reset went through.

With both the global toggle and the per-profile `Secured` mode in place, the same test call went through cleanly - `baresip` (1002) to Linphone (1001), full TLS+SRTP.

#### 5. Reverting media_encryption on Asterisk

Both `pjsip.conf` endpoints (`[1001]`, `[1002]`) still had `media_encryption=no` from the Lab 10 plain-RTP baseline. Reverted to `sdes` and reloaded:

![Terminal - grep confirming media_encryption lines, sed reverting both to sdes, pjsip reload, endpoint show confirming sdes](screenshots/lab11-image04.png)

#### 6. Softphone reconfiguration

Both endpoints needed the registrar moved to the SBC's TLS port and SRTP re-enabled, plus explicit trust in the new CA since it isn't a public root.

**baresip** (`~/.baresip/accounts`):

```
<sip:1002@192.168.128.20:5061;transport=tls>;auth_pass=pass1002;mediaenc=srtp
```

CA trust added in `~/.baresip/config`:

![baresip config before - sip_cafile pointing at the system bundle](screenshots/lab11-image17.png)
![baresip config after - sip_cafile pointing at the lab CA](screenshots/lab11-image02.png)

Clean registration and a successful TLS/SRTP call:

![baresip startup log - TLS registration, mediaenc srtp, 200 OK](screenshots/lab11-image06.png)

**Linphone** account, configured with an explicit Registrar URI rather than relying on the domain field alone to imply transport:

![Linphone third-party SIP account - domain 192.168.128.20:5061, transport TLS, explicit Registrar URI](screenshots/lab11-image15.png)

Linphone's own `root_ca` setting defaults to its bundled public trust store, which - same as baresip - has no knowledge of a private lab CA. That was repointed directly in `linphonerc` at the lab CA, alongside `media_encryption=srtp` and `default_proxy=0` to activate the account on launch.

#### 7. Design decision: signaling trust boundary

Extending TLS signaling to the SBC-to-PBX leg was evaluated and deliberately not carried forward for this build.

With the client leg fully secured, the same treatment was tested on the PBX-facing side. The outbound proxy's TLS Context was set to `PBX-TLS`:

![ProxySet_0 general settings - SBC IPv4 SIP Interface SIPInterface_0, TLS Context Name PBX-TLS](screenshots/lab11-image12.png)

and its Proxy Address was pointed at the PBX's TLS transport instead of its UDP listener:

![Proxy Address changed to 192.168.64.9:5061, Transport Type TLS](screenshots/lab11-image14.png)

The SBC's Message Log showed the resulting handshake attempts being rejected at the PBX side (`GENERAL_FAILED`), even after a graceful SBC reset to rule out the same live-vs-saved config gap hit earlier with the Media Security toggle. Given that the PBX leg sits entirely within the trusted internal segment - not exposed the way the client-facing leg is - this was left as SRTP-only media with the signaling on UDP, which mirrors a common production pattern: TLS mandated at the SBC's untrusted edge, media security carried through to every leg, but internal SIP signaling not necessarily wrapped in TLS since that segment is already inside the boundary the SBC exists to protect.

#### 8. Verification

**Client leg** - Wireshark capture on the client-facing bridge interface, filtered to `tcp.port == 5061`. Full TLS 1.3 handshake (`Client Hello` → `Server Hello` → `Change Cipher Spec`), followed entirely by opaque `Application Data` records:

![Packet list - TLS 1.3 handshake sequence](screenshots/lab11-image03.png)
![Protocol detail pane - TLSv1.3 Record Layer, Handshake Protocol: Server Hello](screenshots/lab11-image13.png)

Wireshark labels the post-handshake traffic as SIP based on the well-known port number alone - it identifies the port, it does not decrypt the payload. There is no readable SIP anywhere in this capture past the handshake.

**PBX leg** - sngrep capture on the Asterisk VM, confirming SRTP media negotiated over the (deliberately) UDP-signaled path:

![sngrep call flow - INVITE with SDP showing RTP/SAVP and a=crypto AES_CM_128_HMAC_SHA1_80](screenshots/lab11-image18.png)

#### Result

| Leg | Signaling | Media |
|---|---|---|
| Softphones ↔ SBC | TLS 1.3, port 5061 | SRTP (SDES) |
| SBC ↔ Asterisk | UDP, port 5060 | SRTP (SDES) |

The Lab 10 plain-RTP gap is closed on both legs. The asymmetric signaling transport is a deliberate trust-boundary decision, not an unresolved issue - documented above with the evidence from the SBC's own Message Log rather than left unexplained.

#### Next up

* Kamailio, with FreeSWITCH as the trunk-side element
* IPsec
* HA SBC
* Monitoring
* Webex Calling Local Gateway / Microsoft Teams Direct Routing

---

### Lab 12: Kamailio + FreeSWITCH, Simulated PSTN Trunk

Continuing on from Lab 11 (SRTP/TLS re-add), this lab moves away from PBX-level hardening and builds out a second signaling and trunk layer alongside the existing Asterisk PBX and AudioCodes SBC. Kamailio takes the role of a SIP router/proxy (a signaling decision point sitting in front of the PBX), and FreeSWITCH plays a simulated PSTN carrier trunk on the other side of it. Together they give the lab a genuinely mixed-vendor, multi-role stack rather than one flavor of software wearing different hats.

The build follows a layered plan, each layer proven with real traffic before moving to the next:

- **Layer 1**, core trunk simulation: digest-authenticated SIP profile, no open relay, real DID routing.
- **Layer 2**, realistic carrier behavior: codec restriction, gateway fallback/LCR.
- **Layer 3**, observability: CDR and ESL, feeding the planned OVOC-style monitoring platform.
- **Layer 4** (optional stretch, not built in this pass): a second live trunk for genuine LCR choice, plus call admission control.

Everything below is sequenced to reflect what actually ended up working, in the order it was proven. False starts and abandoned approaches are named as diagnostic steps, not left in as if they were the final path.

#### Topology

```
                 192.168.64.0/24 (existing lab network, untouched)
        +-------------+          +-------------+
        |  Asterisk   |          |  AudioCodes |
        |  PBX (.9)   |          |  SBC (.20)  |
        +-------------+          +-------------+
               ^
               |  (no route yet, isolated by design,
               |   pending a future router/gateway VM)
               |
        +------+------+   10.10.10.0/24 (new SIP/trunk segment)   +-------------+
        |  Kamailio   |  -------------------------------------->  |  FreeSWITCH |
        |  (.10)      |  <--------------------------------------  |  (.20:5090) |
        +-------------+       digest-authenticated trunk          +-------------+
```

Both VMs carry two NICs: one on the shared `192.168.64.x` network for management, SSH, and internet access, and a second statically addressed on the isolated `10.10.10.0/24` segment with no gateway configured. That missing gateway is intentional, it proves the segment is genuinely isolated until a router VM exists to bridge it, and several of the results below rely on it.

---

#### Part 1: Kamailio, SIP Router / Signaling Proxy

##### VM specs

- Rocky Linux, minimal/CLI install
- 2 vCPU, 2 GB RAM, 15 GB disk
- Native ARM64 virtualization (matches the Apple Silicon host)

##### Networking build

With a single NIC initially configured statically at `10.10.10.10/24` and no gateway, SSH from the Mac was unreliable, and the UTM console alone wasn't a pleasant way to work. The fix was to temporarily revert that NIC to DHCP so SSH would come up cleanly, get a proper terminal, and only then continue the rest of the networking rather than fighting it blind through the console.

![NIC reverted to DHCP so SSH works](screenshots/lab12-kam-01-nic-dhcp-fix.png)

That temporary DHCP switch left the interface carrying both the old static address and the new DHCP lease at once, `nmcli`'s `ipv4.method auto` change doesn't clear a previously assigned manual address, it just changes how the interface acquires new ones. Cleaned up with:

```bash
sudo nmcli connection modify enp0s1 -ipv4.addresses 10.10.10.10/24
sudo nmcli connection down enp0s1 && sudo nmcli connection up enp0s1
ip addr show enp0s1
```

![Address cleaned up on enp0s1](screenshots/lab12-kam-02-ip-cleanup.png)

With SSH now reliable, the second NIC was added in UTM as Host-Only:

```bash
nmcli device status
```

![Second NIC visible after adding it in UTM](screenshots/lab12-kam-03-second-nic.png)

and brought up statically:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 10.10.10.10/24
sudo nmcli connection down "Wired connection 1" && sudo nmcli connection up "Wired connection 1"
ip addr show enp0s2
```

![enp0s2 up with the static SIP segment address](screenshots/lab12-kam-04-enp0s2-static.png)

One more real-world catch: setting both NICs to Host-Only mode cut off internet access entirely, since Host-Only has no NAT path out, and Kamailio hadn't been installed yet. The management NIC (`enp0s1`) was switched back to Shared Network mode specifically to restore internet access for the install, while `enp0s2` stayed on the isolated `10.10.10.10/24` segment as intended. That's the final, correct state: one NIC for management and internet, one NIC dedicated to the SIP segment with no gateway.

##### Installation

Kamailio isn't in Rocky's default repos or EPEL, installed from its own official repo:

```bash
sudo curl -o /etc/yum.repos.d/kamailio.repo https://rpm.kamailio.org/rocky/kamailio.repo
sudo dnf install kamailio -y
kamailio -V
sudo systemctl enable --now kamailio
sudo systemctl status kamailio
```

##### Initial verification and binding fix

```bash
sudo ss -ulnp | grep kamailio
```

![Kamailio bound to loopback only by default](screenshots/lab12-kam-06-loopback-bind.png)

That confirms it, Kamailio was only listening on `127.0.0.1:5060`, loopback only. It won't receive any SIP traffic from the real lab network until it's pointed at the actual interface. Firewall needed the port opened explicitly too, since `firewalld` blocks SIP traffic by default even with the service running:

```bash
sudo firewall-cmd --add-port=5060/udp --permanent
sudo firewall-cmd --reload
```

The default config's commented-out listen example (line 213) was uncommented and pointed at the real segment address:

```bash
sudo sed -i 's/# listen=udp:10.0.0.10:5060/listen=udp:10.10.10.10:5060/' /etc/kamailio/kamailio.cfg
sudo systemctl restart kamailio
sudo ss -ulnp | grep kamailio
```

![Kamailio now bound to the real SIP segment address](screenshots/lab12-kam-07-listen-fixed.png)

##### Tooling gap: sngrep and sipsak unavailable on aarch64

`sngrep` isn't in Rocky's default repos, and after adding EPEL, both `sngrep` and `sipsak` turned out to be unavailable for aarch64 specifically (confirmed via an empty `repoquery`), a real package-coverage gap on Apple Silicon, not a misconfiguration. `tcpdump` and `nc` (netcat) became the verification tools for this VM going forward.

##### Basic relay verification

```bash
sudo tcpdump -i any udp port 5060 -A
```

Then from a second SSH session, a synthetic OPTIONS request:

```bash
printf 'OPTIONS sip:10.10.10.10 SIP/2.0\r\nVia: SIP/2.0/UDP 10.10.10.10:5061;branch=z9hG4bK776asdhds\r\nMax-Forwards: 70\r\nTo: <sip:10.10.10.10>\r\nFrom: <sip:test@10.10.10.10>;tag=1928301774\r\nCall-ID: a84b4c76e66710test\r\nCSeq: 1 OPTIONS\r\nContact: <sip:test@10.10.10.10:5061>\r\nContent-Length: 0\r\n\r\n' | nc -u -w1 10.10.10.10 5060
```

Kamailio responded `200 Keepalive`, correctly identifying itself as `kamailio (6.1.4 (aarch64/Linux))`, confirming it's alive, correctly bound, and processing SIP at the transport layer. Worth documenting rather than glossing over: self-directed traffic on the same host travels over `lo`, not the physical NIC, so `tcpdump -i any` (not a specific interface) is required to actually see it.

##### Dial-peer style routing logic

The default config already has a `route[PSTN]` block, shown here before any edits:

```bash
sudo sed -n '546,620p' /etc/kamailio/kamailio.cfg
```

![Default request_route block](screenshots/lab12-kam-08-request-route-default.png)

```bash
sudo sed -n '966,1004p' /etc/kamailio/kamailio.cfg
```

![Default route[PSTN] block](screenshots/lab12-kam-09-route-pstn-default.png)

This default `PSTN` route is shaped for classic "dial `+1234` to break out to a real carrier" logic (a `+` or `00` prefix, plus a single hardcoded gateway IP), not the "route to PBX vs simulated trunk based on prefix" pattern this lab needs. Rather than repurpose it awkwardly, a dedicated `route[LABROUTE]` block was written and inserted before it:

```bash
cat << 'EOF' | sudo tee /tmp/labroute.txt
route[LABROUTE] {
    # Lab dial-peer style routing
    # 1xxx -> internal PBX extensions (Asterisk at 192.168.64.9)
    if ($rU =~ "^1[0-9]{3}$") {
        $du = "sip:192.168.64.9:5060";
        route(RELAY);
        exit;
    }

    # 9xxx -> simulated PSTN trunk breakout (FreeSWITCH, not yet deployed)
    if ($rU =~ "^9[0-9]{3}$") {
        sl_send_reply("480", "Temporarily Unavailable - Trunk Not Deployed");
        exit;
    }

    # no dial-peer matched
    sl_send_reply("404", "Not Found - No Route Matched");
    exit;
}
EOF
```

![labroute.txt written correctly](screenshots/lab12-kam-10-labroute-tempfile.png)

```bash
sudo sed -i '965r /tmp/labroute.txt' /etc/kamailio/kamailio.cfg
grep -n "route(PSTN)\|route(LOCATION)" /etc/kamailio/kamailio.cfg
```

![route(LABROUTE) wired in ahead of route(PSTN)](screenshots/lab12-kam-11-labroute-wired.png)

Config validated clean and restarted:

![Config validated and restarted cleanly](screenshots/lab12-kam-12-config-validated.png)

![systemctl status confirmed after restart](screenshots/lab12-kam-13-systemctl-status-again.png)

##### Verification of all three cases

```bash
sudo tcpdump -i any udp port 5060 -A
```

![Synthetic 1xxx test captured](screenshots/lab12-kam-14-1xxx-test-capture.png)

| Test | Number | Result | What it proves |
|---|---|---|---|
| Internal route | `1001` | `100 Trying`, attempted relay to PBX, `408 Request Timeout` after ~30s | The regex match and relay logic work correctly, and this VM genuinely cannot reach `192.168.64.0/24` yet, real confirmation the network segmentation is functioning as designed, not a failure |
| Placeholder trunk | `9001` | Immediate `480 Temporarily Unavailable, Trunk Not Deployed` | Correct "route exists, destination not built yet" placeholder |
| No match | `2999` | Immediate `404 Not Found, No Route Matched` | Correct "no dial-peer matched" rejection |

![Synthetic 9xxx test captured](screenshots/lab12-kam-15-9xxx-test-capture.png)

Kamailio's basic-lab routing steps, install, real routing logic, no-match rejection, are complete and verified. Trunk complexity comes next, once FreeSWITCH exists.

---

#### Part 2: FreeSWITCH, Simulated Carrier Trunk

##### OS decision journey

The original plan was Ubuntu Server LTS on native ARM64 virtualization, matching the Asterisk PBX's OS family. This was abandoned after repeated binary-package dependency failures pulling FreeSWITCH in from SignalWire's repo: `mod-av` needing `libavcodec59`, then `sox`/`flac`, then a cascade through `libjpeg62-turbo`/`libsofia-sip-ua0`/`libspandsp4`, all under both `bookworm` and `trixie` codename overrides.

The root cause: SignalWire's repo is only genuinely built and tested against real Debian codenames (`buster`/`bullseye`/`bookworm`/`trixie`/`sid`). Ubuntu was never an officially supported target, overriding the codename string only works when Ubuntu's underlying library versions happen to closely match a given Debian release, and this Ubuntu version had drifted too far. Combined with ARM64's own package-coverage gaps (the same class of issue as Kamailio's `sngrep`/`sipsak` gap), the fix was to switch entirely: **Debian 12 (bookworm), amd64, emulated x86_64** in UTM (QEMU TCG rather than native ARM64 virtualization), the same emulation approach already used for the AudioCodes SBC VMs. On genuine bookworm amd64, `freeswitch-meta-all` installed cleanly in one shot with no dependency cascades at all.

##### SignalWire Personal Access Token requirement

FreeSWITCH's pre-built binary packages now require a free SignalWire Personal Access Token to authenticate against the repo (a relatively recent policy change, distinct from SignalWire's own cloud calling/messaging API token):

```bash
sudo apt install -y gnupg2 wget lsb-release ca-certificates
export TOKEN=your_signalwire_pat_here

sudo wget --http-user=signalwire --http-password=$TOKEN \
  -O /usr/share/keyrings/signalwire-freeswitch-repo.gpg \
  https://freeswitch.signalwire.com/repo/deb/debian-release/signalwire-freeswitch-repo.gpg

echo "machine freeswitch.signalwire.com login signalwire password $TOKEN" | sudo tee /etc/apt/auth.conf
sudo chmod 600 /etc/apt/auth.conf

echo "deb [signed-by=/usr/share/keyrings/signalwire-freeswitch-repo.gpg] https://freeswitch.signalwire.com/repo/deb/debian-release/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/freeswitch.list

sudo apt update
```

On genuine Debian, `lsb_release -sc` returns `bookworm` correctly with no override needed.

##### Installation

Debian's minimal install doesn't include `sudo` by default, that had to be added first:

```bash
su -
apt install -y sudo
usermod -aG sudo mihaig
exit
```

Then the actual install:

```bash
sudo apt install -y freeswitch-meta-all freeswitch-sounds-en-us-callie
```

![freeswitch-meta-all installed and running](screenshots/lab12-fs-01-install-check.png)

![Service status confirmed](screenshots/lab12-fs-02-install-check-2.png)

##### mod_sofia false alarm

An early check found `fs_cli -x "sofia status"` returning "command not found" and nothing bound on 5060/5080, `module_exists mod_sofia` returned `false`. The troubleshooting sweep (checking the package, the `.so` file on disk, the autoload config, a manual load attempt, and the log) is captured here:

![Working through the mod_sofia troubleshooting sweep](screenshots/lab12-fs-03-mod-sofia-troubleshoot.png)

The cause: an earlier manual `fs_cli -x "load mod_sofia"` had been interrupted (Ctrl+C) mid-load, since Sofia's multi-profile startup can take several seconds and looked like it had hung. That left the module in a broken half-started state. A full `sudo systemctl restart freeswitch` resolved it cleanly, `internal` (5060) and `external` (5080) both came up `RUNNING`.

##### Networking

Same dual-NIC pattern as Kamailio: management NIC on DHCP, second NIC added as Host-Only and configured statically. Debian uses the classic `ifupdown` layout rather than netplan:

```bash
sudo tee -a /etc/network/interfaces > /dev/null <<'EOF'

### SIP trunk segment (Kamailio <-> FreeSWITCH)
allow-hotplug enp0s2
iface enp0s2 inet static
    address 10.10.10.20
    netmask 255.255.255.0
EOF

sudo ifup enp0s2
```

No gateway line, same deliberate isolation as Kamailio's second NIC. Connectivity confirmed both ways:

```bash
ping -c 4 10.10.10.10
```

![Ping confirms connectivity between Kamailio and FreeSWITCH](screenshots/lab12-fs-04-ping-kamailio.png)

##### Layer 1: core trunk simulation

A dedicated `carrier-trunk` SIP profile was built, bound specifically to `10.10.10.20:5090` rather than the vanilla `internal`/`external` profiles (which bind to the auto-detected public IP), keeping the trunk strictly on the isolated lab segment:

```bash
sudo tee /etc/freeswitch/sip_profiles/carrier-trunk.xml > /dev/null <<'EOF'
<profile name="carrier-trunk">
  <gateways>
  </gateways>
  <domains>
    <domain name="all" alias="false" parse="true"/>
  </domains>
  <settings>
    <param name="debug" value="0"/>
    <param name="sip-trace" value="no"/>
    <param name="rfc2833-pt" value="101"/>
    <param name="sip-ip" value="10.10.10.20"/>
    <param name="sip-port" value="5090"/>
    <param name="rtp-ip" value="10.10.10.20"/>
    <param name="dialplan" value="XML"/>
    <param name="context" value="carrier-trunk"/>
    <param name="dtmf-duration" value="2000"/>
    <param name="inbound-codec-prefs" value="PCMU,PCMA,G729"/>
    <param name="outbound-codec-prefs" value="PCMU,PCMA,G729"/>
    <param name="rtp-timer-name" value="soft"/>
    <param name="local-network-acl" value="none"/>
    <param name="auth-calls" value="true"/>
    <param name="challenge-realm" value="carrier-trunk.lab"/>
    <param name="manage-presence" value="false"/>
    <param name="inbound-codec-negotiation" value="greedy"/>
  </settings>
</profile>
EOF
```

(Codec list and negotiation mode shown here reflect the Layer 2 hardening covered further down, included at this point to avoid a second full profile listing.)

![carrier-trunk profile confirmed](screenshots/lab12-fs-05-carrier-trunk-profile.png)

A matching dialplan context handles DID routing, and an ACL is added restricting the profile to Kamailio's IP alone:

```bash
cat /etc/freeswitch/autoload_configs/acl.conf.xml
```

![ACL config before the trunk-specific list is added](screenshots/lab12-fs-06-acl-conf-before.png)

```bash
sudo sed -i '/<list name="domains" default="deny">/i\
    <list name="carrier-trunk-acl" default="deny">\
      <node type="allow" cidr="10.10.10.10/32"/>\
    </list>\
' /etc/freeswitch/autoload_configs/acl.conf.xml
```

```bash
fs_cli -x "reloadxml"
fs_cli -x "sofia profile carrier-trunk start"
fs_cli -x "sofia status"
```

![carrier-trunk profile RUNNING and bound to 10.10.10.20:5090](screenshots/lab12-fs-07-sofia-status-carrier-trunk.png)

One small oddity worth documenting: a stray `carrier-trunk::example.com` gateway showed `NOREG` even though `<gateways></gateways>` was left empty in the profile file. Traced to `vars.xml`:

```bash
grep -B2 -A2 "joeuser" /etc/freeswitch/vars.xml
```

![The phantom gateway traced to a vanilla default-provider variable](screenshots/lab12-fs-08-phantom-gateway-vars.png)

This is FreeSWITCH's vanilla default-provider template (`example.com`/`joeuser`/`password`), which `mod_sofia` auto-populates as a demo placeholder gateway for any profile without its own real gateways defined. Harmless, `NOREG`, no real registration attempt, no open port risk. It disappears once a real gateway is added.

#### Wiring the relay from Kamailio, and hitting the missing SDP body

With the placeholder still returning `480` on the 9xxx branch, the relay was pointed at the real trunk address and the SIP config restarted:

```bash
sudo sed -i '978s#.*#        $du = "sip:10.10.10.20:5090";\n        route(RELAY);\n        exit;#' /etc/kamailio/kamailio.cfg
sudo kamailio -c -f /etc/kamailio/kamailio.cfg
sudo systemctl restart kamailio
sudo tcpdump -i any udp port 5060 or udp port 5090 -A
```

![tcpdump running, initial capture](screenshots/lab12-fs-09-tcpdump-old-options.png)

A synthetic INVITE with no SDP body got a `480 Temporarily Unavailable`, `Reason: Q.850;cause=96;text="MANDATORY_IE_MISSING"`, proof the relay itself reaches FreeSWITCH end to end (Kamailio relayed it, `mod_sofia` computed a real response), just missing the media offer FreeSWITCH needs to proceed:

![480 Temporarily Unavailable, missing SDP body](screenshots/lab12-fs-10-480-mandatory-ie.png)

![Same exchange, continued](screenshots/lab12-fs-11-480-mandatory-ie-2.png)

Rebuilding the INVITE with a manually-counted SDP body hit a second issue, `400 Content-Length mis-match`:

![First manual SDP attempt, byte count off](screenshots/lab12-fs-12-sdp-script-attempt.png)

Fixed by having the shell compute the exact byte length with `wc -c` rather than counting by hand, and switching to proper `\r\n` line endings throughout.

#### Gotcha: ACL trust silently bypasses digest auth

With the SDP fixed, the resulting `404 Not Found` (correct, `9001` isn't a defined DID) revealed something more important: no `401`/`407` auth challenge ever fired, despite `auth-calls=true` on the profile. The cause was `apply-inbound-acl`, which was also set on the profile, pointed at a Kamailio-only allow list. That parameter **grants implicit trust to any IP matching the ACL and silently skips the digest challenge entirely for that IP**, directly undermining the "digest auth required, no open relay" goal, since the one IP that's supposed to authenticate is exactly the one that gets waved through.

Fixed by moving IP restriction to the OS firewall layer instead:

```bash
sudo iptables -A INPUT -p udp --dport 5090 -s 10.10.10.10 -j ACCEPT
sudo iptables -A INPUT -p udp --dport 5090 -j DROP
sudo netfilter-persistent save
```

![Firewall rules landed, restricting port 5090 to Kamailio's IP](screenshots/lab12-fs-14-iptables-rules.png)

and removing `apply-inbound-acl` from the profile entirely, so `auth-calls`'s digest challenge fires unconditionally, independent of source IP. This gives genuine defense in depth, network-level restriction and mandatory credentials, each enforced independently rather than one silently satisfying the other. Resending the test now produced a real challenge:

![Genuine 407 with a correct realm/nonce digest challenge](screenshots/lab12-fs-15-407-digest-challenge.png)

#### Proving the auth handshake with FreeSWITCH's own gateway

Since raw `nc` can't compute a digest response, and building `sipsak` from source was the eventual path (covered below), an earlier attempt used FreeSWITCH's own outbound gateway mechanism to test the credential path directly:

```bash
sudo sed -i '0,/<gateways>/s//<gateways>\n    <X-PRE-PROCESS cmd="include" data="internal\/*.xml"\/>/' /etc/freeswitch/sip_profiles/internal.xml

sudo mkdir -p /etc/freeswitch/sip_profiles/internal
sudo tee /etc/freeswitch/sip_profiles/internal/carrier-trunk-test.xml > /dev/null <<'EOF'
<include>
  <gateway name="carrier-trunk-test">
    <param name="username" value="kamailio-trunk"/>
    <param name="password" value="LabTrunk2026!"/>
    <param name="proxy" value="10.10.10.20:5090"/>
    <param name="register" value="false"/>
    <param name="caller-id-in-from" value="false"/>
  </gateway>
</include>
EOF
```

![internal.xml gateway include added](screenshots/lab12-fs-16-internal-gateway-include.png)

```bash
fs_cli -x "reloadxml"
fs_cli -x "sofia profile internal restart"
fs_cli -x "sofia status gateway internal::carrier-trunk-test"
```

![Gateway status confirmed UP](screenshots/lab12-fs-17-gateway-status.png)

Originating a call through this gateway timed out silently. The reason turned out to be the firewall rule itself working exactly as designed: the self-test originates from FreeSWITCH's own IP, not Kamailio's, so iptables silently dropped its own outbound packet before it ever reached `mod_sofia`. Good proof the restriction genuinely works, but it meant testing the credential path this way needed either a temporary firewall exception or a real client sending from Kamailio's actual IP.

#### Building sipsak from source

```bash
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y ncurses-devel openssl-devel autoconf automake libtool git
cd /tmp
git clone https://github.com/nils-ohlmeier/sipsak.git
cd sipsak
autoreconf -i
./configure
make
sudo make install
which sipsak
sipsak --version
```

![sipsak built and installed from source](screenshots/lab12-fs-18-sipsak-built.png)

```bash
sipsak -vv -I -s sip:9001@10.10.10.20:5090 -u kamailio-trunk -a LabTrunk2026!
```

![First authenticated attempt, 403 Forbidden](screenshots/lab12-fs-19-sipsak-403.png)

That `403` (not another `407`) meant sipsak did receive a challenge and submit credentials, but they were rejected outright, a realm mismatch rather than a wrong password.

#### Gotcha: dynamic domain breaks the realm

```bash
grep -i "domain=" /etc/freeswitch/vars.xml | head -5
```

![Domain resolves to a dynamic local IP variable](screenshots/lab12-fs-20-domain-var.png)

FreeSWITCH's default domain resolves to `$${local_ip_v4}`, a moving target depending on which interface the request appears to arrive from. Since sipsak was hitting FreeSWITCH directly at `10.10.10.20` while the directory user lived under whatever `local_ip_v4` resolved to, the realms never matched. Fixed by pinning `carrier-trunk`'s `challenge-realm` to a fixed value (`carrier-trunk.lab`, as shown in the profile above) and creating a dedicated domain file for the trunk's directory user under that same fixed realm, rather than relying on the ambiguous shared default domain:

```bash
cat /etc/freeswitch/directory/default.xml | head -20
```

![Default directory structure before the dedicated domain file](screenshots/lab12-fs-21-directory-default.png)

```bash
sudo tee /etc/freeswitch/directory/carrier-trunk.lab.xml > /dev/null <<'EOF'
<include>
  <domain name="carrier-trunk.lab">
    <groups>
      <group name="default">
        <users>
          <user id="kamailio-trunk">
            <params>
              <param name="password" value="LabTrunk2026!"/>
            </params>
            <variables>
              <variable name="user_context" value="carrier-trunk"/>
              <variable name="effective_caller_id_name" value="Kamailio Trunk"/>
              <variable name="effective_caller_id_number" value="kamailio-trunk"/>
            </variables>
          </user>
        </users>
      </group>
    </groups>
  </domain>
</include>
EOF

fs_cli -x "reloadxml"
fs_cli -x "sofia profile carrier-trunk restart"
```

![Realm fix reloaded](screenshots/lab12-fs-22-realm-fix-reload.png)

```bash
sipsak -vv -I -s sip:9001@10.10.10.20:5090 -u kamailio-trunk -a LabTrunk2026!
```

![sipsak now authenticates cleanly, 404 instead of 403](screenshots/lab12-fs-23-sipsak-success.png)

No more `403`, no more `407` retry loop. The resulting `404` is the correct outcome, authentication passed cleanly, and the call proceeded straight through to dialplan processing, which then correctly rejected `9001` as an unallocated number.

#### Automating the auth handshake on Kamailio's side

With the trunk now genuinely requiring digest auth, Kamailio needed to answer the challenge automatically for real relayed calls rather than only being testable by hand. The `uac` module turned out to already be present in the base Kamailio package, just not loaded:

```bash
grep -n "loadmodule" /etc/kamailio/kamailio.cfg
grep -n "modparam" /etc/kamailio/kamailio.cfg | head -15
```

![Existing loadmodule and modparam blocks](screenshots/lab12-fs-24-modparam-list.png)

```bash
sudo sed -i '317a loadmodule "uac.so"' /etc/kamailio/kamailio.cfg
sudo sed -i '/modparam("sanity", "autodrop", 0)/i modparam("uac", "credential", "kamailio-trunk:carrier-trunk.lab:LabTrunk2026!")' /etc/kamailio/kamailio.cfg
```

![uac credential modparam landed](screenshots/lab12-fs-25-uac-credential.png)

The first placement landed inside a `#!ifdef WITH_IPAUTH ... #!endif` block, which would only load conditionally. Checking further:

```bash
grep -n "failure_route\|route\[LABROUTE\]" /etc/kamailio/kamailio.cfg
```

![Checking for existing failure routes](screenshots/lab12-fs-26-failure-route-grep.png)

revealed that `WITH_AUTH` itself was never actually being defined anywhere in the file, just documented as an available flag in a comment block:

![WITH_AUTH only ever appears in comments, never actually defined](screenshots/lab12-fs-27-with-auth-ifdef.png)

meaning `auth.so`, `auth_db.so`, and `uac.so` had never genuinely loaded in this config at all. Rather than turn on `WITH_AUTH` (which would also activate surrounding inbound-auth logic never tested), `uac.so`'s load line was moved to the unconditional section instead:

```bash
sudo sed -i '/loadmodule "uac.so"/d' /etc/kamailio/kamailio.cfg
sudo sed -i '/loadmodule "dlgs.so"/a loadmodule "uac.so"' /etc/kamailio/kamailio.cfg
sudo kamailio -c -f /etc/kamailio/kamailio.cfg
```

![Config validates cleanly with uac loaded unconditionally](screenshots/lab12-fs-28-uac-validated.png)

A failure route calls `uac_auth()` and `t_relay()` on receiving a `407`:

```bash
grep -n 'failure_route\|route\[LABROUTE\]\|^route{' /etc/kamailio/kamailio.cfg
```

![Confirming route[LABROUTE]'s structure before adding the failure route](screenshots/lab12-fs-29-labroute-structure.png)

```bash
sed -n '1107,1130p' /etc/kamailio/kamailio.cfg
```

![Existing MANAGE_FAILURE block, which does nothing relevant here](screenshots/lab12-fs-30-manage-failure-block.png)

```bash
grep -n '^route\[PSTN\]\|^}' /etc/kamailio/kamailio.cfg | sed -n '1,20p'
```

![Confirming exactly where route[LABROUTE] ends and route[PSTN] begins](screenshots/lab12-fs-31-route-boundary.png)

```
if ($rU =~ "^9[0-9]{3}$") {
    t_on_failure("TRUNK_AUTH");
    $du = "sip:10.10.10.20:5090";
    route(RELAY);
    exit;
}
```

```
failure_route[TRUNK_AUTH] {
    if (t_check_status("407")) {
        if (!uac_auth()) {
            t_reply("500", "Trunk Auth Error");
            exit;
        }
        t_relay();
        exit;
    }
}
```

![Config validated after adding the TRUNK_AUTH failure route](screenshots/lab12-fs-32-trunk-auth-validated.png)

#### Gotcha: uac_auth() doesn't bump CSeq, causing 482 Request Merged

The first working version of the auto-retry logic hit a documented Kamailio/FreeSWITCH interaction:

![482 Request Merged instead of a clean retry](screenshots/lab12-fs-33-482-request-merged.png)

`uac_auth()` computes a correct digest response but does not increment the SIP CSeq number on the retry. FreeSWITCH's own merge-detection logic sees a second INVITE with the same Call-ID/From-tag/CSeq as one it's already processing and rejects it with `482 Request Merged`, a legitimate anti-forking safeguard, just one this specific retry pattern runs straight into. Tracing it with an xlog inside the failure route confirmed `uac_auth()` itself was succeeding and calling `t_relay()` correctly:

![xlog trace added inside the failure route](screenshots/lab12-fs-34-xlog-trace.png)

![Log confirms the 407 is matched and uac_auth is called](screenshots/lab12-fs-35-trunk-auth-log.png)

Fixed by loading Kamailio's classic `dialog` module (distinct from the newer `dlgs` module already in use elsewhere) specifically for its CSeq-tracking feature, and calling `dlg_manage()` before the relay attempt:

```bash
sudo sed -i '/loadmodule "dlgs.so"/a loadmodule "dialog.so"' /etc/kamailio/kamailio.cfg
sudo sed -i '/modparam("uac", "restore_mode", "none")/a modparam("dialog", "track_cseq_updates", 1)' /etc/kamailio/kamailio.cfg
```

![dialog module loaded and configured](screenshots/lab12-fs-36-dialog-module.png)

An intermediate attempt to restart Kamailio hit a connection refused error, traced to `uac`'s `restore_mode` defaulting to `AUTO`, which requires `rr`'s `append_fromtag`, disabled in this config:

![Connection refused after the uac module init failure](screenshots/lab12-fs-37-connection-refused.png)

Setting `restore_mode` to `none` resolved it. A second, smaller snag: `dlg_flag` (initially added alongside `track_cseq_updates`) isn't a recognized parameter in this Kamailio version, dropped once confirmed unnecessary:

![dlg_flag removed, config validates cleanly](screenshots/lab12-fs-38-dlg-flag-removed.png)

Confirmed via `tcpdump`: the original INVITE carries `CSeq: 1`, the authenticated retry correctly carries `CSeq: 2`, and FreeSWITCH accepts it cleanly.

#### Layer 1 end-to-end verification

A synthetic INVITE to a trunk number through Kamailio: relayed to FreeSWITCH, challenged with `407`, Kamailio automatically retries with a correct digest and incremented CSeq (no manual intervention), FreeSWITCH accepts the authentication and returns a real dialplan-level response (`404 Unallocated Number` for an undefined DID), proof that auth succeeded and the call genuinely reached routing logic, not just a network-level pass-through.

##### Layer 2: realistic carrier behavior

**Codec restriction.**

```bash
grep -i codec /etc/freeswitch/sip_profiles/carrier-trunk.xml
```

![Codec settings before restriction](screenshots/lab12-fs-39-codec-before.png)

`carrier-trunk`'s codec preferences were hardcoded to `PCMU,PCMA,G729` (replacing the default global codec-preference variables), with negotiation mode changed from `generous` to `greedy` so FreeSWITCH picks from its own priority list rather than accepting whatever the caller offers:

```bash
fs_cli -x "sofia profile carrier-trunk restart"
```

![Codec restriction applied and profile restarted](screenshots/lab12-fs-40-codec-applied.png)

Testing via a plain `nc` request to the trunk hit the expected `407` (raw `nc` can't answer digest challenges):

![407 challenge on the codec test, expected since nc can't authenticate](screenshots/lab12-fs-41-codec-test-407.png)

An attempt to use sipsak with a custom Opus-only SDP body via `--message-body` authenticated fine but hit the same missing-SDP `480` seen earlier, since that flag doesn't actually attach a valid SDP to the INVITE:

![sipsak authenticates but still lacks a real SDP body](screenshots/lab12-fs-42-codec-sipsak-480.png)

![Checking sipsak's help for a content-type/body flag](screenshots/lab12-fs-43-sipsak-help.png)

sipsak's invite mode turned out not to support controlling the media offer in the way needed here. The cleaner verification was to originate a call from FreeSWITCH itself, forcing a specific codec via a channel variable and watching the negotiation fail directly in the log:

```bash
fs_cli -x "originate {absolute_codec_string=opus}sofia/gateway/carrier-trunk-test/5551000 &echo"
```

![Opus-only offer rejected, INCOMPATIBLE_DESTINATION](screenshots/lab12-fs-44-codec-rejected.png)

`INCOMPATIBLE_DESTINATION` confirmed in the log as a genuine `488 Not Acceptable Here`, the codec restriction is proven enforced, not just configured. Firewall exception reverted afterward:

![Firewall confirmed back to the clean two-rule state](screenshots/lab12-fs-45-firewall-reverted.png)

**Breakout-digit DID routing.**

```bash
grep -n '^route\[LABROUTE\]\|^route\[PSTN\]' /etc/kamailio/kamailio.cfg
```

![Confirming LABROUTE's boundaries before the breakout-digit edit](screenshots/lab12-fs-46-labroute-boundaries.png)

Kamailio's original `9xxx` regex only matched 4-digit numbers, but FreeSWITCH's DIDs are realistic 7-digit numbers (`5551000`, `5559999`), a genuine design gap caught during testing. A first attempt at stripping the leading `9` used a fragile string-substitution pattern that didn't parse cleanly:

![First breakout-digit attempt, fragile substitution syntax](screenshots/lab12-fs-47-breakout-attempt1.png)

Replaced with Kamailio's core `strip(N)` function, which cleanly removes the first N characters of the Request-URI's user part:

```
if ($rU =~ "^9[0-9]{7}$") {
    strip(1);
    dlg_manage();
    t_on_failure("TRUNK_AUTH");
    $du = "sip:10.10.10.20:5090";
    route(RELAY);
    exit;
}
```

![strip(1) version, clean and validated](screenshots/lab12-fs-48-strip-function.png)

![Kamailio restarted, ready for the breakout test](screenshots/lab12-fs-49-breakout-test-setup.png)

Verified end to end: dialing `95551000` through Kamailio strips to `5551000`, authenticates automatically, and FreeSWITCH's dialplan correctly attempts the PBX bridge, which fails with `503`/`NORMAL_TEMPORARY_FAILURE` after a few seconds, because the `10.10.10.x` segment still has no route to `192.168.64.x`. This is the same segmentation-proof result as Kamailio's earlier `1xxx`/`408` test, just surfaced as a mapped `503` from FreeSWITCH's own bridge-attempt logic rather than a raw relay timeout.

**Gateway fallback / LCR.**

```bash
cat /etc/freeswitch/dialplan/carrier-trunk.xml
```

![Dialplan before the fallback leg is added](screenshots/lab12-fs-50-dialplan-before-fallback.png)

The PBX-bridging extension was changed to a sequential-fallback bridge string using `|` (pipe, tries destinations in order, unlike `,` which forks them in parallel):

```
<action application="bridge" data="sofia/carrier-trunk/1001@192.168.64.9|loopback/app=echo"/>
```

An initial edit used a comma by mistake (parallel dialing, not sequential fallback), corrected to the pipe separator and reloaded:

![Pipe separator confirmed after the correction](screenshots/lab12-fs-51-pipe-separator-fix.png)

Verified by originating a test call through the trunk: the primary PBX leg is correctly attempted and fails (segmentation gap, as above), and FreeSWITCH automatically falls over to the backup `loopback/app=echo` leg, which answers and reaches a genuine bridged, media-exchanging state with correct codec negotiation:

![Fallback leg answers and bridges successfully](screenshots/lab12-fs-52-fallback-success.png)

Real LCR/failover behavior, not just config that reads correctly.

##### Layer 3: observability

**CDR.**

```bash
cat /etc/freeswitch/autoload_configs/cdr_csv.conf.xml
cat /etc/freeswitch/autoload_configs/cdr_json.conf.xml
```

![cdr_csv exists by default, cdr_json.conf.xml doesn't yet](screenshots/lab12-fs-53-cdr-json-missing.png)

`mod_cdr_csv` was already autoloading by default. `mod_json_cdr` needed adding to the module list and a config file created from scratch:

```bash
grep -i "cdr" /etc/freeswitch/autoload_configs/modules.conf.xml
```

![Confirming which CDR modules were set to autoload](screenshots/lab12-fs-54-cdr-modules-grep.png)

```bash
sudo sed -i '/<load module="mod_cdr_csv"\/>/a\    <load module="mod_json_cdr"/>' /etc/freeswitch/autoload_configs/modules.conf.xml
fs_cli -x "reloadxml"
fs_cli -x "module_exists mod_cdr_csv"
fs_cli -x "module_exists mod_json_cdr"
```

![mod_cdr_csv already true, mod_json_cdr still false after reloadxml alone](screenshots/lab12-fs-55-cdr-module-check.png)

![Explicit load attempt failing](screenshots/lab12-fs-56-json-cdr-false.png)

The load failure traced to a naming gotcha: the config file must be named `json_cdr.conf.xml`, not `cdr_json.conf.xml` (which mirrors `cdr_csv.conf.xml`'s naming but is wrong for this specific module), confirmed by the load error `Open of json_cdr.conf failed`. Renamed, and it loaded cleanly:

```bash
sudo mv /etc/freeswitch/autoload_configs/cdr_json.conf.xml /etc/freeswitch/autoload_configs/json_cdr.conf.xml
sudo sed -i 's/name="cdr_json.conf"/name="json_cdr.conf"/' /etc/freeswitch/autoload_configs/json_cdr.conf.xml
fs_cli -x "load mod_json_cdr"
fs_cli -x "module_exists mod_json_cdr"
```

![mod_json_cdr loaded successfully after the rename](screenshots/lab12-fs-57-json-cdr-loaded.png)

Config points at local files under `/var/log/freeswitch/json_cdr/` rather than an HTTP endpoint, since no OVOC platform exists yet to receive one. Verified via a test call:

![CDR output files present after a test call](screenshots/lab12-fs-58-cdr-files-present.png)

![CSV row and full JSON record, both genuinely populated](screenshots/lab12-fs-59-cdr-content.png)

`Master.csv` gained a new row, and a full per-call `.cdr.json` file was generated with rich data, hangup causes, SIP terms, timing, codecs, and the complete caller/originator profile chain.

**ESL.**

```bash
cat /etc/freeswitch/autoload_configs/event_socket.conf.xml
```

![ESL's default config before hardening](screenshots/lab12-fs-60-esl-conf-before.png)

`mod_event_socket` was already autoloading, but its default config (`listen-ip="::"`, password `ClueCon`) left it reachable from every interface with a password every FreeSWITCH admin already knows. Locked down deliberately, matching the rest of the lab's real security posture rather than leaving it open just because nothing external needs it yet:

```bash
sudo sed -i \
  -e 's|<param name="listen-ip" value="::"/>|<param name="listen-ip" value="127.0.0.1"/>|' \
  -e 's|<param name="password" value="ClueCon"/>|<param name="password" value="LabESL2026!"/>|' \
  /etc/freeswitch/autoload_configs/event_socket.conf.xml

sudo systemctl restart freeswitch
sudo ss -tlnp | grep 8021
```

![ESL now bound to loopback only, new password confirmed](screenshots/lab12-fs-61-esl-locked-down.png)

A secondary gotcha: `fs_cli` itself looks for its connection defaults at `/etc/fs_cli.conf` (top-level, not `/etc/freeswitch/`) or `~/.fs_cli_conf`, not the location first assumed. Fixed by placing the credentials file at the correct path so plain `fs_cli` keeps working without explicit flags every time.

Verified genuinely, not just at the connection level: a live `/event plain` subscription to `CHANNEL_CREATE`/`CHANNEL_ANSWER`/`CHANNEL_HANGUP`/`CHANNEL_HANGUP_COMPLETE` was left running while a test call was originated:

![Live ESL event stream captured during a real test call](screenshots/lab12-fs-62-esl-live-events.png)

Full real-time event blocks streamed in with complete channel variables, SDP, and caller/callee profiles, capturing the entire Layer 2 fallback (PBX leg failing, `loopback/echo` taking over) live as it happened. This is exactly the mechanism a future monitoring platform would consume instead of polling CDR files after the fact.

---

#### What's proven, end to end

| Layer | Mechanism | Proof |
|---|---|---|
| 1 | Digest auth, independent of IP trust | Firewall and `auth-calls` each independently enforced; `407` leads to auto-retry with correct digest and a real dialplan response |
| 1 | Realistic DID routing | Defined DIDs bridge or dead-end correctly; undefined numbers return `404` |
| 2 | Codec restriction | Opus-only offer genuinely rejected (`488`) |
| 2 | Breakout-digit dialing | `9` plus a 7-digit DID correctly stripped and routed |
| 2 | Gateway fallback / LCR | Primary leg fails, backup leg answers and bridges with real media |
| 3 | CDR | Real structured records in CSV and JSON, both genuinely populated |
| 3 | ESL | Live event stream observed in real time during an actual call |

Layer 4 (a second live FreeSWITCH carrier for genuine LCR choice between two trunks, plus call admission control via `mod_limit`) was left as the optional stretch goal it was always scoped as. It wasn't built in this pass, Layer 2's fallback logic already demonstrates the LCR/failover pattern correctly, just within one trunk box rather than across two, which is itself a legitimate real-world carrier configuration.

---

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

With Kamailio and FreeSWITCH both proven solid in isolation, the build moves on to:

1. **Router / IPsec gateway VM.** A multi-NIC VM with one leg on the existing `192.168.64.x` network and one leg on the new `10.10.10.x` segment, replacing the "no route yet" isolation that every test above has been deliberately running into. This is the piece that unlocks a genuine end-to-end capstone call: softphone, to the SBC's client leg, to the SBC relaying into the PBX, to the PBX dialing a `9`-prefixed breakout, to the router bridging the segments, to Kamailio routing it, to FreeSWITCH's simulated PSTN trunk answering. One call, touching every VM in the lab. IPsec gets layered onto this router VM once basic routing between the segments is proven.

2. **SBC HA pair.** A second AudioCodes Mediant SBC VM is already installing, unconfigured, waiting to be paired with the first for high availability.

3. **OVOC-style monitoring platform.** A Python/GUI project modeled on AudioCodes' own OVOC, integrating SBC and PBX configuration management, syslog collection, and SNMP traps, and now with a real consumer for the CDR and ESL work just built. It will also fold in or extend an existing Python SIEM project for external log triage.

4. **Cloud-UC trunk labs.** Parallel integrations with Microsoft Teams Direct Routing and a cloud calling provider's SIP trunk, exercising the same trunk-authentication and routing patterns built here against a real hosted PBX/UCaaS platform instead of a simulated one.

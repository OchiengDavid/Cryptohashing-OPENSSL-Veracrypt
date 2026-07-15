\# Applied Cryptography Lab — Hashing, File Encryption \& TLS/PKI



A hands-on cryptography lab covering three core pillars of applied crypto: multi-layer hashing, symmetric file encryption for secure transfer, and TLS certificate deployment on a Windows web server.



> 🎓 Academic lab (Windows 11 / Windows Server 2019 VMs, Parrot Security VM).



\## Summary



| | |

|---|---|

| \*\*Scope\*\* | Hashing \& HMAC, symmetric file encryption, self-signed TLS/PKI deployment |

| \*\*Environment\*\* | Windows 11, Windows Server 2019 (IIS), Parrot Security |

| \*\*Tools\*\* | CyberChef, CryptoForge, VeraCrypt, IIS Manager, Firefox DevTools, command-line hashing utilities |

| \*\*My role\*\* | Led the Team in the step by step procedure using the tools|



\## Part 1 — Multi-Layer Hashing (CyberChef)



Built a hash chain in CyberChef by layering operations on a single input (`"My Account number is 1234567890"`):



1\. \*\*MD5\*\* → `64e2d85d0d2ee125a5de110459921992`

2\. \*\*+ SHA1 (80 rounds)\*\* on top of the MD5 output → `56c4f409cdcb9b835418220bb5d705c5368e6efe`

3\. \*\*+ HMAC-MD5\*\* (hex key) on top of that → `ed4659f14f10d6ba7fca609d7fc41065`



This demonstrates how hashing pipelines are constructed and how each layer transforms the previous output — useful for understanding both legitimate use cases (key derivation chains) and why "double hashing" isn't a substitute for a purpose-built KDF like PBKDF2/bcrypt/Argon2.



\## Part 2 — Symmetric File Encryption for Secure Transfer



Simulated secure file exchange between two machines on a network:



\- Encrypted a text file with \*\*CryptoForge\*\* using a passphrase on a Windows 11 client.

\- Accessed the same file from a \*\*shared network folder\*\* on a Windows Server 2019 VM and decrypted it using the matching passphrase, confirming the round-trip.

\- Repeated the exercise with \*\*VeraCrypt\*\*, creating an encrypted volume container (`MyVolumeB`), mounting it to write/read a test file, then dismounting it and confirming the volume was inaccessible (drive letter disappeared from "This PC") without the correct password.



This covers the practical difference between \*\*file-level encryption\*\* (CryptoForge — encrypt/decrypt individual files) and \*\*volume/container-level encryption\*\* (VeraCrypt — mount an encrypted container as a virtual disk).



\## Part 3 — TLS/PKI: Self-Signed Certificates on IIS



Deployed HTTPS on a Windows Server 2019 IIS site end-to-end:



1\. Confirmed the expected failure mode — browsing the site over HTTPS \*\*before\*\* a certificate existed triggered a browser security warning.

2\. Opened \*\*IIS Manager → Server Certificates\*\* and generated a \*\*self-signed certificate\*\*.

3\. Added an \*\*HTTPS binding on port 443\*\* to the site, bound to the server's IP and selected the new certificate.

4\. Verified the deployment by inspecting the live certificate in-browser: Subject/Issuer (self-signed, so both = the server), validity window, SHA-256/SHA-1 fingerprints, and signature algorithm (\*\*SHA-256 with RSA\*\*).

5\. Downloaded the certificate chain in \*\*PEM format\*\* for review.



This walks through the same mechanics as configuring TLS for any web service or API endpoint — certificate generation, binding, and validation — just using a self-signed cert instead of one from a trusted CA (which is why the browser still flags it as untrusted, correctly).



\## Part 4 — Command-Line Cryptography



Reproduced the hashing/encoding concepts from Part 1 directly at the shell, without a GUI tool:



```bash

echo -n 'My Account number is 02345689158' | md5sum

echo -n 'My Account number is 02345689158' | md5sum | cut -d' ' -f1 | tr -d '\\n' | sha1sum

```



Also tested:

\- \*\*CRC32\*\* hashing of a locally created file

\- \*\*Base64\*\* encode/decode round-trip (`echo 'Hello World' | base64` → decode back to confirm integrity)

\- Confirmed `sudo su <nonexistent-user>` correctly fails — a quick sanity check on Linux user/privilege handling alongside the crypto exercises



\## Skills Demonstrated



Cryptographic hashing (MD5, SHA1, HMAC) · hash chaining/pipelines · symmetric file \& volume encryption (CryptoForge, VeraCrypt) · TLS/PKI fundamentals · self-signed certificate generation and IIS HTTPS binding · certificate inspection (fingerprints, signature algorithms, PEM export) · command-line cryptographic tooling (`md5sum`, `sha1sum`, `crc32`, `base64`)



\---

\*Report by Group B — Information Security \& Forensics coursework. This writeup is my own summary of a group lab exercise; see attribution note above for my specific contribution.\*




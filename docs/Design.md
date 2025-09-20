# VaultWrite Design

## What is it?
VaultWrite is a Rust-based implementation of Network Bound Disk Encryption with LUKS.
It consists of a client, server, and configuration tools.

## Open Design Question

**What is the full scope of my implementation here?**

I specifically want to decide if I am integrating with existing services/standards, or building my own piecemeal.
Specifically, Parsec and SPIFFE/SPIRE has caught my eye for the general use case.
It's pretty heavy duty in that it requires a service daemon that you make requests over a Unix socket, and is more designed for long-running systems than the early boot environment.
However, Parsec/SPIFFE do handle a lot of the grunt work as far as communicating with a TPM/HSM, registration of clients, mutual authentication, automation of certificate distribution.
It might make more sense to make a Parsec client and tools required to configure it, add it into the initramfs, and integrate the SPIFFE SVID with Parsec API calls to decrypt the LUKS token from TPM/HSM.
I.E. I'm gluing a TPM API abstraction layer to a distributed identity service for software services, and integrating all of that into LUKS decryption on boot.

I need to give this some more thought.
It would mean needing to avoid rolling my own crypto protocol and support for enterprise standards from the get-go.
On the other hand, I don't yet have a clear picture if this would even work as I envision or if there's a serious issue with the initramfs environment that would prevent this.

## Key Requirements

### LUKS Key/Token is never available in the clear from userspace
This is handled by TPM/HSM offload and envelope encryption of keys.

### Central revocation of decryption potential
Best practice would be to still have a high entropy password/passphrase as a break-glass option.
As far as the network integrations are concerned though, all control should be handled by the remote server.

It should not be possible for the client to use previous decryption results or network packets to self-decrypt and cut-out the server component.
This obviously isn't fully possible in the presence of root privileges which can simply command the TPM/HSM directly.
Rather, a non-administrative user shouldn't be able to replay the messages to decrypt the device.

### Post-Quantum Where Possible
This is mainly limited by TPM/HSM support which does not yet exist.
At the very least, hybrid PQC ciphersuites should be used where support does exist (e.g. TLS).

### Mutual Authentication
The server should have cryptographic proof of the client's identity requesting decryption.
The client should have cryptographic proof that the server it is communicating with is the configured one.

### Proper Standards Where Possible
Rather than doing ad-hoc key distribution, rely on existing standards such as X.509 Certificates and mTLS.

### Ease of Use
It should be possible to configure and deploy VaultWire to a system with limited (ideally zero) human interaction.
Where possible, prefer auto-detection and sane defaults over explicit configuration.

For example, when integrating with initramfs tools, check for systemd/mkinitcpio/dracut rather than requiring the user to specify.

## Cryptographic Principles

The roles of Client and Server will be denoted as C and S respectively.
Client refers to the device attempting LUKS decryption of its disks.
Server refers to the remote service accessible over the network that provides information required for the Client to successfully complete LUKS decryption.

The client will generate and store the following key information:
- Signing Key (Cskpub, Cskpriv)
    - Cskpub will be encoded as an X.509 Client Certificate
- Encryption Key (Cekpub, Cekpriv)

The server will generate and store the following key information:
- Signing Key (Sskpub, Sskpriv)
    - Sskpub will be encoded as an X.509 Server Certificate
- Encryption Key (Sekpub, Sekpriv)







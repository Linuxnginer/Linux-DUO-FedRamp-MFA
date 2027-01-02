# Linux – Duo Federal FedRamp SSH MFA Set Up

## Overview

This repository documents the installation and configuration of Cisco Duo Unix for multi-factor authentication (MFA) on Linux systems using Pluggable Authentication Modules (PAM). It is intended particularly for Linux systems in regulated environments.

The project uses Ubuntu Linux as the reference distribution for all installation, configuration, and implementation examples.

### Why Ubuntu?

Ubuntu provides Pro version with the Ubuntu Security Guide (USG) and FIPS‑certified crypto modules is the recommended path to meet DISA STIG, CMMC II and FIPS 140/140‑3 requirements in regulated environments

<img width="1708" height="1212" alt="image" src="https://github.com/user-attachments/assets/264dd57e-735d-466c-9ecb-8b7aba6b4df1" />

Although the commands in this repository are written for Ubuntu, the underlying implementation concepts apply to most Linux distributions, including:

- Ubuntu
    
- Debian
    
- Red Hat Enterprise Linux (RHEL)
    
- Rocky Linux




The goal is not to create a separate implementation for every Linux distribution. Instead, this project demonstrates the core Linux authentication concepts using Ubuntu as the starting point.

Once you understand how Linux package management, PAM, shared libraries, and systemd services work on one distribution, adapting the implementation to another becomes much easier.

The primary differences between distributions are generally:

- Package managers (APT, DNF, YUM).
    
- Package and dependency names.
    
- PAM configuration locations and structure.
    
- Shared library and PAM module locations.
    
- SSH service names and configuration defaults.
    

**The underlying Duo Unix integration remains fundamentally the same.**

## Repository Structure

```
Linux-Duo-SSH-MFA/
│
├── README.md
│
└── DUO-SSH-PAM-SETUP.md
```

|File|Description|
|---|---|
|`README.md`|Project overview, objectives, architecture, and documentation.|
|`DUO-SSH-PAM-SETUP.md`|Ubuntu-based installation, compilation, Duo configuration, PAM integration, SSH configuration, and testing.|

## Implementation Overview

The implementation follows these stages:

1. Install the required development dependencies.
    
3. Acquire DUO API (DUO Federal admin access needed)
    
4. Configure Duo integration credentials.
    
5. Integrate `pam_duo.so` into the SSH PAM authentication stack.
    
6. Configure OpenSSH to support Duo MFA.
    
7. Test successful and unsuccessful authentication.
    
8. Maintain configuration backups and recovery procedures.
    

## Authentication Architecture

```
             SSH Client
                 |
                 v
          OpenSSH Server
                 |
                 v
           PAM Framework
                 |
                 v
             pam_duo.so
                 |
                 v
              Duo API
                 |
                 v
         Duo MFA Verification
                 |
            +----+----+
            |         |
         Success    Failure
            |         |
            v         v
        SSH Access   Access
         Granted     Denied
```

## Linux Distribution Compatibility

This project uses Ubuntu commands for its examples, but the knowledge gained is transferable to other Linux distributions.

For example:

|Task|Ubuntu|RHEL / Rocky|
|---|---|---|
|Package management|APT|DNF|
|PAM development package|libpam0g-dev|pam-devel|
|OpenSSL development|libssl-dev|openssl-devel|
|SSH service|ssh|sshd|
|SSH PAM configuration|`/etc/pam.d/sshd`|`/etc/pam.d/sshd`|
|SSH daemon configuration|`/etc/ssh/sshd_config`|`/etc/ssh/sshd_config`|

The exact configuration and module paths should always be verified on the target distribution.

## Security Considerations

- Back up existing PAM and SSH configurations before making changes.
    
- Maintain an active administrative session during implementation.
    
- Protect Duo integration credentials.
    
- Verify the installed PAM module path.
    
- Configure Duo failure behavior appropriately.
    
- Use `failmode = secure` when authentication must fail closed if Duo is unavailable.
    
- Test authentication before deploying changes to production.
    

**Project scope:** SSH authentication only. Desktop login, GDM, console authentication, and `sudo` MFA are outside the scope of this implementation.

## Official Documentation

- [Cisco Duo Unix Documentation](https://duo.com/docs/duounix)
    
- [Duo Unix GitHub Repository](https://github.com/duosecurity/duo_unix)
    
- [Cisco Duo Unix FAQ](https://duo.com/docs/duounix-faq)
    

## Disclaimer

This is an independent Linux security implementation project intended for educational, laboratory, and enterprise infrastructure deployment purposes.

Ubuntu is used as the reference implementation, but the Linux authentication concepts and Duo integration principles are transferable to other distributions with the appropriate command and configuration adjustments.

# Cisco Duo Unix – Linux MFA Setup

## 1. Overview

This guide explains how to install and configure Cisco Duo Unix on Ubuntu Linux to enforce Multi-Factor Authentication (MFA) for SSH access.

The implementation uses:

- **Duo Unix:** Cisco Duo authentication integration.
    
- **PAM:** Linux authentication framework.
    
- **OpenSSH:** Secure remote access.
    
- **pam_duo.so:** Duo PAM authentication module.
    

Ubuntu is used throughout this guide. The same underlying implementation applies to RHEL, Rocky Linux, AlmaLinux, Debian, and other supported Linux distributions. Adjust package installation commands, service names, and configuration paths according to the target distribution.

### Authentication workflow

```
SSH Client
    |
    v
OpenSSH Authentication
    |
    v
SSH Public Key
    |
    v
PAM Authentication
    |
    v
pam_duo.so
    |
    v
Cisco Duo API
    |
    v
Duo MFA Verification
    |
    +------ Success ------> SSH Access Granted
    |
    +------ Failure ------> Access Denied
```

**Authentication policy:** This implementation requires SSH public-key authentication followed by Duo MFA. It does not use SSH password authentication.

---

## 2. Prerequisites

Before starting, ensure the following requirements are met:

- Ubuntu Linux server.
    
- Root or sudo administrative privileges.
    
- OpenSSH server installed and operational.
    
- Network connectivity to Cisco Duo.
    
- Duo Unix integration created in the Duo Admin Panel.
    
- SSH public/private key authentication configured.
    
- An administrative recovery method available.
    

### Duo integration credentials

From the Duo Admin Panel, obtain:

|Credential|Description|
|---|---|
|Integration Key|Identifies the Duo application.|
|Secret Key|Authenticates the Linux server to Duo.|
|API Hostname|Identifies the Duo API endpoint.|

These credentials will be configured in `/etc/duo/pam_duo.conf`.

Ensure outbound TCP port 443 is permitted to the Duo service.

---

## 3. Install Dependencies

Install the development libraries and compilation tools required to build Duo Unix.

Update Ubuntu package repositories:

```
sudo apt-get update
```

Install dependencies:

```
sudo apt-get install -y autoconf automake libtool libpam0g-dev libssl-dev make gcc git
```

These packages provide:

|Package|Purpose|
|---|---|
|autoconf|Generates configuration scripts.|
|automake|Build system generation.|
|libtool|Library compilation support.|
|libpam0g-dev|PAM development headers.|
|libssl-dev|OpenSSL development libraries.|
|make|Compiles the source code.|
|gcc|C compiler.|
|git|Downloads the source repository.|

---

## 4. Download Duo Unix

Clone the official Cisco Duo Unix repository:

```
git clone https://github.com/duosecurity/duo_unix.git
```

Enter the repository directory:

```
cd duo_unix/
```

The source code is maintained by Cisco Duo:

[https://github.com/duosecurity/duo_unix](https://github.com/duosecurity/duo_unix)

---

## 5. Compile and Install Duo Unix

Initialize the build environment:

```
./bootstrap
```

Configure the build with PAM support:

```
./configure --with-pam --prefix=/usr
```

Compile the source code:

```
make
```

Install Duo Unix:

```
sudo make install
```

This installs the Duo Unix components, including the PAM module.

### Verify the PAM module

Locate the installed module:

```
sudo find /lib /usr/lib -name pam_duo.so 2>/dev/null
```

On Ubuntu, a common location is:

```
/lib/x86_64-linux-gnu/security/pam_duo.so
```

The exact location depends on the architecture and installation.

The PAM configuration examples below use `pam_duo.so`, assuming the module is installed in a standard PAM module search path.

---

## 6. Configure Duo Authentication

Create the Duo configuration directory if necessary:

```
sudo mkdir -p /etc/duo
```

Open the PAM configuration:

```
sudo vim /etc/duo/pam_duo.conf
```

Add the following configuration:

```
[duo]

ikey = YOUR_INTEGRATION_KEY
skey = YOUR_SECRET_KEY
host = YOUR_API_HOSTNAME

failmode = secure
```

Replace the placeholders with the actual credentials from the Duo Admin Panel.

### Configuration explanation

|Setting|Purpose|
|---|---|
|ikey|Duo Integration Key.|
|skey|Duo Secret Key.|
|host|Duo API hostname.|
|failmode|Defines authentication behavior when Duo cannot be contacted.|

### Fail mode

Duo Unix supports two failure behaviors:

- `safe`: Allows authentication to continue when Duo is unavailable.
    
- `secure`: Denies authentication when Duo cannot be contacted.
    

For enforced MFA, use:

```
failmode = secure
```

This prevents authentication from silently bypassing Duo when the service is unavailable.

Restrict configuration permissions:

```
sudo chown root:root /etc/duo/pam_duo.conf
sudo chmod 600 /etc/duo/pam_duo.conf
```

**Security:** Never upload `pam_duo.conf` or actual Duo credentials to GitHub.

---

## 7. Backup Existing SSH PAM Configuration

Before modifying PAM, create a backup.

```
sudo cp -a /etc/pam.d/sshd /etc/pam.d/sshd.bak
```

Back up the OpenSSH configuration:

```
sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

Verify backups:

```
ls -l /etc/pam.d/sshd.bak
ls -l /etc/ssh/sshd_config.bak
```

Keep an existing administrator session open throughout the configuration process.

---

## 8. Configure PAM for SSH

Open the SSH PAM configuration:

```
sudo vim /etc/pam.d/sshd
```

For this public-key-plus-Duo implementation, configure the authentication section as follows:

```
#%PAM-1.0

# Duo MFA authentication
auth    [success=1 default=ignore] pam_duo.so
auth    requisite                  pam_deny.so
auth    required                   pam_permit.so
```

### Important: Ubuntu PAM configuration

The default Ubuntu SSH PAM configuration commonly contains:

```
@include common-auth
```

For the public-key-plus-Duo configuration in this guide, comment out that authentication include:

```
#@include common-auth
```

The remaining account, password, and session configuration should be preserved.

For example, retain the existing rules for:

```
@include common-account
@include common-session
@include common-password
```

Do not replace the entire PAM file unnecessarily.

### Understanding the Duo PAM rules

|PAM directive|Function|
|---|---|
|pam_duo.so|Initiates Duo authentication.|
|success=1|Skips the next PAM rule when Duo succeeds.|
|default=ignore|Does not independently grant access on a failed result.|
|pam_deny.so|Denies authentication when the Duo rule fails.|
|pam_permit.so|Completes the successful authentication path.|

The authentication stack ensures that Duo verification is required.

**Note:** This is a public-key-plus-Duo configuration. Password-based SSH authentication requires a different PAM and OpenSSH authentication design.

---

## 9. Configure OpenSSH

Open the SSH daemon configuration:

```
sudo vim /etc/ssh/sshd_config
```

Configure the following directives:

```
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication yes
UsePAM yes
UseDNS no

AuthenticationMethods publickey,keyboard-interactive
```

### Configuration explanation

|Setting|Purpose|
|---|---|
|PubkeyAuthentication yes|Enables SSH public-key authentication.|
|PasswordAuthentication no|Disables SSH password authentication.|
|KbdInteractiveAuthentication yes|Enables PAM keyboard-interactive authentication.|
|UsePAM yes|Enables PAM integration.|
|UseDNS no|Uses the connecting client's IP rather than reverse DNS resolution for PAM Duo.|
|AuthenticationMethods|Requires both public-key and keyboard-interactive authentication.|

Check the effective configuration, including any SSH configuration files under `/etc/ssh/sshd_config.d/`:

```
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|usepam|usedns|authenticationmethods) '
```

Make sure conflicting settings in included configuration files do not override the intended policy.

---

## 10. Validate and Restart SSH

Before restarting SSH, validate the configuration:

```
sudo sshd -t
```

If the command returns no errors, the SSH configuration syntax is valid.

Restart the SSH service:

```
sudo systemctl restart ssh
```

Verify the service:

```
sudo systemctl status ssh --no-pager
```

**Important:** Do not close your existing administrative SSH session until a second SSH connection has successfully completed Duo authentication.

---

## 11. Test Duo Authentication

From another workstation or terminal, initiate an SSH connection:

```
ssh username@SERVER_IP
```

Or specify a private key:

```
ssh -i ~/.ssh/id_rsa username@SERVER_IP
```

Expected behavior:

1. SSH authenticates the user's public key.
    
2. OpenSSH invokes PAM keyboard-interactive authentication.
    
3. PAM loads `pam_duo.so`.
    
4. Duo initiates the configured authentication request.
    
5. The user approves the Duo authentication request.
    
6. SSH grants access.
    

### Expected results

|Test|Expected result|
|---|---|
|Valid SSH key + approved Duo MFA|Access granted.|
|Invalid SSH key|Access denied.|
|Valid SSH key + denied Duo MFA|Access denied.|
|Valid SSH key + unavailable Duo service, secure mode|Access denied.|

---

## 12. Optional: Test the login_duo Utility

Duo Unix also provides a separate utility called `login_duo`.

This utility is different from the PAM module:

- `pam_duo.so` integrates Duo into PAM authentication.
    
- `login_duo` provides a separate command-line authentication wrapper.
    

The PAM integration is the component used by the SSH configuration in this guide.

### Configure login_duo

If you want to test the separate utility, open:

```
sudo vim /etc/duo/login_duo.conf
```

Configure its required Duo integration settings according to the installed Duo Unix version.

The `login_duo` configuration is separate from `/etc/duo/pam_duo.conf`.

### Run the authentication test

The original lab test command is:

```
login_duo techheights 'echo "Hello World"'
```

This attempts to execute the supplied command through the `login_duo` authentication wrapper.

The username `techheights` is an example and should be replaced with an appropriate local account.

Check the installed utility's help output if its command-line syntax differs:

```
login_duo -h
```

**Important:** A successful `login_duo` test does not verify the SSH PAM integration. Always perform the separate SSH login test in Section 11.

---

## 13. Troubleshooting

### Check SSH service

```
sudo systemctl status ssh
```

### Check SSH logs

```
sudo journalctl -u ssh -n 100 --no-pager
```

### Check authentication logs

```
sudo tail -n 100 /var/log/auth.log
```

### Check Duo module installation

```
sudo find /lib /usr/lib -name pam_duo.so 2>/dev/null
```

### Check Duo configuration permissions

```
sudo ls -l /etc/duo/pam_duo.conf
```

Expected permissions:

```
-rw------- 1 root root
```

### Check network connectivity

Verify that the server can reach the Duo API hostname:

```
curl -Iv https://YOUR_API_HOSTNAME
```

Replace the hostname with the actual Duo API hostname.

The server must be able to establish outbound HTTPS connectivity.

---

## 14. Rollback and Recovery

If SSH authentication fails after implementing Duo, use the existing administrative session or console access.

Restore the original PAM configuration:

```
sudo cp -a /etc/pam.d/sshd.bak /etc/pam.d/sshd
```

Restore the original SSH daemon configuration:

```
sudo cp -a /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
```

Validate SSH:

```
sudo sshd -t
```

Restart the SSH service:

```
sudo systemctl restart ssh
```

Verify:

```
sudo systemctl status ssh --no-pager
```

Test SSH access before closing the recovery session.

---

## 15. Adapting the Setup to Other Linux Distributions

Although this guide uses Ubuntu, the Duo Unix implementation is not limited to Ubuntu.

The same source code, Duo integration credentials, PAM module, and SSH authentication concepts apply to other supported Linux distributions.

When adapting this guide to RHEL, Rocky Linux, AlmaLinux, or Fedora, adjust the following:

|Component|Ubuntu|RHEL / Rocky / AlmaLinux|
|---|---|---|
|Package manager|apt|dnf|
|PAM development package|libpam0g-dev|pam-devel|
|OpenSSL development|libssl-dev|openssl-devel|
|SSH service|ssh|sshd|
|SSH PAM file|/etc/pam.d/sshd|/etc/pam.d/sshd|
|SSH configuration|/etc/ssh/sshd_config|/etc/ssh/sshd_config|
|PAM module path|Multiarch security directory|Commonly /lib64/security|

Additional considerations for RHEL-family systems:

- Review SELinux policies and Duo's documented SELinux module requirements.
    
- Check whether `/etc/ssh/sshd_config.d/` contains distribution-specific overrides.
    
- Preserve the distribution's existing PAM account and session rules.
    
- Do not blindly copy Ubuntu PAM configuration into RHEL.
    

The important concept is understanding how the Linux distribution handles package installation, PAM authentication, shared libraries, and system services.

Once the Ubuntu implementation is understood, adapting the process to another Linux distribution becomes much easier.

---

## 16. Final Verification Checklist

- Build dependencies installed.
    
- Duo Unix source downloaded.
    
- Duo Unix successfully compiled.
    
- Duo PAM module installed.
    
- PAM module location verified.
    
- Duo integration credentials configured.
    
- Duo configuration permissions restricted.
    
- SSH PAM configuration backed up.
    
- SSH daemon configuration backed up.
    
- PAM authentication stack configured.
    
- OpenSSH authentication settings configured.
    
- SSH configuration validated.
    
- SSH service restarted successfully.
    
- Successful Duo MFA authentication tested.
    
- Failed Duo authentication tested.
    
- Recovery procedure verified.
    

---

## Official References

- [Cisco Duo Unix Documentation](https://duo.com/docs/duounix)
    
- [Cisco Duo Unix GitHub Repository](https://github.com/duosecurity/duo_unix)
    
- [Cisco Duo Unix FAQ](https://duo.com/docs/duounix-faq)
    
- [Cisco Duo SSH Authentication Guidance](https://help.duo.com/s/article/2231?language=en_US)
    

## Disclaimer

This is an independent Linux security implementation project intended for educational, laboratory, and enterprise infrastructure deployment purposes.

Always validate PAM and SSH changes in a test environment before deploying them to production systems.

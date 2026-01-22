# Security Audit Report

**Date:** 2024-05-22
**Target:** Guacamole Install Script Repository
**Auditor:** Jules

## Executive Summary

A comprehensive security audit was performed on the shell scripts within this repository. The scripts are designed to automate the installation and configuration of an Apache Guacamole instance, including Nginx, MySQL/MariaDB, and various extensions.

**Overall Risk Level: High**

The primary risks identified are:
1.  **Unverified Downloads (High Risk):** The scripts consistently download binaries and scripts over HTTP or HTTPS without verifying cryptographic signatures or checksums. This makes the installation vulnerable to Man-in-the-Middle (MITM) attacks and compromised upstream servers.
2.  **Hardcoded & Weak Credentials (Medium Risk):** Several scripts use hardcoded weak passwords (`1234`, `changeit`, `test`) for certificate stores and database setups, or expose passwords in process lists via command-line arguments.
3.  **Insecure Execution (Medium Risk):** Piping downloaded content directly to `bash` occurs in at least one instance.
4.  **Implicit Trust (Medium Risk):** The setup script implicitly trusts a specific GitHub repository (`itiligent/Guacamole-Install`) and downloads/executes further scripts from it.

No malicious obfuscation, backdoors, or intentional data exfiltration logic were found. The scripts appear to be bona fide setup tools, but they lack enterprise-grade security controls regarding supply chain integrity.

---

## Findings by File

### 1. `1-setup.sh`

*   **External Network Calls:**
    *   `wget https://raw.githubusercontent.com/itiligent/Guacamole-Install/main/...` (Multiple calls to download other scripts).
    *   `http://apache.org/dyn/closer.cgi...` (HTTP download link generation).
    *   `https://dev.mysql.com/...` (MySQL connector).
    *   `https://downloads.mariadb.com/...` (MariaDB repo setup).
    *   `deb http://deb.debian.org/...` (APT repository).
    *   `deb http://archive.ubuntu.com/...` (APT repository).
*   **Red Flags:**
    *   **Malicious Downloads / Supply Chain Risk:** The script downloads and executes other scripts from the `itiligent` GitHub repository. If this repository is compromised, the entire install process is compromised.
    *   **Data Exfiltration:** None found.
    *   **Credential Handling:**
        *   Prompts for `MYSQL_ROOT_PWD` and `GUAC_PWD` using `read -s`.
        *   Exports these passwords as environment variables (`export MYSQL_ROOT_PWD`). This makes them visible to any child processes and potentially to other users on the system via `ps eww` (though less likely in a sudo context, it's still poor practice).
*   **Proposed Fixes:**
    *   Pin the GitHub downloads to a specific commit hash instead of `main` branch to ensure integrity.
    *   Ideally, bundle all scripts in the repo rather than downloading them dynamically.
    *   Use HTTPS for all downloads (Apache links).

### 2. `2-install-guacamole.sh`

*   **External Network Calls:**
    *   `curl -LsS -O ${MARIADB_SOURCE_LINK}` (MariaDB repo setup).
    *   `wget ... http://apache.org/...` (Guacamole source/binaries - HTTP).
    *   `wget ... https://dev.mysql.com/...` (MySQL connector).
*   **Red Flags:**
    *   **Malicious Downloads:**
        *   Downloads Guacamole artifacts over **HTTP** (`http://apache.org`). This is susceptible to MITM.
        *   **No Checksum/Signature Verification:** The script does not verify the GPG signature or SHA checksum of the downloaded `.tar.gz` or `.war` files.
    *   **Insecure Execution:**
        *   `bash mariadb_repo_setup ...`: Executes the downloaded MariaDB setup script immediately. The download is piped to `bash` in `install-mysql-backend-only.sh` (see below), but here it runs the file.
    *   **Credential Handling:**
        *   `debconf-set-selections ... password ${MYSQL_ROOT_PWD}`: Passes password on CLI (safe if built-in, but visible if traced).
        *   `expect` script sends `MYSQL_ROOT_PWD` in cleartext.
        *   Creates `/etc/guacamole/guacamole.properties` with plain text passwords. (Standard for Guacamole, but permissions must be strictly `600`).
*   **Proposed Fixes:**
    *   Change Apache download links to `https://`.
    *   Implement GPG signature verification for all Apache downloads.
    *   Verify SHA256 checksums for MySQL/MariaDB downloads.

### 3. `3-install-nginx.sh`

*   **External Network Calls:**
    *   `apt-get install nginx`
*   **Red Flags:** None.
*   **Security Note:** Modifies `ufw` to deny incoming traffic by default, which is good practice.

### 4. `4a-install-tls-self-signed-nginx.sh`

*   **External Network Calls:** None.
*   **Red Flags:**
    *   **Credential Handling:**
        *   `openssl pkcs12 ... -password pass:1234`: **Hardcoded Weak Password.** The script exports the private key to a `.pfx` file protected by the password `1234`. This file is then owned by the sudo user. If this file is intercepted, the private key is easily compromised.
*   **Proposed Fixes:**
    *   Prompt the user for a strong export password instead of hardcoding `1234`.

### 5. `4b-install-tls-letsencrypt-nginx.sh`

*   **External Network Calls:**
    *   `certbot ...` (Connects to Let's Encrypt servers).
*   **Red Flags:** None.
*   **Security Note:** Adds a cron job for auto-renewal.

### 6. `upgrade-guacamole.sh`

*   **External Network Calls:**
    *   `wget ... http://apache.org/...` (HTTP).
    *   `wget ... https://dev.mysql.com/...`.
*   **Red Flags:**
    *   **Malicious Downloads:**
        *   Downloads Guacamole artifacts over **HTTP** without verification.
    *   **Credential Handling:**
        *   Uses `MYSQL_ROOT_PWD` and `GUAC_PWD` from variables or defaults.
*   **Proposed Fixes:**
    *   Use HTTPS and Verify Signatures.

### 7. `guac-enterprise-build/install-mysql-backend-only.sh`

*   **External Network Calls:**
    *   `curl ... | bash`: `curl -LsS -O .../mariadb_repo_setup` followed by `bash mariadb_repo_setup`.
*   **Red Flags:**
    *   **Insecure Execution:** Piping (or effectively piping) remote content to shell.
    *   **Credential Handling:**
        *   Hardcoded defaults: `GUAC_PWD="test"`, `MYSQL_ROOT_PWD="test"`. If the user doesn't edit the script variables, these weak passwords are used.
*   **Proposed Fixes:**
    *   Remove hardcoded passwords; force user input.

### 8. `guac-management/refresh-tls-self-signed.sh`

*   **Red Flags:**
    *   **Credential Handling:** Same as `4a`, uses hardcoded `1234` for PFX export.

### 9. `guac-optional-features/add-tls-guac-daemon.sh`

*   **Red Flags:**
    *   **Credential Handling:**
        *   `keytool ... -storepass changeit`: **Hardcoded Weak Password.** Uses the default Java keystore password `changeit`. While common for local keystores, it is weak.
*   **Proposed Fixes:**
    *   Generate a random password for the keystore or prompt the user.

### 10. `guac-optional-features/` (Various Scripts)

*   `add-auth-duo.sh`, `add-auth-ldap.sh`, etc.
*   **Red Flags:**
    *   All download extensions from `http://apache.org` without verification.
*   **Proposed Fixes:**
    *   Use HTTPS and verify signatures.

---

## Summary of Recommendations

1.  **Enforce HTTPS:** Update all `http://apache.org` URLs to `https://downloads.apache.org` or `https://archive.apache.org`.
2.  **Verify Integrity:** Add a verification step (GPG or SHA256) for every file downloaded. Do not execute or install files that haven't been verified.
3.  **Remove Hardcoded Secrets:**
    *   Remove `pass:1234` from OpenSSL commands. Prompt the user.
    *   Remove `pass:changeit` from Keytool commands.
    *   Remove default `test` passwords in the enterprise build scripts.
4.  **Secure Execution:** Avoid piping downloads to bash. Download, verify, then execute.
5.  **Repo Pinning:** If the script must download other scripts from GitHub, reference a specific commit hash (e.g., `raw.githubusercontent.com/.../commit-hash/...`) to prevent supply chain attacks via the `main` branch.

## Conclusion

The scripts are functional and appear to be written with good intent (configuring firewalls, creating restricted users). However, they lack the security rigour required for a high-security corporate environment due to the lack of download verification and the use of weak default passwords.

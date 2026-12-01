# Security Policy

## Supported Versions

Security fixes and advisories are actively maintained for the current production release line of **RustStor** and its official open-source integrations (`cinder-driver`, `kvm-integration`, `deploy`, `fio-engine`):

| Version | Supported |
| :--- | :---: |
| `v1.2.x` (Latest) | :white_check_mark: |
| `< v1.2.0` | :x: |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

To report a security issue privately, email:

- **Primary:** `security@ruststor.com`
- **Fallback:** `contact@ruststor.com`

Please include as much of the following detail as possible to help us reproduce and remediate quickly:

- Affected repository, component, or protocol (e.g., `cinder-driver`, `kvm-integration`, `fio-engine`, NVMe-oF, RDMA/QUIC, encryption/RBAC)
- Version / commit hash and environment details (Linux kernel, OpenStack/QEMU/Libvirt version)
- Step-by-step reproduction instructions or proof-of-concept
- Estimated impact (e.g., privilege escalation, authentication bypass, data corruption, DoS)

## Response Timeline

- **Acknowledgment:** Within **48 hours** of receipt
- **Triage & Assessment:** Within **5 business days**
- **Remediation & Disclosure:** Coordinated disclosure once a fix or mitigation is available, with credit to the reporter if desired

Thank you for helping keep RustStor and its cloud-storage ecosystem secure.

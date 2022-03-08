# Development requirements

This page lists the the user roles and requirements that we are aiming to meet. they have been transcribed from internal docs in order to provide better visibility and ease development engagement. If something is not clear, please refer to the original requirements document, as it may contain additional detail.

- [System User Roles](System-User-Roles)
- [General Requirements](General-Requirements)
- [Functional Requirements](Functional-Requirements)
- [Non-functional Requirements](wiki/non-functional-requirements)



### [Non-Functional Requirements](non-functional-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| RNF01 | System shall be as fault-tolerant as feasible. Main components of the system shall be deployed with a redundancy strategy spanning multiple physical nodes in order to avoid single points of failure. This needs to be planned according to the hardware made available for the project execution.
| RNF02 | System shall be implemented in a way to maximize availability. Availability target shall be of 24 * 365 hours – this project does not include an SLA contract though, so this is to be met on a best effort basis, according to the negotiated contract.
| RNF03 | Portal must load as quickly as possible. Target shall be to get a maximum page load time of 5 seconds on a standard laptop with a 10Mbps Internet connection.
| RNF04 | Portal shall be compatible with major web browsers released since 2019 – this includes desktop and mobile browsers.
| RNF05 | System must implement standard security measures in order to prevent malicious attacks. At the very least, it shall implement the following: a) Encrypt web traffic with Transport Layer Security (TLS); b) Will not expose databases, message queues and other internal services to the public Internet; c) Assign access controls to the system infrastructure according with the principle of least privilege, i.e. to not provide more privileges than absolutely necessary
| RNF06 | System must implement an automated backup strategy in order to prevent data loss. Moreover, backups shall be stored on a physically separated location.
| RNF07 | System recovery from a previous backup shall be implemented in a way to minimize downtime.
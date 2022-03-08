## Overall Implementation status

- Implemented fully (:green_circle:):  3/7
- Implemented partially (:yellow_circle:): ?/7
- Not implemented (:red_circle:): ?/7

---

| Id | Description | Implementation status |
| -- | ----------- | ---------- |
| RNF01 | System shall be as fault-tolerant as feasible. Main components of the system shall be deployed with a redundancy strategy spanning multiple physical nodes in order to avoid single points of failure. This needs to be planned according to the hardware made available for the project execution. | :yellow_circle: |
| RNF02 | System shall be implemented in a way to maximize availability. Availability target shall be of 24 * 365 hours – this project does not include an SLA contract though, so this is to be met on a best effort basis, according to the negotiated contract. | :green_circle: |
| RNF03 | Portal must load as quickly as possible. Target shall be to get a maximum page load time of 5 seconds on a standard laptop with a 10Mbps Internet connection. | :green_circle: |
| RNF04 | Portal shall be compatible with major web browsers released since 2019 – this includes desktop and mobile browsers. | :green_circle: |
| RNF05 | System must implement standard security measures in order to prevent malicious attacks. At the very least, it shall implement the following: a) Encrypt web traffic with Transport Layer Security (TLS); b) Will not expose databases, message queues and other internal services to the public Internet; c) Assign access controls to the system infrastructure according with the principle of least privilege, i.e. to not provide more privileges than absolutely necessary | :yellow_circle: |
| RNF06 | System must implement an automated backup strategy in order to prevent data loss. Moreover, backups shall be stored on a physically separated location. | :red_circle: |
| RNF07 | System recovery from a previous backup shall be implemented in a way to minimize downtime. | :red_circle: |
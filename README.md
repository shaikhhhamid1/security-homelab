# Security Homelab

A hands-on Active Directory security lab built to practice **Windows administration, domain enumeration, offensive security, detection engineering, and hardening**.

The project follows a practical attack-and-defend workflow: build a Windows domain, validate its configuration, enumerate it from Kali, perform controlled attacks against lab accounts, collect telemetry, create detections, and verify security improvements.

All testing is performed against systems I own and control.

## Lab Environment

| Component | Description |
|---|---|
| Domain Controller | Windows Server 2022 — `DC01` |
| Active Directory Domain | `lab.local` |
| Domain NetBIOS | `LAB` |
| Windows Client | Domain-joined Windows workstation |
| Attacker VM | Kali Linux |
| Hypervisors | VMware Workstation on Windows; VirtualBox on Ubuntu |
| SIEM | Wazuh — planned |
| Endpoint Telemetry | Sysmon — planned |

### Active Directory

The domain includes:

- Organizational Units for departments, workstations, servers, administrative accounts, service accounts, and groups.
- Domain users representing several departments.
- Global and domain-local security groups.
- AGDLP-style group nesting.
- A file share protected through group-based NTFS permissions.
- A dedicated service account, `svc_flame`, for the Kerberoasting lab.

## Project Progress

- [x] Active Directory domain built
- [x] OU structure, users, and security groups configured
- [x] AGDLP-style group nesting established
- [x] Jorrvaskr file share configured and permission model tested
- [x] Windows client joined to `lab.local`
- [x] First Group Policy Object configured and verified
- [x] Authorized and unauthorized share access tested
- [ ] Kali VM built on Ubuntu
- [ ] Kali connected to the lab network
- [ ] Domain enumeration completed
- [ ] Kerberoasting lab completed
- [ ] Sysmon and Wazuh logging configured
- [ ] Detection rule created and tested
- [ ] Service account hardened and attack re-tested

---

## Roadmap

<details>
<summary><strong>Phase 1 — Active Directory Foundation</strong> | Completed</summary>

Build the Windows Server domain and establish the foundation for the lab.

- Install Windows Server and configure `DC01`.
- Promote the server to a domain controller.
- Create the `lab.local` domain.
- Configure DNS.
- Build the organizational unit structure.
- Create domain users and security groups.
- Establish AGDLP-style group nesting.
- Create the Jorrvaskr file share.
- Configure NTFS permissions using domain-local groups.

**Outcome:** A functioning Active Directory environment with users, groups, and a controlled file share.

</details>

<details>
<summary><strong>Phase 2 — Windows Client, Group Policy, and Permissions</strong> | Completed</summary>

Build a domain-joined workstation and validate the administrative configuration.

- Build a Windows client VM.
- Configure its network and DNS settings.
- Join the client to `lab.local`.
- Move the computer object into the appropriate workstation OU.
- Configure the first domain Group Policy Object.
- Verify policy application with `gpresult`.
- Log in as an authorized user and test the Jorrvaskr share.
- Log in as an unauthorized user and verify access is denied.

**Outcome:** A domain client with verified Group Policy application and a tested deny-by-default file-share permission model.

</details>

<details>
<summary><strong>Phase 3 — Kali Linux and Lab Connectivity</strong> | In Progress</summary>

Build the attacker workstation and connect it to the Active Directory environment.

- Install VirtualBox on the Ubuntu laptop.
- Download and import the prebuilt Kali VirtualBox image.
- Configure Kali with approximately 4 GB RAM and 2 CPU cores, depending on available hardware.
- Change the default Kali password.
- Update the Kali installation.
- Identify the current network configuration of DC01 and the Windows client.
- Connect Kali to the same lab network.
- Verify connectivity to DC01.
- Verify that Kali can query Active Directory DNS.

**Outcome:** Kali boots successfully and can communicate with the domain controller.

</details>

<details>
<summary><strong>Phase 4 — Domain Enumeration</strong> | Planned</summary>

Use Kali to investigate what a regular domain user or unauthenticated host can discover about the environment.

- Install the required enumeration tools.
- Create a results directory.
- Scan DC01 with Nmap.
- Identify exposed services and their purpose.
- Enumerate SMB shares as a regular domain user.
- Test anonymous LDAP queries.
- Perform authenticated LDAP enumeration where appropriate.
- Save command output for later analysis.
- Summarize the information exposed by each service.

**Outcome:** A documented baseline of the domain's externally observable services and directory information.

</details>

<details>
<summary><strong>Phase 5 — Kerberoasting and First Write-Up</strong> | Planned</summary>

Perform a controlled Kerberoasting exercise against the lab's `svc_flame` service account.

- Verify the service account's current configuration.
- Register a lab SPN if one is not already present.
- Request the service ticket from Kali using a regular domain account.
- Save the ticket output securely.
- Attempt offline password recovery using Hashcat.
- Document the conditions that made the account vulnerable.
- Explain why weak service-account passwords are susceptible to offline cracking.
- Create the first portfolio write-up.

**Outcome:** A repeatable Kerberoasting demonstration and a documented security finding.

</details>

<details>
<summary><strong>Phase 6 — Endpoint Logging and SIEM</strong> | Planned</summary>

Establish visibility into Windows activity before attempting to detect the attack.

- Install Sysmon on DC01.
- Install Sysmon on the Windows client.
- Verify Sysmon event collection.
- Install Wazuh on the Ubuntu laptop using the current official installation guide.
- Enroll DC01 and the Windows client as Wazuh agents.
- Confirm both agents are active.
- Generate test logon activity.
- Review relevant Windows Security events, including:
  - `4624` — Successful logon
  - `4625` — Failed logon
  - `4768` — Kerberos TGT request
  - `4769` — Kerberos service-ticket request
  - `4672` — Special privileges assigned to a logon

**Outcome:** Windows endpoint events are collected centrally and can be searched in Wazuh.

</details>

<details>
<summary><strong>Phase 7 — Detection Engineering and Hardening</strong> | Planned</summary>

Repeat the Kerberoasting exercise while monitoring the environment.

- Re-run the controlled Kerberoasting test.
- Identify the corresponding Kerberos service-ticket events.
- Analyze the activity and distinguish it from normal domain behavior.
- Create a Sigma or native Wazuh detection rule.
- Test the rule against the lab activity.
- Verify that the alert fires as expected.
- Harden `svc_flame` using a strong random password or a suitable Group Managed Service Account.
- Re-run the test to verify the security improvement.
- Confirm that the detection still identifies the relevant activity.
- Create a second portfolio write-up covering the attack, detection, and hardening.

**Outcome:** A complete attack-and-defend workflow with documented telemetry, a tested detection, and a verified hardening improvement.

</details>

<details>
<summary><strong>Phase 8 — Expand the Lab</strong> | Future</summary>

Once the Kerberoasting attack, detection, and hardening cycle is complete, select another Active Directory technique and repeat the same workflow.

Potential future exercises:

- Password spraying
- AS-REP roasting
- Additional service-account security testing

Each new exercise will follow the same process:

1. Establish the lab condition.
2. Enumerate and document the baseline.
3. Perform a controlled test.
4. Collect endpoint and network evidence.
5. Create and test a detection.
6. Harden the vulnerable configuration.
7. Re-test the change.
8. Document the results.

**Outcome:** A growing collection of practical Active Directory security exercises, detections, and technical write-ups.

</details>

---

## Repository Structure

```text
security-homelab/
├── logs/
│   └── dated lab notes, commands, results, and troubleshooting
├── writeups/
│   ├── 01-kerberoasting/
│   │   └── README.md
│   └── future attack-and-defend write-ups
└── README.md
```

## Documentation

Lab sessions are recorded in `logs/` with:

- Date and task
- Commands executed
- Expected and actual results
- Errors encountered and how they were resolved
- Verification of the task's completion

Security exercises are documented in `writeups/` with sanitized evidence, explanations, and lessons learned.

Sensitive artifacts—including passwords, raw Kerberos ticket hashes, and other credentials—are kept out of public repositories.

## Security Scope

This project is conducted in a controlled environment using systems and accounts I own and administer.

The lab is intended for learning and portfolio demonstration. No testing is performed against third-party systems.

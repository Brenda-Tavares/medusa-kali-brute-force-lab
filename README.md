# Simulating a Brute-Force Password Attack with Medusa and Kali Linux

> A controlled cybersecurity learning lab documenting password-attack concepts and defensive practices.
> [English](README.md) · [Português](README_PT.md) · [简体中文](README_ZH.md)

**Author:** [Brenda Tavares](https://github.com/Brenda-Tavares) · **Course:** DIO Cybersecurity program in partnership with Santander Academy · **Last updated:** 2026-12-22

This repository documents completed practical exercises from a cybersecurity learning program. Using Kali Linux and Metasploitable 2 virtual machines on an isolated, authorized lab network, the exercises covered service discovery, FTP authentication testing, a DVWA login form, and SMB enumeration and authentication testing. The project is educational: it explains the risk of weak credentials and the measures that reduce that risk, not how to target real systems.

> **Authorization and safety.** Run password-auditing exercises only against systems you own or have explicit permission to test. Keep vulnerable virtual machines on an isolated host-only network, verify the target address before testing, and do not reuse these techniques against public or third-party systems.

---

## 1. The problem

Passwords that are short, reused, predictable, or left at their defaults can make a service vulnerable to repeated login attempts. A successful guess may expose data or enable further access. Brute-force attacks automate many guesses; password spraying tests a small number of common passwords across multiple accounts. Both illustrate why authentication needs defenses beyond a password alone.

Security education must make this risk tangible without putting real systems or people at risk. The challenge is to observe the mechanics in a deliberately vulnerable environment, document what can be verified, and connect the exercise to effective prevention.

## 2. How the lab was approached

The exercises were carried out on the learner's own virtual machines in VirtualBox, using the host-only network described in the challenge:

1. Check the Kali Linux and Metasploitable 2 network interfaces and confirm the target's lab address.
2. Check reachability and inspect selected services on the target.
3. Use Medusa in the course's FTP and DVWA exercises, with small, purpose-built candidate lists.
4. Enumerate SMB information, test the supplied SMB account candidates in the lab, and use `smbclient` to check access.
5. Record outcomes carefully, distinguishing verified access from values merely observed in a request or notes.

All tests described here were performed against the lab target `192.168.56.102`, not against public or third-party systems. The loopback address `127.0.0.1/8` shown on Kali is the local interface and is not the target.

## 3. The solution

This project documents controlled lab exercises rather than providing a production security tool or a ready-to-run attack workflow. The deliberately vulnerable target makes it possible to study how weak credentials and repeated authentication attempts can expose accounts.

The work covered FTP authentication testing and client-side access validation, observation of a DVWA login request in the browser's Network tools, and SMB enumeration and authentication testing. The available screenshot records the Metasploitable 2 network interface and its lab address. It supports the network-configuration description, but is not by itself evidence that a particular authentication succeeded.

A video recording of the exercises is available in [Google Drive](https://drive.google.com/drive/folders/1DR3Z3qh0YfBT88LteLwmYL-iKjKIdKOB?usp=sharing). Results below are limited to what was reported about the exercises; where no output or explicit success was provided, the README says so rather than inferring an outcome.

### Test record and observed outcomes

| Exercise | What was done | What can be stated from the recorded notes |
|---|---|---|
| Network and service checks | Checked connectivity and ran service-version detection against ports 21, 22, 80, 445, and 139 on `192.168.56.102` | The checks were performed; their output was not supplied, so no reachability or service-version result is asserted here. |
| FTP | Tested candidate usernames and passwords with Medusa, then checked access with an FTP client | The reported validated credentials were `msfadmin` / `msfadmin`. |
| DVWA | Opened `192.168.56.102/dvwa` and inspected the login request in the browser's Network panel | The notes record the pairs `msfadmin` / `1233456` and `admin` / `password` as request values. They do not establish which, if either, authenticated successfully. |
| SMB enumeration | Ran `enum4linux` and saved its output as `enum4_output.txt` | The notes mention `123456` as a password, but do not associate it with a specific account or include the enumeration output. |
| SMB authentication and validation | Tested candidate username/password lists with Medusa and checked SMB access with `smbclient` using `msfadmin` | The supplied notes show `msfadmin` entered at the password prompt. They do not include the client output, so successful share listing or authentication is not claimed. |

**Terminology note:** the recorded SMB Medusa run supplied both a username list and a password list. That describes testing candidate combinations; it is not, by itself, the usual meaning of *password spraying*, which applies a small number of selected passwords across multiple accounts. The activity is therefore described here as SMB authentication testing rather than asserting that a password-spraying result was obtained.

### Learning outcomes

- Explain the difference between brute force and password spraying at a conceptual level.
- Recognize how weak, reused, or default credentials increase account risk.
- Understand the role of Kali Linux, Medusa, SMB, Metasploitable 2, and `smbclient` in a controlled learning exercise.
- Plan a small authorized test and document its scope, observations, and limitations.
- Recommend controls such as strong unique passwords, multi-factor authentication (MFA), rate limiting, account lockout or throttling, monitoring, and restricting network access.
- Communicate technical work responsibly through a structured GitHub project.

### Defensive perspective

Organizations can reduce exposure by requiring unique, sufficiently strong passwords and MFA; limiting repeated authentication attempts; detecting unusual login patterns; disabling unused accounts and services; and restricting access to SMB and other administrative services to trusted networks. Controls should be chosen and tuned carefully: aggressive lockout policies can themselves create availability problems, while incomplete logging can make attacks harder to detect.

## 4. Lab scope and evidence

| Item | Scope |
|---|---|
| Learning environment | Kali Linux and Metasploitable 2 virtual machines |
| Virtualization and network | VirtualBox; host-only lab network |
| Lab target | `192.168.56.102` (Metasploitable 2) |
| Services and applications tested | FTP, DVWA login, and SMB |
| Discovery and enumeration tools | Nmap service-version scan; `enum4linux` |
| Authentication-testing and validation tools | Medusa; FTP client; `smbclient` |
| Available visual evidence | Screenshot of the Metasploitable 2 network interface |

### Network-interface evidence

The image below shows the Metasploitable 2 console output supplied with the project. It displays the `eth0` address `192.168.56.102/24`; confirm the current address in the VM before using it, since addresses may change.

![Metasploitable 2 network interface](screenshots/metasploitable-network-interface.png)

The recording is hosted in Google Drive and is not stored in this repository. Access depends on the folder's sharing permissions. The test record above reflects the exercise notes; the recording alone is not used to infer additional results.

## 5. Tools and concepts

| Component | Role in the learning scenario |
|---|---|
| Kali Linux | Security-testing workstation |
| Metasploitable 2 | Intentionally vulnerable target for an isolated lab |
| VirtualBox | Runs the lab virtual machines |
| Host-only networking | Limits connectivity to the host and lab machines |
| Medusa | Authentication-testing tool used in the FTP, DVWA, and SMB exercises |
| SMB | Network file-sharing protocol whose enumeration and authentication were studied |
| `smbclient` | Client used to check SMB access |
| Wordlists | Small sets of candidate usernames or passwords for the authorized exercise |
| DVWA | Deliberately vulnerable web application used for the login-form exercise |

The exercise notes also mention Spring as a topic to investigate, but explicitly separate it from the tests performed; it is not included in the lab results.

## 6. Project structure

```text
.
├── README.md                         # English project documentation
├── README_PT.md                      # Portuguese project documentation
├── README_ZH.md                      # Simplified Chinese project documentation
└── screenshots/
    └── metasploitable-network-interface.png  # Metasploitable 2 network-interface screenshot
```

## 7. Getting started with the learning exercise

This repository documents the completed exercise; it does not include an installation script, credential wordlists, or a ready-to-run authentication-testing workflow.

1. Review the course material and the official documentation linked below.
2. Prepare Kali Linux and Metasploitable 2 in VirtualBox, using an isolated host-only network.
3. Confirm that the target is the intended lab VM and record its current address.
4. Keep any test lists limited to the authorized lab; do not use real or leaked credentials.
5. Record the scope, conditions, tool outputs, and validation evidence for each test.
6. Interpret results cautiously. A value seen in a request is not proof of successful authentication, and a failed test does not prove that a service is secure.
7. Remove or disable vulnerable lab services when the exercise is complete.

The README summarizes the tests and reported outcomes without publishing a copy-and-run sequence for authentication attempts. Results not explicitly confirmed in the notes are marked as undetermined.

## 8. Course context

This exercise is one module in the DIO cybersecurity program in partnership with Santander Academy. The program brings together subjects including AI fundamentals, Linux, virtual machines, networking, cybersecurity, Kali Linux, Medusa, and Python. The broader course description also mentions vulnerability analysis, pentesting, malware demonstrations, Man-in-the-Middle concepts, defensive practices, and a final GuardAI project. Those broader topics describe the program and are not deliverables claimed by this repository.

The Santander acceleration component is described as preparatory content about reviewing applications created with AI assistance, identifying security issues, architectural weaknesses, and operational risks. This README focuses only on the Medusa and Kali Linux project module.

## 9. Resources

### Course material

- [Creating a Brute-Force Password Attack with Medusa and Kali Linux — slides](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)

### Official and project documentation

- [Kali Linux](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa documentation](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap Reference Guide](https://nmap.org/book/)

### GitHub and Markdown

- [GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)
- [GitHub Certification learning guide](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [GitHub documentation](https://docs.github.com/)
- [GitHub Markdown syntax](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## 10. Limitations and responsible interpretation

- A controlled lab does not represent every real-world network or authentication configuration.
- A successful test against an intentionally vulnerable VM does not establish that an unrelated system is vulnerable.
- A failed attempt does not establish that a service is secure; results depend on account state, configuration, network conditions, and test scope.
- The screenshot documents a network-interface address only; it does not demonstrate a successful authentication.
- The DVWA request values recorded in the notes are not identified as confirmed successful credentials.
- The SMB enumeration note mentioning `123456` does not identify an associated username.
- SMB client output was not included in the notes; successful SMB authentication or share enumeration is therefore not asserted.
- This project is educational documentation, not a penetration-test report or a security certification.

The purpose of the exercise is to understand risk and improve defenses, while keeping all testing authorized, contained, and carefully documented.

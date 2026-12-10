```text
                             ┌───────────────────────────────────┐
        _.-----._            │ ● ● ●                 msfconsole  │
      .'  .---.  '.          ├───────────────────────────────────┤
   _.-'''''''''''''-._       │ msf6 > use exploit/multi/handler  │
  (_ o  o  o o  o  o _)      │ msf6 exploit(multi/handler) > run │
    '-.__       __.-'        │ [*] Started reverse TCP handler   │
      /  /     \  \          │ [+] Meterpreter session 1 opened  │
          : : :              │ meterpreter > sysinfo             │
          : : :              │ meterpreter > _                   │
          : : :              └───────────────────────────────────┘

       =[ aspiring penetration tester ]=
+ -- --=[ 7 lab projects | CTF writeups | always learning ]
+ -- --=[ authorized labs only. no exceptions. ]
```

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1200&color=00FF41&center=true&vCenter=true&width=640&lines=Aspiring+Penetration+Tester;Enumerate+%E2%86%92+Exploit+%E2%86%92+Document;Breaking+things+in+the+lab%2C+so+I+can+help+secure+them)](https://github.com/NaeemF-ng)

![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-0A0A0A?style=for-the-badge&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logoColor=white)
![Hydra](https://img.shields.io/badge/Hydra-B22222?style=for-the-badge&logoColor=white)

</div>

---

## msf6 > info about/me

```text
       Name: Naeem
     Module: career/penetration_tester
   Platform: Linux, Windows, Web
       Rank: Excellent (and climbing)
    Mission: Break things in the lab so I can help secure them in the real world
```

I'm passionate about cybersecurity and working toward a career as a **penetration tester**. I learn by doing: I build vulnerable lab environments, enumerate them methodically, and document every step of the attack chain, including *why* I made each decision.

- All of my projects are on my GitHub: [github.com/NaeemF-ng](https://github.com/NaeemF-ng)
- I regularly publish CTF writeups on Medium: [medium.com/@n.fola19](https://medium.com/@n.fola19)
- Everything I do happens in isolated labs I own or in intentionally vulnerable machines.

---

## msf6 > show projects

> **Click any project name or the green "open" badge to jump straight to that repo.**

| # | Project | What it demonstrates | Tools | Link |
|:-:|---------|----------------------|-------|:----:|
| 1 | [**Homelab Intro**](https://github.com/NaeemF-ng/Homelab-Intro-Project) | My safe, isolated lab: virtual machines, architecture, and configs | `VirtualBox` `Kali Linux` `Docker` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/Homelab-Intro-Project) |
| 2 | [**Open Ports & Services**](https://github.com/NaeemF-ng/open-ports-services-personalproject2) | Basic port scanning and service enumeration | `Nmap` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/open-ports-services-personalproject2) |
| 3 | [**DVWA Web Enumeration**](https://github.com/NaeemF-ng/dvwa-web-enum-personal-project3) | Finding hidden directories and understanding what they expose | `Nmap` `ffuf` `Gobuster` `Nikto` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/dvwa-web-enum-personal-project3) |
| 4 | [**Brute-Force Attacks**](https://github.com/NaeemF-ng/Brute-force-personalproject4) | Weak and default credentials, and how poor authentication widens the attack surface | `Nmap` `DVWA` `OSINT` `Hydra` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/Brute-force-personalproject4) |
| 5 | [**Tomcat Attack Chain**](https://github.com/NaeemF-ng/Tomcat-Attack-Chain-personalproject5) | Vulnerable service to credential harvesting, SSH key extraction, and privilege escalation | `Nmap` `msfvenom` `Hydra` `Netcat` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/Tomcat-Attack-Chain-personalproject5) |
| 6 | [**Metasploit Operator Lab**](https://github.com/NaeemF-ng/Metapsloit-Operator-Lab-Project-6-) | Vulnerable Samba to Metasploit post-exploitation: credential discovery, network enumeration, privilege-escalation assessment, SSH persistence, cleanup | `Nmap` `Metasploit` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/Metapsloit-Operator-Lab-Project-6-) |
| 7 | [**Web to Root: Credential Reuse**](https://github.com/NaeemF-ng/web-to-root-credential-reuse) | A web misconfiguration escalated into full system compromise | `Nmap` `Gobuster` `Netcat` | [![open](https://img.shields.io/badge/open-brightgreen?style=flat-square)](https://github.com/NaeemF-ng/web-to-root-credential-reuse) |

### Attack chains at a glance

- **[Project 3: DVWA Web Enum](https://github.com/NaeemF-ng/dvwa-web-enum-personal-project3)**: `HTTP ► directory enumeration ► exposed/unnecessary directories`
- **[Project 4: Brute-Force](https://github.com/NaeemF-ng/Brute-force-personalproject4)**: `exposed service ► weak/default creds ► foothold`
- **[Project 5: Tomcat](https://github.com/NaeemF-ng/Tomcat-Attack-Chain-personalproject5)**: `vulnerable service ► shell ► credentials ► SSH key ► privilege escalation ► persistence`
- **[Project 6: Metasploit Operator Lab](https://github.com/NaeemF-ng/Metapsloit-Operator-Lab-Project-6-)**: `vulnerable Samba ► Metasploit session ► post-exploitation ► SSH persistence ► cleanup`
- **[Project 7: Web to Root](https://github.com/NaeemF-ng/web-to-root-credential-reuse)**: `HTTP enumeration ► credentials ► foothold ► post-exploitation ► root`

---

## msf6 > show options

<div align="center">

**Pentesting toolkit**

![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![Metasploit](https://img.shields.io/badge/Metasploit-0A0A0A?style=flat-square)
![msfvenom](https://img.shields.io/badge/msfvenom-0A0A0A?style=flat-square)
![Hydra](https://img.shields.io/badge/Hydra-B22222?style=flat-square)
![Gobuster](https://img.shields.io/badge/Gobuster-00ADD8?style=flat-square)
![ffuf](https://img.shields.io/badge/ffuf-2E8B57?style=flat-square)
![Nikto](https://img.shields.io/badge/Nikto-8B0000?style=flat-square)
![Netcat](https://img.shields.io/badge/Netcat-555555?style=flat-square)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)

**Languages, databases & infrastructure**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

</div>

---

## msf6 > run learning/current

```text
[*] Currently sharpening:
    ├── Enumeration (asking the target questions until the attack path is obvious)
    ├── Web application testing
    ├── Linux & Windows privilege escalation
    └── Active Directory attack paths
```

---

## msf6 > connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-LINKEDIN-HERE)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@n.fola19)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/NaeemF-ng)

</div>

```text
msf6 > exit
[*] Thanks for stopping by. Happy hacking (in authorized labs only).
```

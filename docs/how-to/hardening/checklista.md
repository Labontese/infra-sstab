# Säkerhetschecklista för härdning (CIS Benchmark)

Denna checklista sammanfattar hur företagets båda servrar härdats utifrån etablerade säkerhetsstandarder enligt **CIS Benchmark** (Krav C / Kursmål 11):
- **Windows Server 2025 (SRV-01-DC):** *CIS Microsoft Windows Server 2025 Benchmark v2.1.0* (Level 1 – Domain Controller).
- **Ubuntu Server 26.04.1 (SRV-02-LNX):** *CIS Ubuntu Linux 26.04 LTS Benchmark v1.0.0* (Level 1 – Server).

---

## 1. Windows Server 2025 (SRV-01-DC)

Domänkontrollanten är härdad via grupprinciper (GPO), Fine-Grained Password Policies (PSO) och PowerShell.

| CIS-ID | Område / Rekommendation | Beskrivning & Vårt värde | Status | Dokumentation / Guide |
|---|---|---|---|---|
| **CIS 1.1.1–1.1.5** | Kontopolicy / Lösenord | Minst 14 tecken, komplexitetskrav, historik på 24 lösenord, max 100 dagars livslängd | **Genomfört** | [Lösenordspolicy](../../reference/losenordspolicy.md) |
| **CIS 1.2.1–1.2.4** | Kontoutlåsning | Kontoutlåsning efter 5 felaktiga försök i 30 minuter | **Genomfört** | [Lösenordspolicy](../../reference/losenordspolicy.md) |
| **CIS 2.2.1–2.2.33** | Minsta rättighet (User Rights) | GPO: `CIS - Least Privilege DC`. Endast administratörer får logga in lokalt eller via RDP på DC:n. Vanliga användare nekas | **Genomfört** | [Least Privilege](../../reference/least-privilege.md) |
| **CIS 5.1** | Systemtjänster | Print Spooler (`Spooler`) inaktiverad och stoppad för att eliminera PrintNightmare-sårbarheter | **Genomfört** | [Tjänster och portar](tjanster-och-portar.md) |
| **CIS 9.1–9.3** | Brandväggsprofiler | GPO: `CIS - Windows Firewall DC`. Inkommande blockeras som standard på alla profiler. Loggning aktiverad (16 MB) | **Genomfört** | [Windows-brandväggen](windows-brandvagg.md) |
| **CIS 9.4** | Brandväggsregler | NetBIOS sessionsport (TCP 139) inaktiverad. Endast nödvändiga produktionsportar tillåtna från subnätet | **Genomfört** | [Windows-brandväggen](windows-brandvagg.md) |
| **CIS 18.4.3** | Nätverk / SMB | SMBv1-serverprotokollet helt inaktiverat via PowerShell (`EnableSMB1Protocol = False`) | **Genomfört** | [Tjänster och portar](tjanster-och-portar.md) |

---

## 2. Ubuntu Server 26.04.1 (SRV-02-LNX)

Linux-servern har rollen som webbserver (nginx) och backupserver (Samba) och är minimerad enligt CIS Level 1 Server.

| CIS-ID | Område / Rekommendation | Beskrivning & Vårt värde | Status | Dokumentation / Guide |
|---|---|---|---|---|
| **CIS 1.8** | Programuppdateringar | Säkerhetsuppdateringar installeras automatiskt dagligen via `unattended-upgrades` | **Genomfört** | [Automatiska uppdateringar](autouppdateringar.md) |
| **CIS 2.1.2** | Onödiga nätverkstjänster | `avahi-daemon` (mDNS) stoppad och paketet borttaget (`apt purge`) | **Genomfört** | [Tjänster och portar](tjanster-och-portar.md) |
| **CIS 2.1.11** | Skrivarsystem | `cups` / `cups-browsed` stoppat och paketen borttagna (`apt purge`) | **Genomfört** | [Tjänster och portar](tjanster-och-portar.md) |
| **CIS 3.5.1–3.5.3** | Host-brandvägg (UFW) | UFW aktiv: default drop inkommande, tillåt endast SSH (22), HTTP (80) och SMB (445 från DC:n) | **Genomfört** | [UFW-brandvägg](ufw.md) |
| **CIS 5.2.1–5.2.20** | SSH-härdning | `PermitRootLogin no`, SSH Protocol 2, starka krypteringsalgoritmer och dedikerat sudo-konto | **Genomfört** | [SSH-härdning](ssh.md) |

# Härdning: Stäng av onödiga tjänster och portar

Enligt principen om minsta rättighet (*least privilege*) och CIS Benchmark ska alla tjänster och nätverksportar som inte krävs för serverns specifika roll stängas av vid källan. Detta minskar serverns attackyta och förhindrar att sårbara bakgrundstjänster kan utnyttjas.

Denna guide täcker inaktivering av onödiga tjänster på både domänkontrollanten (SRV-01-DC) och Linux-servern (SRV-02-LNX).

---

## 1. Windows Server 2025 (SRV-01-DC)

SRV-01-DC har rollen som domänkontrollant (AD DS), DNS och DHCP. Servern ska inte agera skrivarserver och ska inte stödja föråldrade protokoll.

### Inaktivera Print Spooler (CIS 5.1)
Print Spooler (skrivarhanteraren) har historiskt haft flera allvarliga sårbarheter (t.ex. PrintNightmare). En domänkontrollant behöver inte hantera utskrifter.

1. **Kontrollera nuvarande status och starttyp:**
   ```powershell
   Get-Service -Name Spooler | Select-Object Status, StartType
   ```

2. **Stoppa den aktiva tjänsten och inaktivera autostart:**
   ```powershell
   Stop-Service -Name Spooler -Force
   Set-Service -Name Spooler -StartupType Disabled
   ```

3. **Verifiera:**
   ```powershell
   Get-Service -Name Spooler | Select-Object Status, StartType
   ```
   *Resultat:* Ska visa `Status: Stopped` och `StartType: Disabled`.

### Inaktivera SMBv1 (CIS 18.4.4.1)
SMBv1 är ett föråldrat protokoll utan modernt krypteringsstöd och ska inaktiveras enligt CIS Benchmark 18.4.4.1. Domänen kör uteslutande SMBv2 och SMBv3.

1. **Kontrollera status:**
   ```powershell
   Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
   ```

2. **Inaktivera protokollet:**
   ```powershell
   Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
   ```
   *Resultat:* `EnableSMB1Protocol` är satt till `False`.

### Kvarvarande nödvändiga tjänster på SRV-01-DC
Efter att Print Spooler har inaktiverats körs endast de tjänster som krävs för serverns roller:

```powershell
Get-Service | Where-Object Status -eq 'Running'
```

| Tjänst (Service) | Display Name | Varför den behövs (Motivering) |
|---|---|---|
| `NTDS` | Active Directory Domain Services | Katalogtjänsten: hanterar objekt, användare och autentisering i domänen |
| `DNS` | DNS Server | Namnuppslagning för zonen `sost.local` och Active Directory SRV-pekare |
| `DHCPServer` | DHCP Server | Delar ut IP-adresser dynamiskt till klienter i produktionsnätet (192.168.50.100–254) |
| `Kdc` | Kerberos Key Distribution Center | Utfärdar Kerberos-biljetter för säker inloggning |
| `Netlogon` | Netlogon | Upprätthåller den säkra kanalen mellan klienter och domänkontrollanten |
| `W32Time` | Windows Time | Tidsynkronisering i nätverket (krav för giltiga Kerberos-biljetter) |
| `LanmanServer` | Server | SMB-fildelning för SYSVOL/NETLOGON (grupprinciper) och avdelningsmappar |
| `MpsSvc` | Windows Defender Firewall | Brandväggen som blockerar obehörig inkommande trafik och loggar anslutningar |

---

## 2. Ubuntu Server 26.04.1 (SRV-02-LNX)

SRV-02-LNX har rollen som webbserver (nginx) och backupserver (Samba). Alla andra bakgrundstjänster och lyssnande nätverksportar ska inaktiveras.

### Identifiera lyssnande portar (Nulägesanalys)
Kontrollera aktiva lyssnande TCP- och UDP-portar:
```bash
sudo ss -tulpn
```

Före härdningen lyssnade två onödiga tjänster på nätverket:
- **`cupsd` (Port 631):** Linux skrivarsystem (CUPS). Onödigt på en server utan skrivare.
- **`avahi-daemon` (Port 5353):** mDNS/Bonjour för automatisk enhetsidentifiering i hemnätverk. I en Active Directory-miljö med egen DNS orsakar detta onödig broadcast-trafik och säkerhetsrisker.

### Stäng av och avaktivera tjänster och sockets
För att förhindra att systemd återstartar tjänsterna via sina sockets vid anslutningsförsök stängs både tjänsterna och deras triggers av:

1. **Inaktivera och stoppa CUPS (skrivartjänsten):**
   ```bash
   sudo systemctl disable --now cups cups-browsed
   sudo systemctl stop cups.socket cups.path
   sudo systemctl disable cups.socket cups.path
   ```

2. **Inaktivera och stoppa Avahi (mDNS / Bonjour):**
   ```bash
   sudo systemctl disable --now avahi-daemon
   sudo systemctl stop avahi-daemon.socket
   sudo systemctl disable avahi-daemon.socket
   ```

### Verifiering
Kontrollera de lyssnande portarna igen:
```bash
sudo ss -tulpn
```

**Resultat efter härdning:**
Endast de godkända och nödvändiga tjänsterna lyssnar nu på servern:
- **Port 22/tcp (`sshd`):** Fjärradministration via SSH.
- **Port 80/tcp (`nginx`):** Företagets startsida (Team Banananans).
- **Port 445/tcp (`smbd`):** Samba för mottagande av Windows-backuper. (`smbd` lyssnar även lokalt på NetBIOS port 139 om inte `smb ports = 445` satts i `smb.conf`, men inkommande trafik på port 139 blockeras helt av brandväggen enligt [ufw.md](ufw.md)).
- **127.0.0.1 (`systemd-resolve` / `chronyd`):** Lokal DNS-uppslagning och tidssynkronisering internt på servern.

Port 631 (`cupsd`) och port 5353 (`avahi-daemon`) är helt borta från listan.

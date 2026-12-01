# How-to: Bygg upp AD-miljön på SRV-01-DC med skripten

Bygg upp OU:er, grupper, testanvändare, fildelning, lösenordspolicy, minsta rättighet och startsidan i Edge på en ny domänkontrollant genom att köra repots fem PowerShell-skript i ordning. Allt detta byggs upp med skripten i [`scripts/windows/`](../../scripts/windows/). AD DS och DNS är förutsättningar, och DHCP ingår inte.

**Förutsättningar:**
- SRV-01-DC är installerad och är domänkontrollant för `sost.local` med DNS enligt [tutorials/002.md](../tutorials/002.md). Projektets OU:er, grupper och delningar finns inte ännu. Det som följer med en ny domänkontrollant, till exempel OU:n Domain Controllers och delningarna SYSVOL och NETLOGON, finns redan.
- Servern når internet för att hämta skripten. Kontrollera med `Resolve-DnsName raw.githubusercontent.com`.
- Du är inloggad som domänadministratör och kör PowerShell som administratör.
- Ta en snapshot av servern innan du börjar.

## 1. Hämta skripten

```powershell
New-Item C:\skript -ItemType Directory -Force
cd C:\skript
$url = "https://raw.githubusercontent.com/Labontese/infra-sstab/main/scripts/windows"
foreach ($s in "ad-struktur", "fildelning", "losenordspolicy", "minsta-rattighet", "startsida") {
    Invoke-WebRequest "$url/$s.ps1" -OutFile "$s.ps1"
}
Set-ExecutionPolicy -Scope Process Bypass -Force
Get-ChildItem
```

`-Scope Process` tillåter skript bara i det öppna PowerShell-fönstret. Inställningen försvinner när fönstret stängs.

Fem filer ska finnas i `C:\skript`.

![De fem skripten hämtade till C:\skript](bilder/skript-01-hamta.png)

## 2. Kör skripten i ordning

Ordningen spelar roll: skripten efter `ad-struktur.ps1` använder grupperna som det skapar.

| Ordning | Skript | Gör | Guide |
|---|---|---|---|
| 1 | `ad-struktur.ps1` | OU:er, gg- och dl-grupper, gruppkopplingar och en testanvändare per avdelning | [OU.md](../reference/OU.md) |
| 2 | `fildelning.ps1` | Mappar i `C:\Fildelning`, NTFS-behörigheter och SMB-delningar | [Fildelning.md](../reference/Fildelning.md) |
| 3 | `losenordspolicy.ps1` | Default Domain Policy och en PSO per avdelning enligt CIS kapitel 1 | [losenordspolicy.md](../reference/losenordspolicy.md) |
| 4 | `minsta-rattighet.ps1` | GPO:n `CIS - Least Privilege DC` och delegering till `gg-it` | [least-privilege.md](../reference/least-privilege.md) |
| 5 | `startsida.ps1` | GPO:n `Klienter - Startsida` på OU:n `Datorer` | [startsida-gpo.md](startsida-gpo.md) |

Kör de tre första skripten:

```powershell
.\ad-struktur.ps1
.\fildelning.ps1
.\losenordspolicy.ps1
```

`ad-struktur.ps1` frågar efter lösenordet för testanvändarna med `Read-Host`. Kör skriptet som fil med `.\ad-struktur.ps1`. Klistras skriptets innehåll in i PowerShell tar `Read-Host` nästa inklistrade rad som lösenord.

`minsta-rattighet.ps1` nekar alla i `gg-anstallda` att logga in på domänkontrollanten. Kontrollera först att inget adminkonto är medlem, inte heller via en undergrupp:

```powershell
Get-ADGroupMember gg-anstallda -Recursive | Select-Object Name
```

Listan ska bara innehålla testanvändarna. Kör sedan de två sista skripten:

```powershell
.\minsta-rattighet.ps1
.\startsida.ps1
```

## 3. Verifiera

Varje skript skriver en kontroll sist. Kontrollera sedan skripten i samma ordning som de kördes. Jämför med [Resultat](#resultat).

### ad-struktur.ps1

```powershell
Get-ADGroupMember dl-lager-rw | Select-Object Name
Get-ADPrincipalGroupMembership test-hr | Select-Object Name
```

`dl-lager-rw` ska innehålla `gg-lager` och `gg-ekonomi`. `test-hr` ska vara med i `Domain Users`, `gg-hr` och `gg-anstallda`.

### fildelning.ps1

```powershell
icacls C:\Fildelning\HR
```

`Users` ska saknas, ingen rad ska vara ärvd (`(I)`), och `SOST\dl-hr-rw` ska ha `(OI)(CI)(M)`.

Prova behörigheterna från en klient i produktionsnätet. Klienten måste köra Windows Pro, Education eller Enterprise och vara med i domänen enligt steg 4 i [Fildelning.md](../reference/Fildelning.md). Logga in på klienten som `SOST\test-hr`, med lösenordet du angav i `ad-struktur.ps1`, och kontrollera grupperna:

```powershell
whoami /groups | findstr /i "gg- dl-"
```

`whoami /groups` ska visa `gg-hr`, `gg-anstallda`, `dl-hr-rw` och `dl-gemensamt-ro`.

Prova sedan att läsa och skriva. Testet visar NEKAD bara när behörigheten saknas. Andra fel, till exempel en delning som inte finns, visas som FEL med felmeddelandet. Skrivprovet använder ett unikt filnamn och skriver aldrig över en befintlig fil:

```powershell
foreach ($d in 'HR','Ekonomi','Ledning','IT','Lager','Gemensamma dokument') {
    try { Get-ChildItem "\\SRV-01-DC\$d" -ErrorAction Stop | Out-Null; "$d : läs OK" }
    catch [System.UnauthorizedAccessException] { "$d : NEKAD" }
    catch { "$d : FEL - $($_.Exception.Message)" }
}
$fil = "prov-$env:USERNAME-$(Get-Date -Format yyyyMMddHHmmss).txt"
foreach ($d in 'HR','Gemensamma dokument') {
    try { 'prov' | Out-File "\\SRV-01-DC\$d\$fil" -NoClobber -ErrorAction Stop
          Remove-Item "\\SRV-01-DC\$d\$fil"; "$d : skriv OK" }
    catch [System.UnauthorizedAccessException] { "$d : skriv NEKAD" }
    catch { "$d : skriv FEL - $($_.Exception.Message)" }
}
```

HR och Gemensamma dokument ska gå att läsa, bara HR att skriva i, och de andra delningarna ska nekas.

Är klienten inte med i domänen, anslut till delningen med testkontot först. `*` gör att lösenordet frågas efter:

```powershell
net use \\SRV-01-DC\HR /user:SOST\test-hr *
```

Windows använder sedan samma inloggning mot alla delningar på servern, så läs- och skrivproven körs som `test-hr`. `whoami /groups` visar däremot kontot som är inloggat på klienten och gäller inte i det fallet. Koppla bort testanslutningen efteråt:

```powershell
net use \\SRV-01-DC\HR /delete
```

### losenordspolicy.ps1

```powershell
Get-ADUserResultantPasswordPolicy test-lager | Select-Object Name
```

Svaret ska vara `pso-lager`.

### minsta-rattighet.ps1

```powershell
secedit /export /cfg C:\skript\rattigheter.inf /areas USER_RIGHTS | Out-Null
Select-String 'SeInteractiveLogonRight|SeDenyInteractiveLogonRight|SeDenyRemoteInteractiveLogonRight' C:\skript\rattigheter.inf |
    ForEach-Object Line
Remove-Item C:\skript\rattigheter.inf
```

`SeDenyInteractiveLogonRight` och `SeDenyRemoteInteractiveLogonRight` ska innehålla `gg-anstallda` och Guests (`S-1-5-32-546`). `SeInteractiveLogonRight` ska bara innehålla Administrators (`S-1-5-32-544`) och ENTERPRISE DOMAIN CONTROLLERS (`S-1-5-9`).

### startsida.ps1

```powershell
Get-GPInheritance -Target "OU=Datorer,OU=SkamtSidoTransport,DC=sost,DC=local" |
    Select-Object -ExpandProperty GpoLinks | Select-Object DisplayName, Enabled
```

`Klienter - Startsida` ska finnas med och vara påslagen.

GPO:n gäller bara datorer i OU:n `Datorer`. Kontrollera var klienten ligger. Byt `KLIENT-01` mot klientens namn:

```powershell
Get-ADComputer KLIENT-01 | Select-Object DistinguishedName
```

Ligger klienten i `CN=Computers`, flytta den till `Datorer`:

```powershell
Get-ADComputer KLIENT-01 | Move-ADObject -TargetPath "OU=Datorer,OU=SkamtSidoTransport,DC=sost,DC=local"
```

Starta om klienten och kör sedan där:

```powershell
gpupdate /force
gpresult /r /scope computer
```

`Klienter - Startsida` ska stå under *Applied Group Policy Objects*. Står den där men startsidan inte visas, kontrollera nginx på SRV-02-LNX med [felsok-nginx.md](felsok-nginx.md).

### Omkörning

Skripten ska tåla att köras om. Kör alla fem en gång till i samma ordning och räkna sedan:

```powershell
(Get-ADUser -Filter "Name -like 'Test*'").Count                  # 5
(Get-ADFineGrainedPasswordPolicy -Filter *).Count                # 5
(Get-GPO -All | Where-Object DisplayName -like 'CIS*').Count     # 1
(Get-GPO -All | Where-Object DisplayName -eq 'Klienter - Startsida').Count   # 1
(Get-SmbShare | Where-Object Path -like 'C:\Fildelning\*').Count   # 6
(Get-ADGroup -Filter "Name -like 'gg-*' -or Name -like 'dl-*'").Count   # 12
```

Inget skript ska ge fel. `ad-struktur.ps1` frågar inte efter lösenord, eftersom testanvändarna redan finns.

## Det här gör skripten inte

Gör de här stegen för hand efter skripten:

- Skapa OU:n `Tjänstekonton`. Backupguiden skapar `backupuser` där.
- Skapa adminkontona `adm-<namn>`, se [least-privilege.md](../reference/least-privilege.md).
- Kör `redircmp` så att nya datorer hamnar i `Datorer` i stället för `CN=Computers`.
- Sätt behörigheterna på huvudmappen `C:\Fildelning`.

## Resultat

SRV-01-DC 2026-11-30: domänkontrollant för `sost.local` med AD DS och DNS, utan projektets OU:er, grupper och delningar. Alla fem skripten kördes utan fel. En andra körning gav inga fel och inga dubbletter.

Klienttestet som test-hr och kontrollen av startsidan på KLIENT-01 kördes igen 2026-12-01.

### ad-struktur.ps1

OU-strukturen följer [OU.md](../reference/OU.md), med nivån `Användare` under `SkamtSidoTransport`.

![OU-strukturen och de globala grupperna i ADUC](bilder/skript-02-ou-struktur.png)

| Grupp | Medlemmar |
|---|---|
| `dl-ekonomi-rw` | `gg-ekonomi` |
| `dl-gemensamt-ro` | `gg-anstallda` |
| `dl-hr-rw` | `gg-hr` |
| `dl-it-rw` | `gg-it` |
| `dl-lager-rw` | `gg-ekonomi`, `gg-lager` |
| `dl-ledning-rw` | `gg-ledning` |
| `gg-anstallda` | Test Ekonomi, Test HR, Test IT, Test Lager, Test Ledning |
| `gg-<avdelning>` | Avdelningens testanvändare |

### fildelning.ps1

`C:\Fildelning\HR`: arvet är brutet, `Users` saknas och `dl-hr-rw` har Modify. SYSTEM, Administrators och CREATOR OWNER finns kvar.

![Behörigheterna på C:\Fildelning\HR](bilder/skript-03-fildelning-hr.png)

`C:\Fildelning\Gemensamma dokument`: `SOST\dl-gemensamt-ro:(OI)(CI)(RX)`, alltså läsa. Inga ärvda rader och inget `Users`.

![icacls för C:\Fildelning\Gemensamma dokument](bilder/skript-04-gemensamma-dokument.jpg)

Från KLIENT-01, inloggad som `SOST\test-hr`. `whoami /groups` visar HR:s grupper: `gg-hr`, `gg-anstallda`, `dl-hr-rw` och `dl-gemensamt-ro`.

![whoami /groups som test-hr på KLIENT-01](bilder/skript-05-whoami-groups.png)

Åtkomsten till delningarna:

| Delning | Läsa | Skriva |
|---|---|---|
| HR | OK | OK |
| Gemensamma dokument | OK | Nekad |
| Ekonomi, Ledning, IT, Lager | Nekad | – |

![Läs- och skrivprov mot delningarna som test-hr](bilder/skript-06-klienttest-test-hr.png)

### losenordspolicy.ps1

Default Domain Policy: minst 14 tecken, komplexitet på, 24 lösenord i historiken, lösenordsålder 1–100 dagar, utlåsning i 30 minuter efter 5 försök, räknaren nollställs efter 15 minuter.

| PSO | Precedence | Kopplad till |
|---|---|---|
| `pso-ledning` | 10 | `gg-ledning` |
| `pso-it` | 20 | `gg-it` |
| `pso-ekonomi` | 30 | `gg-ekonomi` |
| `pso-hr` | 40 | `gg-hr` |
| `pso-lager` | 50 | `gg-lager` |

### minsta-rattighet.ps1

`CIS - Least Privilege DC` är länkad till Domain Controllers med länkordning 1, före Default Domain Controllers Policy, och finns under *Applied Group Policy Objects* i `gpresult`.

![Utdata från minsta-rattighet.ps1](bilder/skript-07-minsta-rattighet.png)

Rättigheterna som domänkontrollanten använder, exporterade med `secedit`:

```text
SeInteractiveLogonRight = *S-1-5-32-544,*S-1-5-9
SeDenyInteractiveLogonRight = gg-anstallda,*S-1-5-32-546
SeDenyRemoteInteractiveLogonRight = gg-anstallda,*S-1-5-32-546
```

![Användarrättigheterna på SRV-01-DC, exporterade med secedit](bilder/skript-08-rattigheter-dc.jpg)

### startsida.ps1

`Klienter - Startsida` är länkad till `OU=Datorer,OU=SkamtSidoTransport,DC=sost,DC=local` med alla åtta Edge-värden, `RestoreOnStartupURLs\1` och `Run\1` enligt [startsida-gpo.md](startsida-gpo.md).

![Utdata från startsida.ps1](bilder/skript-09-startsida.png)

Före flytten låg KLIENT-01 i `CN=Computers`, där GPO:n inte når den:

![Get-GPInheritance och Get-ADComputer före flytten](bilder/skript-10-klient-fore-flytt.png)

Efter `Move-ADObject` till `Datorer`, omstart och `gpupdate /force` visar `gpresult` att `Klienter - Startsida` tillämpas på KLIENT-01:

![gpresult på KLIENT-01 efter flytten](bilder/skript-11-gpresult-klient.png)

### Omkörning

Efter den andra körningen av alla fem skripten:

| Kontroll | Antal |
|---|---|
| Testanvändare | 5 |
| PSO:er | 5 |
| GPO:er som börjar med `CIS` | 1 |
| GPO:n `Klienter - Startsida` | 1 |
| Delningar i `C:\Fildelning` | 6 |
| gg- och dl-grupper | 12 |

`ad-struktur.ps1` frågade inte efter lösenord, eftersom testanvändarna fanns.

![Räkningen efter andra körningen](bilder/skript-12-omkorning.png)

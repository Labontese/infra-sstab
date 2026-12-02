# Felsökningslogg

Logg över verkliga problem som teamet stött på under installation, konfiguration och drift (kursmål 7). Varje post beskriver problemet och åtgärden med systematisk felsökningsmetodik.

## Mall för nya poster

```markdown
### Kort rubrik för problemet

1. **Symptom:** Felmeddelande eller felaktigt beteende som upptäcktes.
2. **Hypotes:** Vad antogs vara orsaken till felet?
3. **Felsökningssteg / Test:** Kommandon och verktyg som användes för att testa hypotesen.
4. **Grundorsak:** Den faktiska orsaken bakom felet.
5. **Åtgärd:** Vad som gjordes för att lösa problemet.
6. **Verifiering:** Hur lösningen testades och bekräftades.
```

---

## Loggade incidenter

### Klient kan inte ansluta till domänen sost.local (DNS)

1. **Symptom:**
   Felmeddelande vid anslutning till domänen:
   > *"An Active Directory Domain Controller for the domain 'sost.local' could not be contacted."*

2. **Hypotes:**
   - **Hypotes 1:** Domänkontrollanten (192.168.50.10) är inte igång eller nåbar.
   - **Hypotes 2:** Klienten frågar fel DNS-server (t.ex. routern eller 8.8.8.8) som inte känner till den lokala zonen `sost.local`.

3. **Felsökningssteg / Test:**
   - **Pinga DC:**
     ```powershell
     ping 192.168.50.10
     ```
     *Resultat:* Svar erhölls. Nätverket fungerar.
   - **Kontrollera DNS:**
     ```powershell
     Get-NetIPConfiguration
     ```
     *Resultat:* DNS-servern stod på routern (`192.168.50.1`) istället för DC (`192.168.50.10`).

4. **Grundorsak:**
   Klienten saknade pekare till domänkontrollanten som primär DNS och kunde därför inte hitta `sost.local`.

5. **Åtgärd:**
   - Kontrollera nätverkskortets namn:
     ```powershell
     Get-NetAdapter
     ```
   - Sätt DNS till DC:ns IP (använd namnet från steget ovan):
     ```powershell
     Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "192.168.50.10"
     ```

6. **Verifiering:**
   - Testa namnuppslagning:
     ```powershell
     Resolve-DnsName sost.local
     ```
     *Resultat:* Svarade med `192.168.50.10`.
   - Anslut klienten till domänen:
     ```powershell
     Add-Computer -DomainName "sost.local" -Credential (Get-Credential) -Restart
     ```
     *Resultat:* Datorn anslöts och startade om utan fel.


### IT-delningen nekar filskapande

**Datum** 2026-11-26

1. **Symptom** – Första körningen av `testa-delningar.sh` från `SRV-02-LNX` visade **FEL** när `test-it` försökte skriva i IT-delningen. [Testa fildelning från Linux](https://github.com/Labontese/infra-sstab/blob/12828fa132e2753d7177e4ff837e2275fa850a89/docs/how-to/test-fildelning-fran-linux.md)

   ![Första körningen visar FEL för skrivtestet i IT](bilder/active-directory/fildelning-script-inte-fungerar.png)

2. **Hypotes** – Gruppen `dl-it-rw` saknade skrivrätt på SMB-delningen eller på IT-mappen.

3. **Felsökning** – Ett test med `smbclient` visade att `test-it` kunde lista filer i IT. Uppladdningen av en provfil gav `NT_STATUS_ACCESS_DENIED`. Efter att **Change** lades till på SMB-delningen nekades uppladdningen fortfarande. En kontroll med `Get-Acl` visade att gruppen bara hade **ReadAndExecute** på IT-mappen.

4. **Grundorsak** – `dl-it-rw` hade läsbehörighet på båda nivåerna. SMB-delningen gav **Read** och IT-mappens NTFS-behörighet gav **ReadAndExecute**.

5. **Åtgärd** – `SOST\dl-it-rw` fick **Change** på SMB-delningen och **Modify** på IT-mappen.

   **SMB-delningen före och efter**

   | Före – Read | Efter – Read och Change |
   | --- | --- |
   | ![SMB före ändringen med bara Read](bilder/active-directory/felsokning-permission-it.png) | ![SMB efter ändringen med Read och Change](bilder/active-directory/felsokning-ratt-permission-1.png) |

   **NTFS efter ändringen**

   **Modify** gäller för mappen, undermappar och filer. Rutan som begränsar arvet till närmaste nivå är avmarkerad.

   ![NTFS efter ändringen med Modify och arv till undermappar](bilder/active-directory/felsokning-ratt-permission.png)

6. **Verifiering** – `test-it` kunde ladda upp provfilen. När skriptet kördes igen visade alla 12 kontroller **OK**.

### Den nattliga backupen misslyckades

**Datum** 2026-12-01

1. **Symptom** – På morgonen visade `Get-WBSummary` på SRV-01-DC att den senaste lyckade backupen var natten till 30/11. Backupen kl. 03:00 natten till 1/12 hade misslyckats, och arkivskriptet på SRV-02-LNX hade ingen ny backup att arkivera.

   ```powershell
   Get-WBSummary | Select-Object LastSuccessfulBackupTime, LastBackupResultHR, NextBackupTime
   ```

2. **Hypotes** – Backupen loggar in på `\\192.168.50.50\backups` med kontot `backupuser`, som finns på två ställen: i AD och som Samba-användare på SRV-02-LNX ([backupguiden](../how-to/how-to-backup-windows-server.md)). Om lösenorden skiljer sig mellan de två kan backupen inte logga in, trots att båda kontona finns.

3. **Felsökning** – Säkerhetsloggen på SRV-01-DC hade händelse 4625 (misslyckad inloggning, fel lösenord) för `backupuser` vid tiden för backupen:

   ```powershell
   Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddDays(-1)} |
       Where-Object { $_.Message -match 'backupuser' } | Select-Object TimeCreated -First 5
   ```

   Sambas logg på SRV-02-LNX visade däremot inga fel för `backupuser`, och delningen svarade som vanligt. Nätverket och Samba fungerade alltså. Felet låg i lösenordet som backupen använde.

4. **Grundorsak** – Kontot hade olika lösenord i AD och i Samba. Ett av dem hade bytts utan att det andra byttes samtidigt.

5. **Åtgärd** – Samma lösenord sattes på båda ställena, och schemat lades upp igen med det nya lösenordet enligt avsnittet om schemalagd backup i [backupguiden](../how-to/how-to-backup-windows-server.md):

   ```powershell
   Set-ADAccountPassword backupuser -Reset
   ```

   ```bash
   sudo smbpasswd backupuser
   ```

6. **Verifiering** – Backupen natten till 2/12 lyckades (03:00–04:50), och `Get-WBSummary` visade den nya tiden som senaste lyckade backup. Arkivskriptet kl. 07:00 arkiverade backupen och kontrollerade den mot källan utan fel.

**Lärdom** – Ett tjänstekonto som finns på två ställen måste bytas på båda samtidigt. Det står nu som en vanlig orsak i [rutinen för backup](../how-to/rutin-backup.md#vid-misslyckad-backup).

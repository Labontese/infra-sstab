### [07.10.26] - Skapade filerna CHANGELOG.md, hardening-gudie.md, incident-playbook.md, .gitignore (vi la in .pcap.key och secrets) samt skapade mappen docs

### [14.10.26] - Tog bort all dokumentation om test-sstab, skapade docs/how-to/git-arbetssatt.md med teamets Git-arbetssätt (feature branches, PR + peer review, spårbara bidrag) och fyllde i den med bra-att-ha git/gh-kommandon. Vi lade också till 4 mappar i docs mappen: explanation, how-to, reference och tutorial. Vi har påbörjat dokumentation av nedladning av Ubuntu osv.

### [04.11.26] - Skapade docs/reference/losenordspolicy.md med lösenords- och utlåsningspolicy enligt CIS Benchmark för Windows Server 2025 (kapitel 1 Account Policies): PSO:n Anställd Lager för gruppen Lager.

### [04.11.26] - Skapade docs/reference/least-privilege.md med minsta rättighet enligt CIS kapitel 2.2 (GPO för domänkontrollanten, gruppen Anställda, delegering till IT). Lade till Default Domain Policy i losenordspolicy.md. SRV-02-LNX används bara för backup.

### [10.11.26] - Uppdaterade dokumentationen för Active Directory och skapade docs/reference/Fildelning.md med avdelningarnas mappar och behörigheter.

### [12.11.26] - Skapade docs/how-to/how-to-backup-windows-server.md: backup av SRV-01-DC till SRV-02-LNX med Windows Server Backup och återställning.

### [18.11.26] - Delade in docs/ enligt Diátaxis och rättade tutorials/001.md för Ubuntu Server. UFW-reglerna följer minsta rättighet. En branch per uppgift i git-arbetssatt.md, PR-mall och gemensam AI-logg (kursmål 13).

### [23.11.26] - Backupschemat, OU:er och grupper enligt behörighetsmatrisen, arkivskriptet scripts/linux/arkivera-backup.sh och gruppnamn utan å, ä och ö.

### [25.11.26] - Flyttade härdningsguiderna till docs/how-to/hardening/. Härdning av Windows-brandväggen på SRV-01-DC, DHCP i backupen och rutinen för backup (rutin-backup.md).

### [26.11.26] - Startsida för nginx på SRV-02-LNX och en GPO som öppnar den i Edge. Nya skärmbilder från sost.local och klienttest av brandväggen.

### [27.11.26] - Felsökningsloggen med DNS-fallet, fildelning från Linux och skripten för AD, fildelning, minsta rättighet och lösenordspolicy i scripts/windows/.

### [30.11.26] - Incident-playbook, rollen för SRV-02-LNX, AI-logg för hela teamet och felsökningen av IT-delningen.

### [01.12.26] - Stängde av onödiga tjänster och portar, återställning av AD (System State) provad i testmiljön, backupstrategin i docs/explanation/ och en how-to för att bygga upp AD med skripten.

### [02.12.26] - Samlad säkerhetschecklista för båda servrarna, schemaläggning och återställning för arkivskriptet, autoinstall för SRV-02-LNX och guiden för att testa fildelningen från Linux. Teamet beslutade om kopian utanför SRV-02-LNX (3-2-1): en krypterad kopia med objektlås i molnlagring i en annan region. Backup av konfigurationen på SRV-02-LNX lämnas som känd lucka. Tog bort test.txt, länkade rutinen för backup från README, rättade länkarna och arkivets storlek i den och rättade kursmålet för Git till 16 i git-arbetssatt.md. La in backupen som misslyckades natten till 1/12 i felsökningsloggen och olika lösenord i AD och Samba som vanlig orsak i rutinen för backup.

# Förklaring: Varför backupen är byggd som den är

Den här sidan förklarar valen bakom backupen av SRV-01-DC: vad den skyddar mot, vilka alternativ som fanns och vad valen kostar. Kommandon och steg finns i [Backup av SRV-01-DC](../how-to/how-to-backup-windows-server.md), den dagliga kontrollen i [Rutin: backup och återställning](../how-to/rutin-backup.md) och vad IT gör vid en incident i [Incident-playbook](../incident-playbook.md).

**Vad backupen skyddar mot.** Fyra hot styr valen:

| Hot | Exempel | Skydd i dag |
|---|---|---|
| Diskfel eller trasig server | Disken i SRV-01-DC går sönder | Backupen ligger på en annan server, SRV-02-LNX |
| Raderade eller ändrade filer | En anställd raderar en mapp i `C:\Fildelning` | Återställning av en mapp, uppmätt till 25 sekunder |
| Felkonfiguration | En GPO förstörs, eller användare raderas i AD | Återställning av System State, uppmätt till cirka 1 timme |
| Ransomware | Filerna på SRV-01-DC och i backupdelningen krypteras | Arkivet på SRV-02-LNX, som Windows inte når |

Det som inte skyddas i dag står under [Det som saknas](#det-som-saknas).

**Ett dygns RPO räcker.** Backupen tas varje natt kl. 03:00, så i värsta fall försvinner en arbetsdag. Tätare backuper hade krävt fler körningar under arbetstid. En hel backup tar cirka 1,5 timme, främst för att System State består av drygt 153 000 filer, så den passar bäst på natten.

**RTO beror på vad som ska återställas.** En mapp är tillbaka på under en minut och AD på cirka 1 timme. Båda är uppmätta vid återställningsprov, se [Backup av SRV-01-DC](../how-to/how-to-backup-windows-server.md) och [Återställningsmål](../incident-playbook.md#återställningsmål). För en hel server finns inget mål, eftersom backupen inte innehåller hela servern (se nedan).

**Windows Server Backup och Samba i stället för något annat verktyg.** Windows Server Backup (WSB) ingår i Windows Server, kostar inget extra och kan ta en konsekvent backup av System State med AD, DNS och SYSVOL. Det kan inte en vanlig filkopiering som `robocopy`, och utan System State går AD inte att återställa. Kommersiella verktyg som Veeam gör mer, men kostar licenser och är mer att lära sig för en IT-avdelning på några personer. Målet blev en Samba-delning på SRV-02-LNX, som redan fanns i miljön. Den har ett annat operativsystem än domänkontrollanten, kräver SMB3 med kryptering och tar bara emot trafik från SRV-01-DC ([UFW](../how-to/hardening/ufw.md)).

**Ett konto med minsta rättighet.** WSB skriver till delningen med kontot `backupuser`, som är med i Backup Operators och inte i Domain Admins. Kontot kan ta och återställa backuper men inte administrera domänen.

**Ett arkiv som inte delas ut.** WSB skriver över förra backupen när målet är en nätverksdelning, så delningen innehåller bara den senaste natten. Arkivskriptet på SRV-02-LNX packar därför varje ny backup till `/srv/samba/arkiv` och sparar de senaste fem arkiven (`SPARA=5` i [arkivskriptet](../../scripts/linux/arkivera-backup.sh)). Arkivet ägs av root och delas inte ut. Om ett angrepp tar över SRV-01-DC och `backupuser` kan angriparen kryptera delningen, men inte arkivet. Fem dygn räcker för att upptäcka ett angrepp som börjar en fredag först på måndagen. Fler dygn kräver mer disk, eftersom varje arkiv är cirka 7 GB. Vid ransomware ska arkiveringen stoppas direkt, annars ersätts de rena arkiven med krypterade ([Misstänkt intrång eller ransomware](../incident-playbook.md#misstänkt-intrång-eller-ransomware)).

**En nattlig backup och separata avdelningsjobb.** Den nattliga backupen är grunden: den tar System State, alla avdelningsmappar och DHCP-databasen i samma körning. [Separata backupscheman](../tutorials/separata-backupscheman.md) beskriver dessutom ett eget jobb per avdelning på kvällen, som läggs i en egen undermapp i delningen. Ett fel i ett avdelningsjobb drabbar bara den avdelningen, och en enskild avdelning kan återställas utan att röra den stora backupen. Jobben körs som kopiebackuper (`-vssCopy`), så de påverkar inte den nattliga backupen. Priset är fler jobb att övervaka. Avdelningsjobben är ett tillägg och inte provade i drift, så den nattliga backupen är den som räknas i RPO och RTO.

## Det som saknas

**En kopia utanför SRV-02-LNX (3-2-1).** Regeln 3-2-1 säger tre kopior, på två olika medier, varav en på en annan plats. I dag finns originalet på SRV-01-DC och backupen och arkivet på samma disk i SRV-02-LNX. Går SRV-02-LNX sönder, eller brinner serverrummet, försvinner alla backuper samtidigt.

Förslag, som teamet behöver besluta om: SRV-02-LNX skickar efter arkiveringen varje natt en krypterad kopia av det senaste arkivet till molnlagring i en annan region, med versionshantering och objektlås i läget *compliance*. I det läget kan en kopia inte raderas eller skrivas över under en bestämd tid, inte ens av kontot som laddade upp den. Det skyddar mot både brand och ransomware som tar över SRV-02-LNX. Alternativen var:

| Alternativ | Varför inte |
|---|---|
| Extern USB-disk som tas hem | Billig och helt frånkopplad, men kräver att någon byter disk varje vecka. Glöms det bort finns ingen kopia |
| En server på en annan plats | Kräver en andra lokal med egen server och eget nätverk, vilket kostar mer än molnlagringen |
| En kopia på SRV-01-DC | Samma serverrum och samma angripare som originalet |

Kopian till molnet är inte byggd i testmiljön, eftersom den kräver ett konto hos en molnleverantör ([#38](https://github.com/Labontese/infra-sstab/issues/38)).

**Hela servern (bare metal).** Backupen innehåller System State och utvalda mappar, inte hela SRV-01-DC. Startar inte servern alls måste Windows installeras om innan något kan återställas. En backup av hela servern hade tagit mer plats på SRV-02-LNX, och de vanligaste felen, raderade filer och förstörd AD, går att återställa utan den. Se [Kända luckor](../incident-playbook.md#kända-luckor).

**Konfigurationen på SRV-02-LNX.** Inställningarna för Samba, UFW, nätverket och arkivskriptet ingår inte i någon backup. Om servern går sönder byggs den upp igen från dokumentationen ([#52](https://github.com/Labontese/infra-sstab/issues/52)).

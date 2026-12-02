# How-to: Installera SRV-02-LNX med autoinstall

Installera SRV-02-LNX i VirtualBox utan manuella val. Resultatet är samma server som efter [tutorials/001.md](../tutorials/001.md): servernamn, partitioner, statisk IP, OpenSSH, nginx med företagets startsida och Samba.

Filer: [`scripts/linux/autoinstall/user-data`](../../scripts/linux/autoinstall/user-data) och [`scripts/linux/autoinstall/meta-data`](../../scripts/linux/autoinstall/meta-data). Adresser enligt [IP-adressplanen](../reference/ip-plan.md).

**Förutsättningar:**

- VirtualBox 7 på värddatorn.
- ISO för Ubuntu Server 26.04.1 LTS (`ubuntu-26.04.1-live-server-amd64.iso`).
- Linux-terminal på värddatorn, eller WSL på Windows.
- NAT-nätverket `192.168.50.0/24` i VirtualBox enligt [001.md avsnitt 1](../tutorials/001.md#1-förbered-nätverket-endast-virtuell-maskin).
- SRV-01-DC igång på `192.168.50.10` och löser externa namn. Installationen hämtar paket och startsidan via SRV-01-DC:s DNS.

> **Varning:** Installationen raderar den största disken i VM:en utan bekräftelse.

## 1. Bygg seed.iso

Kör i Linux-terminalen eller WSL. Bygg i en egen katalog utanför repot, så att lösenordshashen aldrig checkas in.

1. Hämta filerna:
```
git clone https://github.com/Labontese/infra-sstab.git
mkdir -p ~/seed-srv-02-lnx
cp infra-sstab/scripts/linux/autoinstall/user-data infra-sstab/scripts/linux/autoinstall/meta-data ~/seed-srv-02-lnx/
cd ~/seed-srv-02-lnx
```
2. Sätt lösenordet för `sstadmin`. Ange lösenordet två gånger:
```
HASH=$(openssl passwd -6)
sed -i "s|HASH_ERSATTS_VID_BYGGE|$HASH|" user-data
grep -c HASH_ERSATTS_VID_BYGGE user-data
```
Förväntat: `0`.

3. Bygg ISO:n:
```
sudo apt update && sudo apt install -y cloud-image-utils
cloud-localds seed.iso user-data meta-data
```
4. WSL: kopiera `seed.iso` till Windows:
```
cp seed.iso /mnt/c/Users/<användare>/Downloads/
```
5. Radera `user-data` med hashen när installationen är verifierad:
```
rm ~/seed-srv-02-lnx/user-data
```

## 2. Skapa VM:en

**Machine > New**. Lämna **ISO Image** tomt.

| Inställning | Värde |
| --- | --- |
| Name | `SRV-02-LNX` |
| Type / Version | Linux / Ubuntu (64-bit) |
| Base Memory | 2048 MB |
| Processors | 2 |
| Enable EFI | På |
| Hard Disk | Ny VDI, minst 25 GB |

## 3. Koppla ISO, seed.iso och nätverk

**Settings** på `SRV-02-LNX`:

1. **System > Motherboard > Boot Order**: **Optical** överst, sedan **Hard Disk**.
2. **Storage**: välj den tomma optiska enheten > skivikonen > **Choose a disk file** > `ubuntu-26.04.1-live-server-amd64.iso`.
3. **Storage**: markera samma controller > **Adds optical drive** > **Add** > `seed.iso`.
4. **Network > Adapter 1**: **Attached to: NAT Network**, nätet `192.168.50.0/24`. **Advanced > Adapter Type: Intel PRO/1000 MT Desktop (82540EM)**. Adapter 2–4 avstängda.
5. **OK**.

Kontroll i **Storage**: två optiska enheter, Ubuntu-ISO:n och `seed.iso`.

## 4. Installera

1. Starta VM:en.
2. Välj **Try or Install Ubuntu Server**.
3. Vid `Continue with autoinstall? (yes|no)`: skriv `yes` och tryck Enter.
4. Installationen körs utan fler val. VM:en stängs av när den är klar.

## 5. Ta bort installationsmedia

1. **Settings > Storage**: markera Ubuntu-ISO:n > skivikonen > **Remove Disk from Virtual Drive**. Gör samma sak för `seed.iso`.
2. Starta VM:en och logga in som `sstadmin`.

## 6. Verifiera

| Kontroll | Kommando | Förväntat resultat |
| --- | --- | --- |
| Servernamn | `hostnamectl` | `Static hostname: srv-02-lnx` |
| Firmware | `ls /sys/firmware/efi` | Katalogen finns |
| Partitioner | `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS` | `/boot/efi` 1G vfat, `/boot` 1G ext4, `/var` 10G ext4, `/tmp` 2G ext4, `/` resten ext4 |
| IP-adress | `ip -br addr` | `enp0s3  UP  192.168.50.50/24` |
| Gateway | `ip route` | `default via 192.168.50.1 dev enp0s3` |
| DNS | `resolvectl dns enp0s3` | `192.168.50.10` |
| Netplan | `sudo ls -l /etc/netplan/` och `sudo cat /etc/netplan/50-cloud-init.yaml` | `-rw-------`, statisk `192.168.50.50/24`, gateway `192.168.50.1`, DNS `192.168.50.10` |
| cloud-init nätverk | `cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` | `network: {config: disabled}` |
| Tjänster | `systemctl is-active nginx smbd` och `systemctl is-enabled nginx smbd` | `active` och `enabled` för båda |
| Webbserver | `curl -I http://localhost` | `HTTP/1.1 200 OK` |
| Startsida | `curl -s http://localhost \| grep '<title>'` | `<title>Team Banananans</title>` |
| SSH | `ssh sstadmin@192.168.50.50` från annan dator i `192.168.50.0/24` | Inloggning lyckas |

Konfigurera därefter:

1. [UFW](hardening/ufw.md)
2. [SSH](hardening/ssh.md)
3. [Automatiska säkerhetsuppdateringar](hardening/autouppdateringar.md)
4. [Backupdelningen, avsnitt 2](how-to-backup-windows-server.md#2-genomförande-på-srv-02-lnx)

## 7. Felsökning

| Symptom | Åtgärd |
| --- | --- |
| Installern visar språkvalet och väntar på val | `seed.iso` är inte ansluten. Kontrollera avsnitt 3 steg 3. Bygg om med `cloud-localds` om filen är skapad på annat sätt |
| Installern avbryts direkt med fel i autoinstall-konfigurationen | YAML-fel i `user-data`. Indrag med två mellanslag per nivå, inga tabbar. Bygg om `seed.iso` |
| Installationen stannar vid disken | Disken är mindre än 25 GB |
| Installationen avbryts vid paket eller `late-commands` | SRV-01-DC nås inte eller löser inte externa namn. Kör `Resolve-DnsName raw.githubusercontent.com` på SRV-01-DC |
| VM:en startar inte från disken efter installationen | **Enable EFI** är avstängt. Slå på det och installera om |
| Ingen IP-adress efter installationen | Nätverkskortet heter inte `enp0s3`. Kontrollera adaptertypen i avsnitt 3 steg 4 och att bara Adapter 1 är aktiv |
| Inloggning som `sstadmin` misslyckas | Hashen ersattes inte. Gör om avsnitt 1 och installera om |

Loggar på den installerade servern: `/var/log/installer/`. Använd konfiguration: `/var/log/installer/autoinstall-user-data`.

## 8. Avvikelser från manuell installation

| Område | 001.md | Autoinstall |
| --- | --- | --- |
| Firmware | BIOS eller UEFI | UEFI |
| Diskval | Manuellt, med bekräftelse | Största disken, utan bekräftelse |
| Nätverk under installationen | DHCP. Statisk IP sätts efter första inloggningen | Statisk IP från start. Kräver att SRV-01-DC svarar på DNS |
| Språk, tangentbord, tidszon | Väljs i installern | `en_US.UTF-8`, `se`, `Europe/Stockholm` |
| Adminkonto | Väljs i installern | `sstadmin` |
| nginx, Samba och startsida | Installeras efter första inloggningen. Startsidan kopieras från en lokal klon av repot | Installeras under installationen. Startsidan hämtas från `main` på GitHub |
| Uppdateringar | Installerns standardval | Säkerhetsuppdateringar under installationen |
| Efter installationen | **Reboot Now** | VM:en stängs av. Installationsmedia tas bort manuellt |

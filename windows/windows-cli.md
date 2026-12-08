# 🪟 PRINCIPALES COMMANDES WINDOWS (CMD & PowerShell)

Mémo des commandes essentielles pour l'administration, le diagnostic et le dépannage sous Windows Workstation et Windows Server.

---

## 1. Informations Système & Matériel

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Afficher la configuration complète du système | `systeminfo` | `Get-ComputerInfo` |
| Afficher le nom de l'hôte | `hostname` | `$env:COMPUTERNAME` |
| Afficher la version exacte de Windows | `ver` | `(Get-CimInstance Win32_OperatingSystem).Version` |
| Afficher l'utilisateur connecté et ses groupes/SID | `whoami /all` | `whoami /all` |
| Lister les variables d'environnement | `set` | `Get-ChildItem Env:` |
| Afficher le numéro de série (BIOS) | `wmic bios get serialnumber` | `(Get-CimInstance Win32_BIOS).SerialNumber` |
| Redémarrer immédiatement la machine | `shutdown /r /t 0` | `Restart-Computer -Force` |
| Arrêter immédiatement la machine | `shutdown /s /t 0` | `Stop-Computer -Force` |

---

## 2. Navigation, Fichiers & Dossiers

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Lister le contenu d'un répertoire (fichiers cachés inclus) | `dir /a` | `Get-ChildItem -Force` |
| Changer de répertoire | `cd C:\Chemin` | `Set-Location C:\Chemin` |
| Créer un dossier (avec arborescence) | `mkdir C:\Dossier\SousDossier` | `New-Item -Path "C:\Dossier\SousDossier" -ItemType Directory` |
| Supprimer un fichier | `del fichier.txt` | `Remove-Item fichier.txt` |
| Supprimer un dossier et son contenu sans confirmation | `rmdir /s /q C:\Dossier` | `Remove-Item C:\Dossier -Recurse -Force` |
| Copier un fichier | `copy source.txt dest.txt` | `Copy-Item source.txt dest.txt` |
| Copie avancée / synchronisation de répertoires | `robocopy C:\Src D:\Dst /MIR` | `robocopy C:\Src D:\Dst /MIR` |
| Rechercher une chaîne de texte dans un fichier | `findstr /i "erreur" log.txt` | `Select-String -Path "log.txt" -Pattern "erreur"` |
| Afficher l'arborescence des dossiers | `tree /f` | `tree /f` |

---

## 3. Réseau & Diagnostic

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Afficher la configuration IP détaillée | `ipconfig /all` | `Get-NetIPConfiguration -Detailed` |
| Libérer et renouveler le bail DHCP | `ipconfig /release && ipconfig /renew` | `ipconfig /release; ipconfig /renew` |
| Vider le cache DNS local | `ipconfig /flushdns` | `Clear-DnsClientCache` |
| Tester la connectivité ICMP (Ping) | `ping -t 8.8.8.8` | `Test-Connection 8.8.8.8` |
| Tester l'ouverture d'un port TCP spécifique | *(Non natif)* | `Test-NetConnection -ComputerName dc01 -Port 389` |
| Tracer le chemin réseau vers une cible | `tracert domaine.local` | `Test-NetConnection domaine.local -TraceRoute` |
| Interroger un serveur DNS spécifique | `nslookup domaine.local 10.0.100.251` | `Resolve-DnsName domaine.local -Server 10.0.100.251` |
| Afficher les ports en écoute et PID associés | `netstat -ano` | `Get-NetTCPConnection -State Listen` |
| Afficher la table de routage | `route print` | `Get-NetRoute` |
| Afficher le cache ARP | `arp -a` | `Get-NetNeighbor` |

---

## 4. Processus & Services

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Lister les processus en cours | `tasklist` | `Get-Process` |
| Tuer un processus par son nom ou son PID | `taskkill /F /IM notepad.exe` | `Stop-Process -Name "notepad" -Force` |
| Lister tous les services et leur état | `sc query state= all` | `Get-Service` |
| Démarrer / Arrêter / Redémarrer un service | `net start Spooler` / `net stop Spooler` | `Restart-Service -Name "Spooler"` |
| Configurer un service en démarrage automatique | `sc config Spooler start= auto` | `Set-Service -Name "Spooler" -StartupType Automatic` |

---

## 5. Utilisateurs, Groupes & Permissions

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Lister les comptes utilisateurs locaux | `net user` | `Get-LocalUser` |
| Créer un utilisateur local | `net user AdminLoc MotDePasse! /add` | `New-LocalUser -Name "AdminLoc" -Password (ConvertTo-SecureString "MotDePasse!" -AsPlainText -Force)` |
| Ajouter un utilisateur au groupe Administrateurs | `net localgroup Administrateurs AdminLoc /add` | `Add-LocalGroupMember -Group "Administrateurs" -Member "AdminLoc"` |
| Afficher les droits NTFS d'un dossier | `icacls C:\Partage` | `Get-Acl C:\Partage \| Format-List` |
| Accorder le contrôle total NTFS à un groupe | `icacls C:\Partage /grant "GRP_COMPTA:(OI)(CI)F"` | *(Utiliser `icacls` pour la simplicité syntaxique)* |

---

## 6. Active Directory & Stratégies de Groupe (GPO)

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Forcer l'application immédiate des GPO | `gpupdate /force` | `gpupdate /force` |
| Générer un rapport HTML des GPO appliquées | `gpresult /h C:\rapport_gpo.html` | `Get-GPResultantSetOfPolicy -ReportType Html -Path C:\rapport_gpo.html` |
| Résumé rapide des GPO appliquées en console | `gpresult /r` | `gpresult /r` |
| Vérifier l'état de la réplication Active Directory | `repadmin /replsummary` | `Get-ADReplicationPartnerMetadata -Target *` |
| Forcer la synchronisation AD entre les DC | `repadmin /syncall /AdeP` | `Get-ADDomainController -Filter * \| ForEach-Object { Sync-ADObject -Object $_.DefaultPartition }` |
| Identifier les détenteurs des rôles FSMO | `netdom query fsmo` | `Get-ADDomain \| Select-Object InfrastructureMaster, RIDMaster, PDCEmulator` |
| Tester la santé globale du contrôleur de domaine | `dcdiag /v` | `dcdiag /v` |

---

## 7. Disques, Stockage & Maintenance Système

| Action | Commande CMD | Équivalent PowerShell |
| :--- | :--- | :--- |
| Lister les disques physiques et leur état | `wmic diskdrive get model,size,status` | `Get-Disk` |
| Lister les volumes et l'espace libre | `wmic logicaldisk get caption,freespace,size` | `Get-Volume` |
| Ouvrir l'utilitaire de partitionnement | `diskpart` | `Get-Partition` |
| Vérifier et réparer l'intégrité des fichiers système | `sfc /scannow` | `sfc /scannow` |
| Réparer l'image système Windows (Component Store) | `DISM /Online /Cleanup-Image /RestoreHealth` | `Repair-WindowsImage -Online -RestoreHealth` |
| Vérifier l'intégrité d'un volume au redémarrage | `chkdsk C: /f /r` | `Repair-Volume -DriveLetter C -OfflineScanAndFix` |

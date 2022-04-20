# Introduction

La rotation des logs sur les produits Nice Engage présente quelques défauts. A chaque redémarrage un nouveau jeu d'archive est crée, et n'est jamais supprimé. Au fils des ans et des redémarrages, la partition des logs se rempli.

Le script NiceLogCleaner automatise le nettoyage des archives obsoletes, seul le dernier jeu d'archive est conservé. Les vieilles archives sont déplacées dans un dossier de backup

Le script est écrit en powershell, il est donc facilement transportable (par mail par ex). Il suffit de le copier sur le serveur Nice de son choix.

# Paramètres

Il faut ouvrir une commande powershell dans le dossier d'installation.

La commande ci dessous permet d'afficher l'aide, et les différents paramètres disponibles:

> .\CleanLogs.ps1 -?

Les paramètres entre crochets sont optionels:

> CleanLogs.ps1 [-NiceLogFolder ***Chemin du dossier des logs***] [-BackupFolder ***Chemin du dossier de backup***] [-NumberOfArchivesToKeep ***Nombre de dossiers d'archive à conserver***] [-WhatIf] [-Confirm] [-Debug]

1. NiceLogFolder: Le dossier des logs Nice. La valeur par défaut est ***D:\Program Files\Nice Systems\Logs***
2. BackupFolder: Le dossier où seront déplacées les vielles archives. La valeur par défaut est ***D:\Backup\Logs***
3. NumberOfArchivesToKeep: Le nombre de dossiers d'archive à conserver. La valeur par défaut est ***2***
4. WhatIf: Permet de tester le script. Un message indique les actions qui seront réalisées sans modifier les fichier
5. Confirm: Permet de confirmer le déplacement de chaque archive
6. Debug: Affiche les logs de l'outils lors de l'execution

# Exemples d'utilisation

Vérifier les fichiers qui seront déplacés (sans modification sur le serveur)

> .\CleanLogs.ps1 -WhatIf

Déplacer les archives du dossier ***D:\Program Files\Nice Systems\Logs*** vers ***D:\Backup\Logs***

> .\CleanLogs.ps1

Déplacer les archives vers un emplacement alternatif

> .\CleanLogs.ps1 -BackupFolder C:\Backup

Déplacer les archives si les logiciels Nice n'ont pas été installés sur la partition par défaut

> .\CleanLogs.ps1 -NiceLogFolder E:\Program Files\Nice Systems\Logs

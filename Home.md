# Nice Log Cleaner


# Introduction

La rotation des logs sur les produits Nice Engage présente quelques défauts. A chaque redémarrage un nouveau jeu d'archive est crée, et n'est jamais supprimé. Au fils des ans et des redémarrages, la partition des logs se rempli.

Le script NiceLogCleaner automatise le nettoyage des archives obsoletes, suel le dernier jeu d'archive est conservé. Les vielles archives sont déplacées dans un dossier de backup

# Utilisation

Le script est écrit en powershell, il est donc facilement transportable (par mail par ex). Il suffit de le copier sur le serveur Nice de son choix. Il faut alors ouvrir une commande powershell dans le dossier d'installation.

La commande ci dessous permet d'afficher l'aide, et les différents paramètres disponibles:

> .\CleanLogs.ps1 -?

Les paramètres entre crochets sont optionels:

> CleanLogs.ps1 [-NiceLogFolder ***Chemin du dossier des logs***] [-BackupFolder ***Chemin du dossier de backup***] [-WhatIf] [-Confirm] [-Debug]

1. NiceLogFolder: Le dossier des logs Nice. La valeur par défaut est ***D:\Program Files\Nice Systems\Logs***
2. BackupFolder: Le dossier où seront déplacées les vielles archives. La valeur par défaut est ***D:\Backup\Logs***
3. WhatIf: Permet de tester le script. Un message indique les actions qui seront réalisées sans modifier les fichier
4. Confirm: Permet de confirmer le déplacement de chaque archive
5. Debug: Affiche les logs de l'outils lors de l'execution



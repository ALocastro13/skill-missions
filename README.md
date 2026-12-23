# Synchronisation des missions

Skill pour Claude (Windows) : relie un dossier SharePoint au poste avec OneDrive, pour l'application « Espace assistant administratif ».

Installation : copier `skills/synchro-missions` dans `%USERPROFILE%\.claude\skills\`, puis demander à Claude « Relie le dossier
des missions » avec l'adresse du dossier SharePoint. Le skill lit le dossier, ne modifie aucun export, et n'écrit qu'un fichier :
`%USERPROFILE%\.technologia\missions.json`.

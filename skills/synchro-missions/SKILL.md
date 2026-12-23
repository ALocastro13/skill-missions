---
name: synchro-missions
description: Relie le dossier SharePoint des exports de missions au poste (synchronisation OneDrive) pour que l'application « Espace assistant administratif » les lise directement. À utiliser quand la personne demande d'installer, de relier, de vérifier ou de réparer la synchronisation des missions, ou quand « Refresh » ne trouve plus le dossier.
---

# Synchronisation des missions

But : le dossier SharePoint indiqué par la personne existe sur ce poste, tenu à jour par OneDrive, et son emplacement est
noté dans `%USERPROFILE%\.technologia\missions.json`. L'application lit ensuite les exports elle-même.

## Règles

- Parler en français, en phrases courtes. La personne n'est pas technicienne : ne pas montrer les commandes ni leur détail.
- **Lecture seule** sur le dossier synchronisé : ne jamais y modifier, déplacer, renommer ou supprimer un fichier.
- Ne pas ouvrir les exports ni en citer le contenu : seuls le nombre de fichiers et la date du plus récent sont utiles.
- Le seul fichier à écrire est `missions.json`. Aucun mot de passe à demander : OneDrive utilise la session Microsoft du poste.
- L'adresse vient de la demande de la personne et commence par `https://` avec un hôte en `.sharepoint.com`. Sinon, la demander.
- Windows uniquement. Sur un autre système, le dire et s'arrêter.

## 1. Chercher le dossier sur le poste

Lancer dans PowerShell, avec l'adresse complète du dossier (sans `Forms/AllItems.aspx`) à la première ligne, apostrophes doublées :

```powershell
$adresse = 'ADRESSE_DU_DOSSIER'
$cible = [uri]::UnescapeDataString($adresse).TrimEnd('/')
$nom = $cible.Split('/')[-1]
$trouve = $null
foreach ($cle in Get-ChildItem 'HKCU:\Software\SyncEngines\Providers\OneDrive' -ErrorAction SilentlyContinue) {
  $p = Get-ItemProperty $cle.PSPath
  if (-not $p.MountPoint -or -not $p.UrlNamespace) { continue }
  $racine = [uri]::UnescapeDataString($p.UrlNamespace).TrimEnd('/')
  if (-not $cible.StartsWith("$racine/", [StringComparison]::OrdinalIgnoreCase)) { continue }
  # Bibliothèque entière, dossier parent ou dossier seul : on essaie du chemin le plus long au plus court.
  $reste = @($cible.Substring($racine.Length + 1).Split('/'))
  for ($i = 0; $i -lt $reste.Count -and -not $trouve; $i++) {
    $essai = Join-Path $p.MountPoint ($reste[$i..($reste.Count - 1)] -join '\')
    if (Test-Path -LiteralPath $essai -PathType Container) { $trouve = $essai }
  }
  if (-not $trouve -and (Split-Path $p.MountPoint -Leaf).EndsWith($nom) -and (Test-Path -LiteralPath $p.MountPoint)) { $trouve = $p.MountPoint }
  if ($trouve) { break }
}
if ($trouve) {
  $f = @(Get-ChildItem -LiteralPath $trouve -File | Where-Object { $_.Extension -in '.xls', '.xlsx', '.csv' } | Sort-Object LastWriteTime -Descending)
  "TROUVE|$trouve|$($f.Count) export(s)|$(if ($f) { $f[0].LastWriteTime.ToString('dd/MM/yyyy HH:mm') })"
} else { 'ABSENT' }
```

`TROUVE` : passer à l'étape 3. `ABSENT` : étape 2.

## 2. Lancer la synchronisation

1. Vérifier que OneDrive tourne : `Get-Process OneDrive -ErrorAction SilentlyContinue`. Sinon, demander à la personne d'ouvrir
   OneDrive depuis le menu Démarrer et de s'y connecter avec son compte professionnel.
2. Ouvrir le dossier dans le navigateur : `Start-Process 'ADRESSE_DU_DOSSIER'` (espaces écrits `%20`).
3. Dire seulement : « Dans la page qui vient de s'ouvrir, cliquez sur **Synchroniser**, puis sur **Ouvrir**. Je m'occupe du reste. »
4. Relancer l'étape 1 toutes les 10 secondes, 5 minutes au plus.

Toujours absent : demander ce qui s'affiche. Page refusée : la personne n'a pas accès au dossier, l'accès se demande au
responsable du site. Bouton « Synchroniser » absent : il peut être dans le menu « … », ou désactivé par le service informatique.

## 3. Noter l'emplacement

```powershell
$dossier = 'DOSSIER_TROUVE'
$base = Join-Path $env:USERPROFILE '.technologia'
New-Item -ItemType Directory -Force $base | Out-Null
$json = @{ version = 1; dossier = $dossier; adresse = 'ADRESSE_DU_DOSSIER' } | ConvertTo-Json
[IO.File]::WriteAllText((Join-Path $base 'missions.json'), $json, (New-Object Text.UTF8Encoding $false))
```

## 4. Conclure

Une ou deux phrases : « C'est prêt : N exports trouvés, le plus récent du …. Revenez dans l'application Espace assistant
administratif : la liste des missions se remplit toute seule. » Aucun export : le dire, la liste se remplira au premier dépôt.

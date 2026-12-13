# Guide du lanceur Neverlost

Le lanceur est déjà branché sur GitHub. Tu n’as plus qu’à envoyer un lien.

## Envoyer le jeu à quelqu’un (maintenant)

Envoie **uniquement** ceci :

https://github.com/SON3VER/Neverlost/releases/download/v1.0.0/NeverlostLauncher.zip

Dis-lui :

1. Télécharge et dézippe.
2. Lance `NeverlostLauncher.exe`.
3. Clique **INSTALLER** et choisis un dossier.
4. Attends le téléchargement du jeu (environ 1,6 Go), puis **JOUER**.

Windows peut afficher « éditeur inconnu ». **Informations complémentaires** → **Exécuter quand même**.

Ne lui envoie pas le dossier Unreal, ni `publish\Game`. Le lanceur télécharge le jeu tout seul.

## Où sont les fichiers

| Quoi | Où |
|---|---|
| Dépôt GitHub | https://github.com/SON3VER/Neverlost |
| Releases | https://github.com/SON3VER/Neverlost/releases |
| Canal de version | https://github.com/SON3VER/Neverlost/blob/main/version.json |
| Code du lanceur | `D:\Unreal Project\Neverlost_V2\Launcher` |
| Lanceur prêt à envoyer | `Launcher\publish\NeverlostLauncher.exe` (et le zip sur GitHub) |
| Copie locale du jeu packagé | `Launcher\publish\Game` |

`channel.json` à côté du lanceur pointe déjà vers :

`https://raw.githubusercontent.com/SON3VER/Neverlost/main/version.json`

## Publier une mise à jour

Les joueurs n’ont **pas** besoin d’un nouveau zip du lanceur. Ils relancent le même `.exe`, le bouton devient **METTRE À JOUR**.

Dans un terminal (GitHub CLI déjà connecté en `SON3VER`) :

1. Package le jeu dans Unreal (Shipping), comme d’habitude.

2. Zippe le dossier packagé (il doit contenir `Neverlost_V2.exe`, `Engine`, `Neverlost_V2` à la racine du zip) :

```powershell
$ver = "1.0.1"
$game = "D:\Unreal Project\Neverlost_V2\Saved\StagedBuilds\Windows"
$zip  = "D:\Unreal Project\Neverlost_V2\Launcher\dist\Neverlost-$ver.zip"
Compress-Archive -Path "$game\*" -DestinationPath $zip -Force
```

Si tu copies d’abord vers `Launcher\publish\Game`, zippe ce dossier-là à la place.

3. Crée la release et envoie le zip :

```powershell
gh release create "v$ver" $zip --repo SON3VER/Neverlost --title "Neverlost $ver" --notes "Mise à jour $ver"
```

4. Mets à jour le canal, puis pousse :

Dans `Launcher\dist\version.json` :

```json
{
  "version": "1.0.1",
  "packageUrl": "https://github.com/SON3VER/Neverlost/releases/download/v1.0.1/Neverlost-1.0.1.zip"
}
```

```powershell
cd "D:\Unreal Project\Neverlost_V2\Launcher\dist"
git add version.json
git commit -m "Canal v1.0.1"
git push
```

Change **toujours** le numéro (`1.0.0` → `1.0.1`). Sinon le lanceur croit déjà être à jour.

## Republier le lanceur (rare)

Seulement si tu changes l’interface ou le code du lanceur, pas pour un patch de jeu.

```powershell
dotnet publish "D:\Unreal Project\Neverlost_V2\Launcher\NeverlostLauncher.csproj" -c Release -r win-x64 --self-contained true -o "D:\Unreal Project\Neverlost_V2\Launcher\publish"
```

Zippe le contenu de `publish` **sans** le dossier `Game`, puis :

```powershell
gh release upload v1.0.1 NeverlostLauncher.zip --repo SON3VER/Neverlost --clobber
```

Les testeurs déjà équipés n’ont pas besoin de ce zip : le jeu se met à jour via `version.json`.

## Modifier l’apparence

Fichiers dans `Launcher\` :

- `MainForm.cs` — fenêtre, textes, boutons
- `Assets\logo.png`, `bg1.jpg`, `bg2.jpg`, `bg3.jpg` — logo et fonds
- `channel.json` — URL du canal (ne la vide pas)

Après modification : `dotnet publish` (commande plus haut).

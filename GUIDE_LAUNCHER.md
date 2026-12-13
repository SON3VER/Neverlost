# Guide du lanceur Neverlost

## Envoyer le jeu à quelqu’un

Envoie **uniquement** ce lien :

https://github.com/SON3VER/Neverlost/releases/download/v1.0.0/NeverlostLauncher.zip

Il dézippe, double-clique sur **Neverlost.exe**, clique **INSTALLER**, choisit un dossier. Le jeu se télécharge tout seul (~1,6 Go). Pas de dossier `Game` à fournir.

Si Windows bloque : **Informations complémentaires** → **Exécuter quand même**.

Le zip contient `Neverlost.exe` tout de suite (les DLL restent à côté, c’est normal). Windows peut encore afficher « éditeur inconnu ».

## Publier une mise à jour

1. Package le jeu dans Unreal (Shipping), comme d’habitude.
2. Dis-moi : **mets à jour en 1.0.1** (le numéro que tu veux).

Je lance le script. Ça zippe le jeu, ça le met sur GitHub, ça change la version. Tes testeurs voient **METTRE À JOUR** au prochain lancement. Tu ne leur renvoies rien.

Si tu veux le faire toi-même :

```powershell
powershell -File "D:\Unreal Project\Neverlost_V2\Launcher\MettreAJour.ps1" -Version 1.0.1
```

Le script prend le jeu dans `Launcher\publish\Game`, ou sinon dans `Saved\StagedBuilds\Windows`.

Pour aussi renvoyer un nouveau lanceur (interface changée) :

```powershell
powershell -File "D:\Unreal Project\Neverlost_V2\Launcher\MettreAJour.ps1" -Version 1.0.1 -LauncherAussi
```

## Liens

- Dépôt : https://github.com/SON3VER/Neverlost
- Releases : https://github.com/SON3VER/Neverlost/releases
- Canal : https://github.com/SON3VER/Neverlost/blob/main/version.json

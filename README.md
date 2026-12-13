# NEVERLOST — distribution

Le lanceur est prêt. Pour faire tester, envoie ce lien :

https://github.com/SON3VER/Neverlost/releases/download/v1.0.0/NeverlostLauncher.zip

Le testeur dézippe, lance `NeverlostLauncher.exe`, clique **INSTALLER**, choisit un dossier. Le jeu se télécharge tout seul (~1,6 Go).

Windows peut afficher « éditeur inconnu » : **Informations complémentaires** → **Exécuter quand même**.

Le guide complet (mises à jour, commandes) est dans le projet Unreal :

`D:\Unreal Project\Neverlost_V2\docs\GUIDE_LAUNCHER.md`

## Mise à jour (toi)

1. Zippe le nouveau jeu (`Neverlost_V2.exe` + `Engine` + `Neverlost_V2`).
2. `gh release create v1.0.1 Neverlost-1.0.1.zip --repo SON3VER/Neverlost`
3. Change `version` et `packageUrl` dans `version.json`, puis `git push`.

Les joueurs voient **METTRE À JOUR** au prochain lancement. Pas besoin de leur renvoyer le lanceur.

# NEVERLOST

Canal de distribution du lanceur et des mises à jour.

Le jeu packagé n’est **pas** dans Git (trop lourd). Il est dans les [Releases](https://github.com/SON3VER/Neverlost/releases).

## Pour un testeur

1. Télécharge le lanceur de la dernière release (`NeverlostLauncher.zip`).
2. Lance `NeverlostLauncher.exe`.
3. Clique **INSTALLER** et choisis un dossier.

Le lanceur lit `version.json` ici, puis télécharge le zip du jeu.

## Pour publier une mise à jour

1. Zippe le dossier du jeu (celui qui contient `Neverlost_V2.exe`, `Engine`, `Neverlost_V2`).
2. Change le numéro dans `version.json`.
3. Crée une release GitHub `v1.0.1` et joins le zip.
4. Mets à jour `packageUrl` dans `version.json` vers le nouvel asset, puis commit/push.

Les joueurs voient **METTRE À JOUR** au prochain lancement. Pas besoin de leur renvoyer un zip.

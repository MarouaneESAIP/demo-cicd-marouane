## TP 07
| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 11h31 |  5m   | —           |
| 1er run | 11h33 |  22s  | https://github.com/MarouaneESAIP/demo-cicd-marouane/actions/runs/49519616590/job/152455334804 |
| 2e run  | 11h37 |  23s  | https://github.com/MarouaneESAIP/demo-cicd-marouane/actions/runs/49519616590/job/152457659249 |

1er run:
Run actions/setup-java@v4
Warning: setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
Installed distributions
Creating settings.xml with server-id: github
Writing to /home/runner/.m2/settings.xml
maven cache is not found

2eme run: 
Run actions/setup-java@v4
Warning: setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
Installed distributions
Creating settings.xml with server-id: github
Writing to /home/runner/.m2/settings.xml
Cache hit for: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f
(node:2073) [DEP0169] DeprecationWarning: `url.parse()` behavior is not standardized and prone to errors that have security implications. Use the WHATWG URL API instead. CVEs are not issued for `url.parse()` vulnerabilities.
Received 23899121 of 23899121 (100.0%), 118.1 MBs/sec
Cache Size: ~23 MB (23899121 B)
/usr/bin/tar -xf /home/runner/work/_temp/05fa135c-9df1-4721-ba7f-8ca89df4fe43/cache.tzst -P -C /home/runner/work/demo-cicd-marouane/demo-cicd-marouane --use-compress-program unzstd
Cache restored successfully
Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f


### Étape 7 - Matrice et version du compilateur

- Prédiction: Seule la branche `build (25)` va compiler, `build (21)` va échouer car JDK 21 ne peut pas cibler une release Java 25
- Erreur exacte: `[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]`


### Étape 10 - Artifact sans fichier (`if-no-files-found`)
- **Prédiction** : Le job sera vert (succès avec un simple avertissement par défaut) et le run ne contiendra aucun artifact.
- **Ligne affichée par l'upload** : `Warning: No files were found with the provided path: dossier-inexistant/*.jar. No artifacts will be uploaded.`


## TP 08
### Étape 7 - Seuil de couverture JaCoCo

- **Prédiction** : Le build va probablement passer au-dessus de 80 % grâce aux tests déjà ajoutés, ou échouer si une méthode secondaire comme `toString()`, `equals()` ou un cas d'erreur de `parse()` n'est pas couverte.
- **Verdict JaCoCo** : ``
- **Écart** : ``
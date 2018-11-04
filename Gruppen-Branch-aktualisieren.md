1. In den Projekt-Ordner navigieren
2. `git checkout master` um in den `master`-Branch zu wechseln, da dieser die neusten Änderungen enthalten wird, auf die man aktualisieren will
3. `git pull` und/oder `git pull origin master` um die neusten Änderungen vom Remote Repository herunterzuladen
4. `git checkout <gruppen branch name>` um zum Branch der Gruppe zu wechseln
5. OPTIONAL: `git pull origin <gruppen branch name>` um neuste Änderungen vom Remote Repository herunterzuladen. Merge Conflicts können entstehen und müssen zuerst behoben werden
6. `git merge master` um den `master`-Branch in den `<gruppen branch name>` zu überführen, falls nötig müssen Merge Conflicts behoben werden

***
Anstelle von Schritt 6 `git merge master` kann auch `git rebase master` verwendet werden, welches eigentlich die „schönere“ Variante ist. Dies verschiebt die Abspaltung des Branches an die aktuelle Stelle des `master`-Branches. Da dies aber vermehrter zu Merge Conflicts geführt hat, kann es sein, dass `git merge master` für den Einstieg etwas „freundlicher“ ist.

<img src="https://wac-cdn.atlassian.com/dam/jcr:e4a40899-636b-4988-9774-eaa8a440575b/02.svg?cdnVersion=kl" width="400" alt="Git rebase" style="margin: 0px auto"/>

[Siehe hier für Bildquelle und weitere Informationen](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase)
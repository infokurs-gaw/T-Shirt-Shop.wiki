### Projekt herunterladen
`git clone https://github.com/infokurs-gaw/T-Shirt-Shop.git`

(und dann nicht vergessen, in das Projekt zu wechseln mit `cd T-Shirt-Shop`!)

### Basics

`git status` um Änderungen anzusehen

`git add -A` um alle Änderungen für den nächsten Commit zu markieren (auch auch `git add <file1> <file2>` für einzelne Dateien)

`git commit -m "<commit message>"` um die Änderungen zu committen, also als Snapshot zu sichern. Falls nötig muss der Urheber des Commits festgelegt werden, dazu werden folgende Befehle verwendet: `git config --global user.name "[firstname lastname]"` und `git config --global user.email "[valid-email]"`. Führe diese aus und versuche es erneut.

`git pull origin <remote branch name>` um die neusten Änderungen Online von GitHub herunterzuladen, ein Merge könnte nötig sein.

`git push origin <remote branch name>` um die lokalen Änderungen des aktuellen lokalen Branch auf den spezifizierten Remote Branch hochzuladen. Vorher sollte **immer** ein `git pull` ausgeführt werden, um sicherzustellen, dass man mit den neusten Dateien arbeitet. Der Push schlägt sonst fehl.

### Branches
`git checkout <branch name>` um in einen Branch zu wechseln (manche branches sind zu schon angelegt)

`git checkout -b <local branch name>` um einen neuen Branch im lokalen Projekt zu erstellen

`git merge <branch name>` um den spezifizierten Branch in den aktuellen Branch zu mergen. Eventuell müssen Merge Conflicts behoben werden.

[Weiterführend siehe auch hier (Umfangreiches Cheatsheet von GitHub)](https://education.github.com/git-cheat-sheet-education.pdf)
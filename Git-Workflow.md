# Start

SSH-Key eintragen: http://github.com/guides/providing-your-ssh-key

Hauptrepot unter https://github.com/ecamp/ecamp3 forken.

Initiales herunterladen:
```
git clone git://github.com/USERNAME/ecamp3.git
```

Hauptrepo als Remote eintragen:
```
git remote add ecamp git://github.com/ecamp/ecamp3.git
```

# Local

Pull vom Hauptrepo:
```
git pull ecamp devel -ff
```

Neuen Branch anlegen von BRANCH: (ev. 
```
git checkout BRANCH
git branch NEWBRANCHNAME
```

Neue Files hinzufügen:
```
git add FILENAME   # für einzelne files
git add .      # für alle files
```

Änderungen commiten:
```
git commit -am 'Some message'
```

# Push & Pull Request

# Pull
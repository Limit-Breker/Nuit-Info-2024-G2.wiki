## Installer WSL

1- Ouvrez l’invite de commandes PowerShell ou Windows **en mode administrateur**.

2 - Taper la commande 
```powershell
wsl --install -d Debian
```

3 - Redémarrez votre machine

> [!NOTE]  
> Plus d'infos [sur l'installation de WSL](https://learn.microsoft.com/fr-fr/windows/wsl/install)

---

## Installer Docker

1 - Téléchargez et installez la dernière version de [Docker Desktop pour Windows](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe).

2 - Suivez les instructions d'installation habituelles pour installer Docker Desktop. Selon la version de Windows que vous utilisez, Docker Desktop peut vous inviter à activer WSL 2 pendant l'installation. Lisez les informations affichées à l'écran et activez la fonctionnalité WSL 2 pour continuer.

3 - Redémarrez votre machine

4 - Lancez Docker Desktop depuis le menu Démarrer de Windows et accédez aux Paramètres.

5 - Dans l'onglet Général, sélectionnez Utiliser le moteur basé sur WSL 2 et activez Docker terminal.

6 - Si vous avez installé Docker Desktop sur un système compatible avec WSL 2, cette option est activée par défaut.

7 - Sélectionnez Appliquer et redémarrer.


> [!NOTE]  
> Plus d'infos [sur l'installation de Docker pour WSL](https://learn.microsoft.com/fr-fr/windows/wsl/install)
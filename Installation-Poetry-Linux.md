## Installation & Paramétrages

### Requière pipx :

```bash
sudo apt-get install pipx
```

### Installation :

*Installation faites par utilisateur* (donc à faire en temps que user simple)

```bash
pipx install poetry
```

### Paramètres utiles :

- Environnement dans le projet :

```sh
poetry config virtualenvs.in-project true
```

- Supprimer warning d'export
```sh
poetry config warnings.export false
```

- Création de requirements.txt

```sh
poetry export --without-hashes --format=requirements.txt > requirements.txt
```

##  Commandes :

- Installation des dépendances/création de l’environnement

```bash
poetry install
```

- Activation du shell

```bash
poetry shell
```

- Ajout de librairie :

```bash
poetry add librairie
```

- Suppression de librairie :

```bash
poetry remove librairie
```
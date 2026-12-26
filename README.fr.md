# Diagrammes interactifs

[English](README.md) · **Français**

Décrivez un système ou une procédure avec vos mots. Vous obtenez un diagramme interactif à vos couleurs, dans un seul fichier HTML qui marche hors ligne, plus des images PNG et SVG pour Word, PowerPoint ou les réseaux sociaux.

C'est un skill pour Claude. Le script fonctionne aussi seul avec Python, sans rien d'autre à installer.

![Un clic sur une carte, puis la visite guidée](docs/images/demo.gif)

**Pour essayer :** téléchargez [docs/demo.html](docs/demo.html) (bouton **Download raw file**), puis ouvrez le fichier dans votre navigateur.

## Ce qu'il fait

| Type | La question à laquelle il répond |
|---|---|
| [`architecture`](#architecture) | De quoi est fait le système, et qui parle à qui ? |
| [`processus`](#processus) | Quelles étapes, quelles décisions, qui fait quoi ? |
| [`organigramme`](#organigramme) | Qui dépend de qui ? |
| [`sequence`](#séquence) | Dans quel ordre partent les messages ? |
| [`chronologie`](#chronologie) | Que se passe-t-il, et quand ? |

- **Interactif :** un clic sur une carte montre ses liens et son explication. Une visite guidée peut présenter le schéma étape par étape.
- **À votre charte :** deux couleurs suffisent. Polices, logo et signature sont facultatifs.
- **Lisible :** les couleurs trop peu contrastées sont corrigées et le mode sombre est inclus.
- **Accessible :** navigation au clavier et version texte de chaque diagramme.
- **Privé :** la page ne charge rien depuis Internet.
- **Honnête :** le skill a pour consigne de ne rien inventer. Une information manquante s'affiche « ? ».

## Installer

### Dans l'application Claude

1. Téléchargez [docs/diagrammes-interactifs.skill](docs/diagrammes-interactifs.skill).
2. Importez ce fichier dans la partie Skills des paramètres de Claude. Cela dépend de votre offre et, sur un compte professionnel, de votre organisation. Si le fichier est refusé, remplacez la fin de son nom par `.zip`.

### Dans Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/fmarazi/diagrammes-interactifs ~/.claude/skills/diagrammes-interactifs
```

### Sans Claude

Il faut Python 3.9 ou plus.

```bash
git clone https://github.com/fmarazi/diagrammes-interactifs
cd diagrammes-interactifs
python scripts/diagramme.py assets/exemples/processus.json mon-schema.html
```

## L'utiliser avec Claude

Écrivez par exemple :

> Dessine le parcours d'une commande en ligne, du client à la livraison. Mes couleurs sont #0B5D4A et #F2B705. Ajoute une visite guidée.

> Voici notre procédure de congés. Fais-en un schéma vertical, lisible sur téléphone, avec un couloir par personne.

> Fais un organigramme à partir de cette liste de noms et de fonctions. Mets un point d'interrogation quand le nom manque.

## Utiliser le script

```bash
python scripts/diagramme.py entree.json sortie.html --charte ma-charte.json --svg --png
```

| Option | Effet |
|---|---|
| `--charte` | `indigo-ocre` (par défaut), `sable`, `neutre`, ou le chemin de votre fichier |
| `--svg` | Crée aussi un SVG modifiable |
| `--png` | Crée aussi un PNG. Demande Chrome ou Chromium ; la page a aussi un bouton PNG |

Si le fichier contient des erreurs, le script les liste toutes et n'écrit rien.

### Écrire un diagramme

Vous donnez le contenu. Le script place les cartes et trace les flèches.

```json
{
  "type": "processus",
  "titre": "Traiter une demande de congé",
  "zones": [{"id": "agent", "titre": "Employé"}, {"id": "chef", "titre": "Responsable"}],
  "elements": [
    {"id": "demande", "titre": "Remplir la demande", "zone": "agent", "forme": "terminal"},
    {"id": "avis", "titre": "Accord ?", "zone": "chef", "forme": "decision", "role": "accent"},
    {"id": "fin", "titre": "Congé confirmé", "zone": "agent", "forme": "terminal", "role": "principal"}
  ],
  "liens": [
    {"de": "demande", "vers": "avis"},
    {"de": "avis", "vers": "fin", "texte": "oui"},
    {"de": "avis", "vers": "demande", "texte": "à revoir", "style": "pointille"}
  ]
}
```

Le plus simple est de copier un fichier de [`assets/exemples`](assets/exemples) et de changer le texte. Tous les champs et toutes les icônes sont expliqués dans [references/format.md](references/format.md).

**Pour un diagramme clair :**
- restez entre 5 et 15 éléments ;
- gardez des titres de 30 caractères au plus et mettez le reste dans `detail` ;
- n'ayez qu'un seul élément `principal` ;
- mettez une étiquette sur chaque sortie d'une décision ;
- choisissez `"direction": "vertical"` pour un téléphone ou une page A4 en portrait.

### Mettre votre charte

```json
{
  "principale": "#0B5D4A",
  "accent": "#F2B705",
  "police_titre": "Montserrat",
  "police_texte": "Inter",
  "logo": "logo.png",
  "signature": "Mon équipe"
}
```

`principale` et `accent` sont obligatoires. Les autres couleurs en sont déduites, mode sombre compris. Le logo se place à côté de ce fichier.

## Galerie

Tous les exemples sont fictifs. Leur source est dans [`assets/exemples`](assets/exemples).

### Architecture

![Architecture de l'assistant d'une bibliothèque, en trois bandes](docs/images/architecture.png)

### Processus

<img src="docs/images/processus.png" alt="Processus vertical avec deux couloirs" width="420">

### Organigramme

![Organigramme de l'équipe d'un festival](docs/images/organigramme.png)

### Séquence

![Messages échangés pour se connecter avec un code par SMS](docs/images/sequence.png)

### Chronologie

![Chronologie sur six mois](docs/images/chronologie.png)

## Limites

- Restez à 20 éléments au plus, et coupez les grands schémas en deux.
- Sur un schéma très chargé, un trait ou une étiquette peut parfois en toucher un autre. Regardez le résultat avant de le partager.
- Les polices ne sont pas intégrées. Si l'une d'elles n'est pas installée sur l'appareil, une police proche la remplace.
- Testé dans Chrome, pas encore dans Safari ni Firefox.
- Pas de graphiques de chiffres (barres, courbes).

## Contribuer

Un problème, ou un type de diagramme qui manque ? [Ouvrez un ticket](https://github.com/fmarazi/diagrammes-interactifs/issues) et joignez le fichier JSON, sans données personnelles.

## Licence

[MIT](LICENSE) : libre d'utilisation, de modification et de partage. Projet personnel de [Florian Ndjerié Marazi](https://github.com/fmarazi), qui n'est le produit officiel d'aucune organisation.

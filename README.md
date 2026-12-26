# Interactive diagrams

**English** · [Français](README.fr.md)

Describe a system or a process in plain words. Get an interactive diagram in your own brand colors, as one HTML file that works offline, plus PNG and SVG for Word, PowerPoint or social media.

It is a skill for Claude. The script also runs on its own with Python, with nothing else to install.

![Clicking a card, then following the guided tour](docs/images/demo.gif)

**[Try it in your browser](https://fmarazi.github.io/diagrammes-interactifs/en.html)**, nothing to install.

## What it makes

| Type | Question it answers |
|---|---|
| [`architecture`](#architecture) | What is the system made of, and what talks to what? |
| [`processus`](#process) | Which steps and decisions, and who does what? |
| [`organigramme`](#org-chart) | Who reports to whom? |
| [`sequence`](#sequence) | In what order are messages sent? |
| [`chronologie`](#timeline) | What happens, and when? |

- **Interactive:** click a card to see its links and details, or follow a guided tour.
- **Your brand:** two colors are enough. Fonts, logo and signature are optional.
- **Easy to read:** colors with too little contrast are corrected, and dark mode is included.
- **Accessible:** keyboard navigation and a text version of every diagram.
- **Private:** the page loads nothing from the internet.
- **Honest:** the skill is told not to invent anything. A missing value appears as `?`.

## Install

### In the Claude app

1. Download [diagrammes-interactifs.skill](https://fmarazi.github.io/diagrammes-interactifs/diagrammes-interactifs.skill).
2. Upload it in the skills section of the Claude settings. This depends on your plan and, on a work account, on your organization. If the file is refused, rename it to end in `.zip`.

### In Claude Code

As a plugin:

```
/plugin install diagrammes-interactifs --marketplace fmarazi/diagrammes-interactifs
```

Or as a skill, from a terminal, for Claude Code and other agents:

```bash
npx skills add fmarazi/diagrammes-interactifs
```

### Without Claude

You need Python 3.9 or later.

```bash
git clone https://github.com/fmarazi/diagrammes-interactifs
cd diagrammes-interactifs
python scripts/diagramme.py assets/exemples/processus.json my-diagram.html
```

## Use it with Claude

The skill's instructions are in French, but you can write in English and get an English diagram:

> Draw how our online order works, from the customer to delivery. Our colors are #0B5D4A and #F2B705. Add a guided tour.

> Here is our leave procedure. Turn it into a vertical diagram that reads well on a phone, with one lane per person.

> Make an org chart from this list of names and roles. Put a question mark where the name is missing.

## Use the script

```bash
python scripts/diagramme.py input.json output.html --charte my-brand.json --svg --png
```

| Option | Effect |
|---|---|
| `--charte` | `indigo-ocre` (default), `sable`, `neutre`, or the path to your own file |
| `--svg` | Also writes an SVG you can edit |
| `--png` | Also writes a PNG. Needs Chrome or Chromium; the page has a PNG button too |

If the file has mistakes, the script lists all of them in French and writes nothing.

### Write a diagram

You give the content. The script places the cards and draws the arrows. Field names are in French; your text can be in any left-to-right language.

```json
{
  "type": "processus",
  "langue": "en",
  "titre": "Leave request",
  "zones": [{"id": "me", "titre": "Employee"}, {"id": "boss", "titre": "Manager"}],
  "elements": [
    {"id": "ask", "titre": "Fill in the request", "zone": "me", "forme": "terminal"},
    {"id": "ok", "titre": "Approved?", "zone": "boss", "forme": "decision", "role": "accent"},
    {"id": "done", "titre": "Leave confirmed", "zone": "me", "forme": "terminal", "role": "principal"}
  ],
  "liens": [
    {"de": "ask", "vers": "ok"},
    {"de": "ok", "vers": "done", "texte": "yes"},
    {"de": "ok", "vers": "ask", "texte": "to fix", "style": "pointille"}
  ]
}
```

| Field | Meaning |
|---|---|
| `titre`, `sous_titre`, `source`, `mention` | Title, subtitle, source, note at the bottom |
| `langue` | Language of the buttons: `en` or `fr` |
| `direction` | `horizontal` or `vertical` (for phones and portrait pages) |
| `zones` | Bands or lanes, for `architecture` and `processus` |
| `elements` | Cards: `id`, `titre`, `texte` (short text), `detail` (shown on click), `lien` (web address), `zone`, `date`, `role`, `forme`, `icone` |
| `role` | `standard`, `principal` (key element), `accent` (watch point), `donnee` (data), `externe` (external) |
| `forme` | `carte` (card), `decision`, `terminal` (start or end) |
| `liens` | Links: `de` (from), `vers` (to), `texte` (label), `style` (`plein` solid, `pointille` dashed) |
| `parcours` | Guided tour: a list of `titre`, `texte` and `montrer` (ids to highlight) |
| `legende` | Your own label for each role |

The full reference, with the list of icons, is in [references/format.md](references/format.md) (in French).

### Use your brand

```json
{
  "principale": "#0B5D4A",
  "accent": "#F2B705",
  "police_titre": "Montserrat",
  "police_texte": "Inter",
  "logo": "logo.png",
  "signature": "My team"
}
```

`principale` (main color) and `accent` are required. The other colors, including dark mode, are worked out from them. The logo path is relative to this file.

## Gallery

Every example is fictional. Its source is in [`assets/exemples`](assets/exemples).

### Architecture

![Architecture of a library assistant in three bands](docs/images/architecture.png)

### Process

![Vertical process with two lanes](docs/images/processus.png)

### Org chart

![Org chart of a festival team](docs/images/organigramme.png)

### Sequence

![Sequence of messages for signing in with an SMS code](docs/images/sequence.png)

### Timeline

![Six-month timeline](docs/images/chronologie.png)

## Limits

- Keep to 20 elements or fewer, and split larger diagrams.
- On dense diagrams, a line or label can occasionally overlap another. Look at the result before you share it.
- Fonts are not embedded. If a font is not installed on the device, a similar one is used.
- Tested in Chrome, not yet in Safari or Firefox.
- It does not draw number charts such as bars or curves.

## What it runs, and privacy

- The skill runs one Python script, `scripts/diagramme.py`, on your machine or in Claude's workspace. It reads your JSON file, your brand file and your logo, and writes the HTML, SVG and PNG files you ask for.
- With `--png`, it opens the Chrome already installed, without a window, to take a picture of the diagram. It installs nothing.
- Neither the script nor the pages it makes send or fetch any data. A page only opens a web address if you put one in a card and someone clicks it.
- When you use the skill with Claude, what you describe is part of your conversation.

## Files

| Path | Content |
|---|---|
| `SKILL.md` | Instructions for Claude |
| `scripts/diagramme.py` | Layout, drawing and checks |
| `assets/page.html` | Page template and interactions |
| `assets/chartes/` | Ready-made color sets |
| `assets/exemples/` | One example per type |
| `references/format.md` | All fields |
| `.claude-plugin/` | Plugin manifest and icon |
| `docs/images/` | Pictures for this page |

## Contribute

Found a problem or missing a diagram type? [Open an issue](https://github.com/fmarazi/diagrammes-interactifs/issues). Attach the JSON file, without personal data.

## License

[MIT](LICENSE): free to use, change and share. Personal project by [Florian Ndjerié Marazi](https://github.com/fmarazi), not an official product of any organization.

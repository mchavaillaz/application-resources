# Ressources candidature — Bob Sponge

Salut ! 👋

Ce repo contient des ressources que j'ai préparées pour mes recherches d'emploi en Suisse alémanique. Tu peux t'en servir comme modèle (CV et lettre de motivation, pitch, méthodes AIDA et STAR) et les adapter à ton propre profil.

## Contenu du repo

| Fichier / Ressource| Description |
|---|---|
| `CV.html` | Mon CV (version allemande, *Lebenslauf*), au format HTML. C'est le document principal pour les candidatures. |
| `Lettre_de_motivation.html` | Ma lettre de motivation (version allemande, *Bewerbungsschreiben*), au format HTML, basée sur la structure AIDA. |
| `Principes_AIDA.md` | Le guide (en français) expliquant la méthode AIDA pour écrire une lettre de motivation : **A**ttention → **I**ntérêt → **D**ésir → **A**ction. À lire avant de rédiger ta lettre ! |
| `Principes_STAR.md` | Le guide (en français) expliquant la méthode STAR pour rédiger une expérience professionnelle dans le CV : **S**ituation → **T**âche → **A**ction → **R**ésultat. À lire avant de rédiger tes expériences ! |
| `Pitch_ascenseur.md` | Mon pitch de présentation en allemand (« Woher komme ich? / Wo stehe ich jetzt? / Wohin gehe ich? »), utile pour se présenter à l'oral ou en introduction d'un email. |
| `Photo_de_profil.png` | Ma photo (utilisée dans le CV). |
| `Signature.png` | Ma signature scannée (utilisée dans la lettre de motivation). |
| [Compétences et skills au format ICT](https://docs.google.com/document/d/1jvGUBZwYTjIzEL0-2AAjlW7bvHzwN4Wp4OIseWEptlQ/edit?usp=sharing) | J'ai rempli ce document selon le format standard ICT pour décrire mes différentes compétences (skills). Tu es libre de le copier et de le remplir avec les tiens. Tu peux ensuite l'exporter au format PDF — il est parfois reconnu et apprécié par les ressources humaines. Tu trouveras plus d'informations sur les rôles ICT reconnus en Suisse sur le site de swissICT : [rollen-der-ict.ch](https://www.rollen-der-ict.ch/). |

## Comment exporter les fichiers HTML en PDF

Les CV et lettres de motivation sont au format **HTML** pour être facilement modifiables. Pour obtenir un PDF à envoyer aux employeurs, utilise **Google Chrome en ligne de commande** (mode *headless* — pas besoin d'ouvrir le navigateur).

Ouvre un terminal, place-toi dans le dossier des ressources (par exemple `FR/`), puis lance la commande correspondant à ton système (les commandes sont données d'abord pour **macOS**, puis pour **Windows**) :

### macOS

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=CV.pdf CV.html

"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=Lettre_de_motivation.pdf Lettre_de_motivation.html
```

### Windows (PowerShell, adapte le chemin selon ton installation)

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --print-to-pdf=CV.pdf CV.html

& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --print-to-pdf=Lettre_de_motivation.pdf Lettre_de_motivation.html
```

Le PDF est généré dans le dossier courant. ✨

## Utiliser l'IA pour rédiger ta lettre de motivation

Voici la méthode que j'utilise : sauvegarder la description du poste au format **HTML** (par exemple en enregistrant la page d'offre d'emploi), puis demander à une IA (ChatGPT, Claude, etc.) de modifier la lettre de motivation en utilisant cette description comme contexte.

Prompt typique à adapter :

> ### 🎯 Objectif
>
> Je veux postuler à cette offre d'emploi.
>
> ### 📎 Contexte
>
> La description du poste est dans le fichier `offre-emploi.html` ci-joint : utilise-la comme contexte principal.
>
> ### ✍️ Tâche
>
> Modifie la lettre de motivation `Lettre_de_motivation.html` pour qu'elle réponde à cette offre en particulier.
>
> ### 📐 Règles à respecter
>
> - Respecte scrupuleusement les principes AIDA décrits dans `Principes_AIDA.md` (**A**ttention → **I**ntérêt → **D**ésir → **A**ction).
> - Dans chaque paragraphe, mets en **gras une phrase** qui ressort à la première lecture et qui fait passer le point important du paragraphe — le lecteur doit pouvoir retenir l'essentiel en survolant la lettre.
> - Garde la lettre en allemand, sur une page maximum.

N'oublie pas de joindre au prompt (ou d'indiquer à l'IA) : la description du poste en HTML, `Lettre_de_motivation.html` et `Principes_AIDA.md`.

## Utiliser l'IA pour rédiger ton CV

Même principe : tu donnes ton **CV actuel** à une IA, et elle te génère un CV dans **mon format** (prends `CV.html` comme modèle de structure et de mise en page).

Prompt typique à adapter :

> ### 🎯 Objectif
>
> Voici mon CV actuel (`mon-cv.txt` ou `mon-cv.pdf` ci-joint). Rédige-moi un nouveau CV en allemand, en reprenant exactement la structure et le format de `CV.html` (mon CV modèle), et produis-le au format HTML.
>
> ### ✍️ Règles pour les expériences professionnelles
>
> - Pour chaque expérience, respecte le format STAR décrit dans `Principes_STAR.md` : chaque expérience doit contenir **Ausgangslage & Ziel** (contexte et objectif), **Mein Beitrag** (mes contributions concrètes), **Ergebnis** (résultats obtenus) et **Tech Stack**.
> - Déduis les technologies que j'ai utilisées : reprends celles qui sont déjà mentionnées dans mon CV actuel, et complète par déduction (langages, frameworks, bases de données, outils) selon mon poste et la période. Signale-moi celles que tu as déduites pour que je puisse les vérifier.
>
> ### 🧩 Compétences clés
>
> - Déduis, au mieux, mes différentes **Kernkompetenzen** et regroupe-les par catégories comme dans le modèle, avec un niveau de maîtrise.
>
> ### 📦 Informations à extraire de mon CV actuel
>
> Intègre au nouveau CV :
>
> - mes **coordonnées** (nom, adresse, téléphone, email, date de naissance)
> - mes **langues** avec niveaux
> - mes **diplômes** (Ausbildung)
> - ma **formation continue durant mon temps libre** (Weiterbildungen / Selbststudium)
> - la section **autres avec mes intérêts** (Interessen, Sonstiges)
>
> ### 🌟 Section Mein Profil
>
> - Rédige un petit texte qui met en valeur mon parcours au mieux.
> - Fais ressortir mes **trois forces principales** : chacune doit atterrir dans une des trois cartes du modèle (une carte = un titre court + un sous-titre « force & domaine » + une petite description), comme dans `CV.html`.
>
> ### ⛔ Interdit
>
> - N'invente aucun fait sur mon parcours : si une information manque, marque-la comme `[À COMPLÉTER]`.

N'oublie pas de joindre au prompt : ton CV actuel, `CV.html`, `Principes_STAR.md`.

⚠️ Vérifie toujours le résultat — surtout les technologies et compétences déduites — avant d'envoyer le CV à un employeur.

## Les outils que j'utilise

Aujourd'hui, je n'écris plus rien moi-même — tout passe par ces outils :

- **[Handy](https://handy.computer/)** : mon outil de *voice to text*. Je dicte tout à la place d'écrire — c'est lui qui transforme ma voix en texte.
- **[Pi](https://pi.dev/)** : mon agent de code. Il exécute les tâches (création des fichiers, modifications, exports PDF, etc.) à partir de mes instructions dictées.
- **Qwen3.5-35B-A3B (MLX 6-bit)** : le modèle LLM local que j'utilise.
- **[OMLX](https://omlx.ai/)** : le moteur qui fait tourner mon LLM en local. ⚠️ OMLX ne fonctionne que sur **macOS**. Si tu es sur Windows, la variante est d'utiliser **[Ollama](https://ollama.com/)**.

## Conseils

- Adapte toujours le contenu à **chaque entreprise et à chaque poste** : ne copie pas un CV ou une lettre tel quel.
- Lis `Principes_AIDA.md` avant de rédiger ta lettre de motivation — ça change tout. 🙂
- Lis `Principes_STAR.md` avant de rédiger tes expériences professionnelles dans le CV.
- Pour les offres en Suisse alémanique, le CV et la lettre sont attendus **en allemand** (c'est le cas des exemples de ce repo).

Bon courage dans tes recherches ! 💪
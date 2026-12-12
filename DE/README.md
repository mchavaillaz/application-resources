# Bewerbungs-Ressourcen — Bob Sponge

Hallo! 👋

Dieses Repo enthält Ressourcen, die ich für meine Stellensuche in der Deutschschweiz vorbereitet habe. Du kannst sie als Vorlage nutzen (Lebenslauf und Bewerbungsschreiben, Pitch, AIDA- und STAR-Methode) und an dein eigenes Profil anpassen.

## Inhalt des Repos

| Datei / Ressource| Beschreibung |
|---|---|
| `Lebenslauf.html` | Mein Lebenslauf, im HTML-Format. Das ist das zentrale Dokument für Bewerbungen. |
| `Bewerbungsschreiben.html` | Mein Bewerbungsschreiben im HTML-Format, basierend auf der AIDA-Struktur. |
| `AIDA_Prinzipien.md` | Der Leitfaden zur AIDA-Methode für Bewerbungsschreiben: **A**ttention → **I**nterest → **D**esire → **A**ction (Aufmerksamkeit → Interesse → Begehr → Aktion). Lies ihn, bevor du dein Schreiben verfasst! |
| `STAR_Prinzipien.md` | Der Leitfaden zur STAR-Methode für die Beschreibung von Berufserfahrungen im Lebenslauf: **S**ituation → **T**ask → **A**ktion → **R**esultat. Lies ihn, bevor du deine Erfahrungen beschreibst! |
| `Elevator_Pitch.md` | Mein Vorstellungspitch auf Deutsch (« Woher komme ich? / Wo stehe ich jetzt? / Wohin gehe ich? »), nützlich für die mündliche Vorstellung oder als Einleitung einer E-Mail. |
| `Profilbild.png` | Mein Foto (im Lebenslauf verwendet). |
| `Signatur.png` | Meine gescannte Signatur (im Bewerbungsschreiben verwendet). |
| [Kompetenzen und Skills im ICT-Format](https://docs.google.com/document/d/1jvGUBZwYTjIzEL0-2AAjlW7bvHzwN4Wp4OIseWEptlQ/edit?usp=sharing) | Ich habe dieses Dokument im ICT-Standard-Format ausgefüllt, um meine verschiedenen Kompetenzen (Skills) zu beschreiben. Du kannst es frei kopieren und mit deinen eigenen Kompetenzen befüllen. Anschliessend kannst du es als PDF exportieren — das wird von der Personalabteilung bisweilen anerkannt und geschätzt. Mehr Infos zu den in der Schweiz anerkannten ICT-Rollen findest du auf [rollen-der-ict.ch](https://www.rollen-der-ict.ch/). |

## HTML-Dateien als PDF exportieren

Lebenslauf und Bewerbungsschreiben sind im **HTML**-Format, damit sie leicht anpassbar sind. Um ein PDF zum Versenden an Arbeitgeber zu erhalten, nutze **Google Chrome über die Kommandozeile** (im *Headless*-Modus — du musst den Browser nicht öffnen).

Öffne ein Terminal, wechsle in den Ressourcen-Ordner (zum Beispiel `DE/`) und führe den Befehl für dein System aus (die Befehle sind zuerst für **macOS**, dann für **Windows** angegeben):

### macOS

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=Lebenslauf.pdf Lebenslauf.html

"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=Bewerbungsschreiben.pdf Bewerbungsschreiben.html
```

### Windows (PowerShell, passe den Pfad gemäss deiner Installation an)

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --print-to-pdf=Lebenslauf.pdf Lebenslauf.html

& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --print-to-pdf=Bewerbungsschreiben.pdf Bewerbungsschreiben.html
```

Das PDF wird im aktuellen Ordner erstellt. ✨

## KI nutzen, um dein Bewerbungsschreiben zu verfassen

So gehe ich vor: Speichere die Stellenbeschreibung im **HTML**-Format (z. B. durch Speichern der Stellenseite), und bitte dann eine KI (ChatGPT, Claude usw.), das Bewerbungsschreiben unter Verwendung dieser Beschreibung als Kontext anzupassen.

Typischer Prompt zur Anpassung:

> ### 🎯 Ziel
>
> Ich möchte mich auf diese Stelle bewerben.
>
> ### 📎 Kontext
>
> Die Stellenbeschreibung befindet sich in der beiliegenden Datei `offre-emploi.html`: Nutze sie als Hauptkontext.
>
> ### ✍️ Aufgabe
>
> Passe das Bewerbungsschreiben `Bewerbungsschreiben.html` so an, dass es genau auf diese Stellenanzeige eingeht.
>
> ### 📐 Zu beachtende Regeln
>
> - Halte dich strikt an die in `AIDA_Prinzipien.md` beschriebenen AIDA-Prinzipien (**A**ttention → **I**nterest → **D**esire → **A**ction).
> - Hebe in jedem Absatz **einen Satz fett** hervor, der beim ersten Lesen ins Auge fällt und die Kernaussage des Absatzes transportiert — der Lesende soll das Wesentliche erfassen können, nur wenn er das Schreiben überfliegt.
> - Lass das Schreiben auf Deutsch und maximal eine Seite lang.

Vergiss nicht, dem Prompt beizufügen (oder der KI mitzuteilen): die Stellenbeschreibung als HTML, `Bewerbungsschreiben.html` und `AIDA_Prinzipien.md`.

## KI nutzen, um deinen Lebenslauf zu schreiben

Gleiches Prinzip: Du gibst deinen **aktuellen Lebenslauf** einer KI, und sie erstellt einen Lebenslauf in **meinem Format** (nutze `Lebenslauf.html` als Vorlage für Struktur und Layout).

Typischer Prompt zur Anpassung:

> ### 🎯 Ziel
>
> Hier ist mein aktueller Lebenslauf (`mon-cv.txt` oder `mon-cv.pdf` im Anhang). Erstelle mir einen neuen Lebenslauf auf Deutsch, übernehme exakt die Struktur und das Format von `Lebenslauf.html` (meine Vorlage) und gib ihn im HTML-Format aus.
>
> ### ✍️ Regeln für die Berufserfahrungen
>
> - Für jede Erfahrung beachte das in `STAR_Prinzipien.md` beschriebene STAR-Format: Jede Erfahrung muss **Ausgangslage & Ziel** (Kontext und Ziel), **Mein Beitrag** (meine konkreten Beiträge), **Ergebnis** (erzielte Resultate) und **Tech Stack** enthalten.
> - Leite ab, welche Technologien ich eingesetzt habe: übernimm jene, die bereits in meinem aktuellen Lebenslauf genannt werden, und ergänze durch Ableitung (Sprachen, Frameworks, Datenbanken, Tools) gemäss meiner Position und Periode. Markiere jene, die du abgeleitet hast, damit ich sie überprüfen kann.
>
> ### 🧩 Schlüsselkompetenzen
>
> - Leite, wenn möglich, meine verschiedenen **Kernkompetenzen** ab und gruppiere sie wie in der Vorlage nach Kategorien, mit einem Kompetenzlevel.
>
> ### 📦 Aus meinem aktuellen Lebenslauf zu extrahierende Informationen
>
> Nimm in den neuen Lebenslauf auf:
>
> - meine **Kontaktdaten** (Name, Adresse, Telefon, E-Mail, Geburtsdatum)
> - meine **Sprachen** mit Niveaustufen
> - meine **Abschlüsse** (Ausbildung)
> - meine **Weiterbildungen in der Freizeit** (Weiterbildungen / Selbststudium)
> - den Abschnitt **Sonstiges mit meinen Interessen** (Interessen, Sonstiges)
>
> ### 🌟 Abschnitt Mein Profil
>
> - Verfasse einen kurzen Text, der meinen Werdegang möglichst gut zur Geltung bringt.
> - Lass meine **drei Hauptstärken** hervorstechen: Jede muss in einer der drei Karten der Vorlage landen (eine Karte = ein kurzer Titel + ein Untertitel « Stärke & Bereich » + eine kurze Beschreibung), wie in `Lebenslauf.html`.
>
> ### ⛔ Verboten
>
> - Erfinde keine Fakten über meinen Werdegang: Wenn eine Information fehlt, markiere sie mit `[ZUSAMMENSTELLEN]`.

Vergiss nicht, dem Prompt beizufügen: deinen aktuellen Lebenslauf, `Lebenslauf.html`, `STAR_Prinzipien.md`.

⚠️ Überprüfe das Ergebnis immer — besonders die abgeleiteten Technologien und Kompetenzen — bevor du den Lebenslauf an einen Arbeitgeber schickst.

## Die Tools, die ich nutze

Heute schreibe ich nichts mehr selbst — alles läuft über diese Tools:

- **[Handy](https://handy.computer/)**: mein *Voice-to-Text*-Tool. Ich diktiere alles statt zu schreiben — es verwandelt meine Stimme in Text.
- **[Pi](https://pi.dev/)**: mein Code-Agent. Es führt die Aufgaben (Dateien erstellen, Änderungen, PDF-Exporte usw.) anhand meiner diktierten Anweisungen aus.
- **Qwen3.5-35B-A3B (MLX 6-bit)**: das lokale LLM, das ich nutze.
- **[OMLX](https://omlx.ai/)**: die Engine, die mein LLM lokal laufen lässt. ⚠️ OMLX funktioniert nur unter **macOS**. Wenn du Windows nutzt, ist die Variante **[Ollama](https://ollama.com/)** zu verwenden.

## Tipps

- Passe den Inhalt immer an **jedes Unternehmen und jede Stelle** an: Kopiere keinen Lebenslauf und kein Schreiben eins zu eins.
- Lies `AIDA_Prinzipien.md`, bevor du dein Bewerbungsschreiben verfasst — das verändert alles. 🙂
- Lies `STAR_Prinzipien.md`, bevor du deine Berufserfahrungen im Lebenslauf beschreibst.
- Für Stellen in der Deutschschweiz werden Lebenslauf und Schreiben **auf Deutsch** erwartet (so sind auch die Beispiele in diesem Repo).

Viel Erfolg bei der Stellensuche! 💪
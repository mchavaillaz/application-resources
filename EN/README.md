# Application Resources — Bob Sponge

Hi! 👋

This repo contains resources I prepared for my job search in the German-speaking part of Switzerland. You can use them as templates (resume and cover letter, pitch, AIDA and STAR methods) and adapt them to your own profile.

## Repo Contents

| File | Description |
|---|---|
| `Resume.html` | My resume, in HTML format. This is the main document for applications. |
| `Cover_Letter.html` | My cover letter, in HTML format, based on the AIDA structure. |
| `AIDA_principles.md` | The guide explaining the AIDA method for writing a cover letter: **A**ttention → **I**nterest → **D**esire → **A**ction. Read it before you write your letter! |
| `STAR_principles.md` | The guide explaining the STAR method for describing work experience in a resume: **S**ituation → **T**ask → **A**ction → **R**esult. Read it before you describe your experience! |
| `Elevator_Pitch.md` | My elevator pitch, useful for introducing yourself verbally or as an email opening. |
| `Profile_picture.png` | My photo (used in the resume). |
| `Signature.png` | My scanned signature (used in the cover letter). |
| [Competencies and skills in ICT format](https://docs.google.com/document/d/1jvGUBZwYTjIzEL0-2AAjlW7bvHzwN4Wp4OIseWEptlQ/edit?usp=sharing) | I filled out this document using the standard ICT format to describe my various skills. Feel free to copy it and fill it in with your own. You can then export it as PDF — it is sometimes recognized and appreciated by HR departments. You can find more information about recognized ICT roles in Switzerland on the swissICT website: [rollen-der-ict.ch](https://www.rollen-der-ict.ch/). |

## How to Export HTML Files to PDF

Resumes and cover letters are in **HTML** format so they are easy to modify. To get a PDF to send to employers, use **Google Chrome from the command line** (*headless* mode — no need to open the browser).

Open a terminal, go to the resources folder (for example `EN/`), then run the command corresponding to your system (commands are given for **macOS** first, then for **Windows**):

### macOS

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=Resume.pdf Resume.html

"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=Cover_Letter.pdf Cover_Letter.html
```

### Windows (PowerShell, adapt the path to your installation)

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --print-to-pdf=Resume.pdf Resume.html

& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --print-to-pdf=Cover_Letter.pdf Cover_Letter.html
```

The PDF is generated in the current folder. ✨

## Using AI to Write Your Cover Letter

Here is the method I use: save the job description in **HTML** format (for example by saving the job posting page), then ask an AI (ChatGPT, Claude, etc.) to modify the cover letter using that description as context.

Typical prompt to adapt:

> ### 🎯 Goal
>
> I want to apply for this job opening.
>
> ### 📎 Context
>
> The job description is in the attached file `job-description.html`: use it as the main context.
>
> ### ✍️ Task
>
> Modify the cover letter `Cover_Letter.html` so that it responds to this specific job opening.
>
> ### 📐 Rules to Follow
>
> - Strictly follow the AIDA principles described in `AIDA_principles.md` (**A**ttention → **I**nterest → **D**esire → **A**ction).
> - In each paragraph, **bold one sentence** that stands out on first read and conveys the paragraph's key point — the reader should be able to grasp the essentials just by skimming the letter.
> - Keep the letter to one page maximum.

Don't forget to attach to the prompt (or tell the AI): the job description in HTML, `Cover_Letter.html` and `AIDA_principles.md`.

## Using AI to Write Your Resume

Same principle: you give your **current resume** to an AI, and it generates a resume in **my format** (use `Resume.html` as the structure and layout template).

Typical prompt to adapt:

> ### 🎯 Goal
>
> Here is my current resume (`my-resume.txt` or `my-resume.pdf` attached). Write me a new resume, reusing exactly the structure and format of `Resume.html` (my template resume), and produce it in HTML format.
>
> ### ✍️ Rules for Work Experience
>
> - For each experience, follow the STAR format described in `STAR_principles.md`: each experience must contain **Situation & Goal** (context and objective), **My Contribution** (my concrete contributions), **Result** (results achieved) and **Tech Stack**.
> - Deduce the technologies I used: reuse those already mentioned in my current resume, and complete by deduction (languages, frameworks, databases, tools) according to my role and the period. Flag the ones you deduced so I can verify them.
>
> ### 🧩 Key Skills
>
> - Deduce, as best as possible, my different **core competencies** and group them by category as in the template, with a proficiency level.
>
> ### 📦 Information to Extract from My Current Resume
>
> Include in the new resume:
>
> - my **contact details** (name, address, phone, email, date of birth)
> - my **languages** with levels
> - my **degrees**
> - my **continuing education in my free time**
> - the **other section with my interests**
>
> ### 🌟 Profile Section
>
> - Write a short text that showcases my background as effectively as possible.
> - Bring out my **three main strengths**: each one must land in one of the three cards in the template (a card = a short title + a subtitle "strength & field" + a short description), as in `Resume.html`.
>
> ### ⛔ Forbidden
>
> - Do not invent any facts about my background: if information is missing, mark it as `[TO BE COMPLETED]`.

Don't forget to attach to the prompt: your current resume, `Resume.html`, `STAR_principles.md`.

⚠️ Always verify the result — especially the deduced technologies and skills — before sending the resume to an employer.

## The Tools I Use

Nowadays, I don't write anything myself anymore — everything goes through these tools:

- **[Handy](https://handy.computer/)**: my voice-to-text tool. I dictate everything instead of writing — it transforms my voice into text.
- **[Pi](https://pi.dev/)**: my coding agent. It executes tasks (file creation, modifications, PDF exports, etc.) based on my dictated instructions.
- **Qwen3.5-35B-A3B (MLX 6-bit)**: the local LLM I use.
- **[OMLX](https://omlx.ai/)**: the engine that runs my LLM locally. ⚠️ OMLX only works on **macOS**. If you're on Windows, the alternative is to use **[Ollama](https://ollama.com/)**.

## Tips

- Always adapt the content to **each company and each position**: don't copy a resume or letter as is.
- Read `AIDA_principles.md` before writing your cover letter — it changes everything. 🙂
- Read `STAR_principles.md` before describing your work experience in the resume.
- For openings in German-speaking Switzerland, the resume and letter are expected **in German** (that's the case for the examples in this repo).

Good luck with your search! 💪
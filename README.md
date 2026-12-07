# Vocab Exercise Generator

A lightweight web app that turns a list of target vocabulary words into fill-in-the-blank sentence worksheets using authentic dictionary example sentences, with one-click export to **TXT**, **DOCX**, and **PDF**.

- **Live App:** [vocabgen.chriskwok.dev](https://vocabgen.chriskwok.dev)
- **Project Write-up:** [chriskwok.dev/projects/vocab-exercise-generator](https://chriskwok.dev/projects/vocab-exercise-generator)
- **Backend API:** [Chris4496/VocabSentenceGeneratorApi](https://github.com/Chris4496/VocabSentenceGeneratorApi)

## Features

- **Word List to Worksheet:** Paste vocabulary words (one per line) to generate numbered fill-in-the-blank sentences with an answer key.
- **Authentic Examples:** Sources real example sentences from online dictionaries rather than synthetic templates.
- **Multi-Format Export:** Download ready-to-print worksheets as `.txt`, `.docx`, or `.pdf`.

## Tech Stack

- Svelte, Vite, Tailwind CSS

## Local Development

```bash
git clone https://github.com/Chris4496/VocabSentenceGeneratorFront.git
cd VocabSentenceGeneratorFront
pnpm install
pnpm dev
```

Build for production:

```bash
pnpm build
```

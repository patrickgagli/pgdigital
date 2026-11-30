---
created: '2026-11-21'
tags: []
status: inbox
---

# Overview

## GitHub Copilot

### CLI

```bash
$ gh copilot explain "sudo apt-get"   # Explain a command
$ gh copilot suggest "Undo the last commit"   # Suggest a command
```

### IDE

#### General software questions

- Tell me about Python frameworks.
- Step-by-step tutorial on how to set up JWT authentication on Django.
- How to create an Express app.
- `@terminal` how to update an npm package.
- Questions about a project.

#### Use the `@workspace` chat participant

- `@workspace` how are notifications scheduled?

#### Use chat variables

Use chat variables like `#selection`, `#file`, `#editor`, `#codebase`, or `#git`.

- `#file:gameReducer.js #file:gameInit.js` how are these files related?

#### Set up a new project

Use the `/new` slash command to set up a new project:

- `/new react app with typescript`
- `/new python django web application`
- `/new node.js express server`

#### Fix errors in code

Use the `/fix` slash command to fix errors in code:

- `/fix this code has a syntax error`
- `/fix this code has a bug`

#### Improve or refactor code

Make general requests to improve or refactor code:

- Make this code more efficient.
- How would you improve this code?
- Add error handling to this function.
- Translate this code to C#.
- Refactor this code to use a different design pattern.

#### Write tests

Use the `/tests` slash command to write tests for a function:

- `/tests for the add function`
- `/tests using the Jest framework`
- `/tests ensure the function rejects an empty list`

#### Ask questions about VS Code

Use the `@vscode` chat participant to ask specific questions about VS Code:

- `@vscode` tell me how to debug a Node.js app.
- `@vscode` how do I change my Visual Studio Code colors?
- `@vscode` how can I change key bindings?

#### Ask questions about the command line

Use the `@terminal` chat participant to ask specific questions about the command line:

- `@terminal` find the largest file in the src directory.
- `@terminal #terminalLastCommand` explain the last command and any errors.

### Debugging

```bash
$ copilot-debug file_name   # Debug a file
```

## Choosing LLMs for Copilot

Consider:

- Reasoning and accuracy (how deep/logical the model’s code understanding is).
- Context window (how much code or discussion it can see at once).
- Latency and cost (how fast it responds and roughly how much it costs per token).
- Specialized “style” or creativity (e.g. conversational tone, creative naming, etc.).

Below is a quick-reference matrix, then some task-based guidance.

| Model | Reasoning & Accuracy | Context Window | Latency/Cost | “Flavor” / Notes |
|---|---|---|---|---|
| GPT‑4.1 (Preview) | ★★★★★ (top tier) | up to ~128K† | High / $$$ | Best for deep design, multi-file refactors, architectural suggestions. |
| GPT‑4.0 | ★★★★☆ | ~32K | Medium-High | Very strong general code tasks; slightly lower cost than 4.1. |
| Claude 3.7 Sonnet | ★★★★☆ | ~100K | Medium-High | Great “thoughtful” explanations, doc-style code reviews. |
| Gemini 2.5 Pro (Preview) | ★★★★☆ | ~64K | Medium-High | Strong on multi-modal / examples; good for exploratory tasks. |
| o4-mini (Preview) | ★★★☆☆ | ~16K | Medium | Good balance of speed + capability for most day-to-day coding. |
| o3-mini | ★★☆☆☆ | ~8K | Low-Medium | Fast, cheap; ok for trivial snippets, simple helpers. |
| o1 (Preview) | ★★★☆☆ | ~16K | Low-Medium | “Base” GPT-like: reliable for straightforward completion tasks. |

### Task-by-task recommendations

1. **High-complexity design and refactoring**

   **Use:** GPT-4.1 Preview or GPT-4.0. **Why:** The extra reasoning headroom + large context lets you rearchitect modules, understand cross-file dependencies, and generate detailed design docs.

2. **Deep explanations and code reviews**

   **Use:** Claude 3.7 Sonnet or Gemini 2.5 Pro. **Why:** They specialize in “thinking aloud,” offering bullet-point feedback, high-level suggestions, and contextual examples.

3. **Multi-file or long-context workflows**

   **Use:** GPT-4.1 (128K window) or Claude 3.7 Sonnet (100K window). **Why:** When you want the model to see an entire repo or large code dump in a single prompt.

4. **Everyday autocompletion and snippets**

   **Use:** o4-mini (Preview). **Why:** Strikes the best balance of speed, cost, and adequacy for routine helper functions, CRUD scaffolding, or small algorithmic snippets.

5. **Ultra-fast, low-cost helpers**

   **Use:** o3-mini. **Why:** Tiny tasks—e.g. regex helpers, single-function stubs—don’t need heavyweight reasoning engines.

6. **Prototype chatbots and conversational agents**

   **Use:** Gemini 2.5 Pro or Claude 3.7 Sonnet. **Why:** Both excel at dialogue flow, maintaining persona, and handling turn-by-turn context.

7. **Creative naming, documentation, and blog posts**

   **Use:** GPT-4.1 or GPT-4.0 for depth; Claude Sonnet for style. **Why:** You get richer vocabulary, varied tone, and can ask for iterative style tweaks.

### Putting it all together

- Map your task: high-complexity, long-context, or creative?
- Scan the matrix above for the few models that match your needs.
- Try a quick benchmark: give each candidate a small representative prompt and compare output quality, speed, and cost.
- Lock in, but stay flexible—your next project might demand a different balance!

## Common words to use in prompts

Enhance contrast, improve readability, ensure consistency, add responsiveness, implement best practices, optimize performance, streamline workflow, simplify process, clarify instructions, expand functionality, condense information, reorganize layout, reformat code, rework design, redesign interface, redevelop features, refactor code, rephrase text, reword content, revise structure, update documentation, modernize approach, upgrade system, enhance user experience, boost efficiency, increase accessibility, enrich content, amplify impact, strengthen security, fortify defenses, safeguard data, protect privacy.

## Document-focused prompts

### Summarize a document

- Résumer chaque section du document en 2-3 phrases, respecter les titres des sections telles que proposées dans le document.
- Résumer et synthétiser chaque section du document en une liste à puces, reprenant les concepts principaux.

### Create a study guide

- Faire une fiche de révision en une page du document.
- Faire une fiche de révision de `<nom_de_la_matière>` en une page sur les ...

### Create a summary

- Créer un résumé concis du document en une ou deux phrases.
- Créer un résumé détaillé du document en plusieurs paragraphes.

### Create a checklist

- Créer une liste de contrôle des points importants du document.
- Créer une liste de tâches à partir des actions suggérées dans le document.

### Create a presentation

- Créer un document dans #attachment:presentation.md  pour réaliser un PowerPoint de présentation d'une dizaine de slides à partir de #attachment:note.md
- Créer une présentation PowerPoint moderne et professionnelle à partir du document presentation.md en respectant la structure et les points clés du contenu.

### Extract key points

- Extraire les points clés de chaque section du document.
- Extraire les concepts principaux et les présenter sous forme de liste à puces.

### Convert a document to a quiz

- Convertir le document en un QCM de 10 questions avec 4 options de réponses chacune, et indiquer la bonne réponse pour chaque question.

### Explain a document

- Expliquer le document à un expert dans le domaine.
- Expliquer le document en utilisant des analogies simples.
- Expliquer le document en utilisant des exemples concrets.
- Expliquer le document en utilisant des schémas ou des diagrammes.

### Translate a document

- Traduire le document en anglais.
- Traduire le document en français.

## Markdown-focused prompts

- **Convert a document to Markdown:** Convert this document to Markdown format, preserving all headings, lists, and formatting.
- **Generate a table of contents:** Generate a Markdown table of contents for this document, based on the headings.
- **Format a Markdown document:** Format this Markdown document to improve readability, ensuring consistent heading levels, spacing, and list formatting.
- **Summarize a Markdown document:** Summarize the key points of this Markdown document in a concise paragraph.
- **Extract code snippets:** Extract all code snippets from this Markdown document and present them in a separate section.
- **Convert Markdown to HTML:** Convert this Markdown document to HTML format, preserving all formatting and structure.
- **Convert Markdown to PDF:** Convert this Markdown document to PDF format, ensuring proper formatting and layout.
- **Convert Markdown to Word:** Convert this Markdown document to latest Word format, ensuring proper formatting, structure and layout.
- **Generate a checklist:** Generate a Markdown checklist based on the action items mentioned in this document.
- **Create a template:** Create a Markdown template for a project README, including sections for installation, usage, and contribution guidelines.
- **Improve Markdown formatting:** Improve the formatting of this Markdown document to enhance readability and visual appeal, ensuring consistent use of headings, lists, and code blocks. Use best practices. Justify structure and content.
- **Generate a summary:** Generate a Markdown summary of this document, highlighting the main points and key takeaways in a concise format.
- **Fix and refactor a Markdown page:** Fix and refactor the Markdown page. Use best practices. Justify structure and content. Enhance the page for better display. Improve the page for better readability and maintainability.

## Project management prompts

1. **Audit the codebase:** Audit the codebase to identify areas for improvement, potential issues or bugs, and security vulnerabilities. Use pytest, pytest-asyncio, pytest-cov, and Ruff to run tests, check coverage and perform static code analysis. Fix the identified issues and vulnerabilities. Update copilot-instructions.md file accordingly.
2. **Review the documentation:** REVIEW the current documentation, IDENTIFY gaps or outdated information, and UPDATE the relevant files accordingly.
3. **Create a project structure:** Create folder structure and contents based on the project requirements.
4. **Organize a checklist:** Fix the checklist, remove duplicate or irrelevant items and put it in a clear and organized format, ensuring all tasks are actionable and properly categorized.
5. **Audit a website:** Audit le site web, identifie les points à améliorer en termes de performance, sécurité, et expérience utilisateur, propose des recommandations pour les corriger et mets le rapport d'audit dans le fichier audit.md.
6. **Use attached files:** Use relevant content from attached files to update accordingly.
7. **Create a press release template:** Utiliser les contenus appropriés des fichiers attachés pour créer un template de communiqué de presse.
8. **Generate a project .gitignore file:** Generate a project-appropriate .gitignore file, including common patterns for the programming language and framework used, as well as any additional files or directories that should be excluded from version control.
9. **Generate a project README template:** Create a project README template, including sections for project description, installation instructions, usage guidelines, contribution guidelines, and license information.
10. **Generate a project .env.example file:** Create a project-appropriate .env.example file, including environment variables required for the project, with placeholders for sensitive information such as API keys and database credentials.
11. **Update project name:** Change stale old project-name with the new actual one : <new-project-name>. fix any project name related issues, path related issues and other issues. #codebase
12. **Créer la matrice de règles métier :** Crée la matrice de règles, statuts, formats, validations ou liens métier dans #attachment:Matrice.md
13. **Traduire les besoins confirmés et la matrice métier en permissions API:** Traduire les besoins confirmés et la matrice métier en permissions API, portées de données, délégations et tests ; ne pas les mapper implicitement sur les rôles techniques existants. 
14. **Intégrer les contrôles et affectations de scope:** Poursuivre l'intégration de ces contrôles et des affectations de scope aux endpoints des domaines métier restants.
15. **Tester les contrôles de permissions:** Choisir un premier domaine métier pour appliquer et tester les contrôles de permissions et les délégations.
16. **Définir les règles de gestion des données:** Définir les catégories de données, la propriété, la rétention, l'archivage et les règles d'effacement.
17. **Décider de la base cible et migration:** Décider de la base cible et établir l'approche de migration depuis SQLite si PostgreSQL est retenu.
18. **Implémenter les parcours et le portail complet:** Implémenter les parcours de ... et le portail ... complet.
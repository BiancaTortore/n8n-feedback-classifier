# n8n Feedback Classifier

An n8n workflow that turns raw in-app feedback emails into a clean, prioritised log in Google Sheets. It uses Claude Haiku to classify free-text comments and sends an alert when a user reports a bug.

It runs in production for **English on Board**, my maritime English learning app for Spanish-speaking deck officers.

![Workflow in the n8n editor](docs/workflow.png)

## The problem

Every time a learner rates a lesson in English on Board, the app sends a feedback email. The email has a fixed part (star rating, lesson, device, whether the comment may be published) and an optional free-text comment.

Reading those emails one by one does not scale. It is easy to miss a bug report buried between five-star ratings, and there is no single place to see trends. I wanted every piece of feedback to land as one row in a spreadsheet, already tagged by type and priority, with bugs pushed to me straight away.

## How it works

```
Gmail trigger (hourly poll, filtered by sender + subject)
        │
        ▼
Leer feedback ─── Code (JavaScript): parses the fixed fields with regex
        │
        ▼
Clasificar con IA ─── Basic LLM Chain + Claude Haiku
        │              input: rating, lesson, comment only
        │              output: JSON {tipo, prioridad, resumen}
        ▼
Armar fila ─── Code (JavaScript): merges parsed fields + model output,
        │      flags the row as "Revisar" if the model reply is not valid JSON
        ▼
Guardar en planilla ─── Google Sheets: append row
        │
        ▼
¿Es un error? ─── IF Tipo == "Error"
        │ true
        ▼
Avisarme por mail ─── Gmail: send alert
```

Node names are in Spanish because the workflow was built for my own use. The table below translates them.

| Node | Type | Role |
|---|---|---|
| Nuevo feedback en Gmail | Gmail Trigger | New feedback email |
| Leer feedback | Code | Parse fixed fields |
| Clasificar con IA | Basic LLM Chain | Classify the comment |
| Anthropic Chat Model | Claude Haiku | Model used by the chain |
| Armar fila | Code | Build the row, catch bad model output |
| Guardar en planilla | Google Sheets | Append the row |
| ¿Es un error? | IF | Is it a bug report? |
| Avisarme por mail | Gmail | Alert me |

## Design choice: code for exact fields, AI only for free text

The central design decision is to split the work by what each tool is good at.

- **Deterministic fields are parsed by code.** The rating, lesson, device and publish consent always appear in the same format, so a regex extracts them exactly. These values are never sent through the model, so the model cannot paraphrase a lesson name, round a score or invent a device.
- **Only the free-text comment needs judgement.** Deciding whether "some answers appear before I can type them" is a bug, a content question or a suggestion is a language task, so that is the only thing the model sees. It gets the rating and lesson as context.
- **The model answers in a constrained format.** The prompt asks for JSON only, with a fixed set of values for `tipo` (`Error`, `Duda de contenido`, `Sugerencia`, `Elogio`, `Sin comentario`) and clear rules for `prioridad` (`Alta` / `Media` / `Baja`).

This keeps the AI part small, cheap and easy to audit. Most of the row is guaranteed correct by construction, and only `Tipo`, `Prioridad` and `Resumen` depend on the model.

## Human review instead of silent failure

LLM output is not guaranteed to be valid JSON. The `Armar fila` node strips any Markdown code fences and tries to parse the reply:

```js
try { ai = JSON.parse(String(item.json.text || '').replace(/```json|```/g, '').trim()); }
catch (e) { ai = { tipo: 'Revisar', prioridad: '', resumen: String(item.json.text || '') }; }
```

If parsing fails, the workflow does **not** stop and does **not** drop the feedback. The row is still saved with `Tipo = "Revisar"` ("review"), an empty priority and the model's raw reply in `Resumen`. Filtering the sheet by `Revisar` gives a person the list of items that need a manual look. All the fields parsed by code are still in the row, so nothing is lost.

## Example output row

A real row from the production sheet:

| Fecha | Puntaje | Dónde | Tipo | Prioridad | Resumen | Comentario | Publicable | Dispositivo |
|---|---|---|---|---|---|---|---|---|
| 2026-12-03T18:33:40.000Z | 4 | Lesson 1 · Bow, stern, port & starboard | Error | Media | En lesson 1 (Bow, stern, port & starboard), algunas respuestas aparecen antes de que el usuario pueda escribirlas. | Algunas respuestas aparecen antes de poder escribirlas | no | Android · App 1.0 · 2026-12-03T18:33:40.306Z |

The model classified the comment as an `Error` with `Media` (medium) priority, since it is a bug that does not block the app. Because `Tipo` is `Error`, the workflow also sent an alert email.

Column meanings: date, rating (1–5), where (lesson), type, priority, one-line summary, original comment, consent to publish, device / app version.

## Setup

1. **Import.** In n8n, go to *Workflows → Import from File* and choose `workflow.json`.
2. **Credentials.** All credentials were removed from the export. Create these and select them in the matching nodes:
   - **Gmail OAuth2**: used by `Nuevo feedback en Gmail` and `Avisarme por mail`.
   - **Google Sheets OAuth2**: used by `Guardar en planilla`.
   - **Anthropic API key**: used by `Anthropic Chat Model` (Claude Haiku). Pick any Claude model available to your key from the model list.
3. **Replace the placeholders:**

   | Placeholder | Node | Replace with |
   |---|---|---|
   | `YOUR_APP_SENDER_EMAIL` | Nuevo feedback en Gmail (search filter) | The address your app sends feedback from |
   | `YOUR_SHEET_ID` | Guardar en planilla | The ID of your Google Sheet (from its URL) |
   | `YOUR_NOTIFICATION_EMAIL` | Avisarme por mail | Where bug alerts should go |

4. **Prepare the sheet.** Put these headers in row 1 of the first tab, exactly as written, because the node maps columns by name: `Fecha`, `Puntaje`, `Dónde`, `Tipo`, `Prioridad`, `Resumen`, `Comentario`, `Publicable`, `Dispositivo`. If your tab is not the first one, reselect it in `Guardar en planilla`.
5. **Adapt the parser if needed.** `Leer feedback` expects the English on Board email format: a `(N/5)` rating, a `Where:` line followed by the comment, then `Rank:`, a `May be published on …:` line and a `Device:` line. If your emails differ, adjust the regular expressions in that node.
6. **Activate** the workflow. The trigger polls Gmail every hour.

## Possible improvements

- Validate `tipo` and `prioridad` against the allowed values, and send unexpected values to `Revisar` as well, not only unparseable replies.
- Add an alert for `Revisar` rows so they do not wait for a manual check of the sheet.
- Use n8n's structured output parser to enforce the JSON schema at the chain level.

## Tech

n8n · JavaScript (Code nodes) · Anthropic Claude Haiku via LangChain nodes · Gmail API · Google Sheets API

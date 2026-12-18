# Machaque: how to write a unit

You are writing drill items for a personal Spanish app for one advanced learner (B1+ → C1, American, finished Duolingo). The app is text-only. It drills one grammatical structure per unit, hard and repetitively, with many variations: every person (yo, tú, él/ella/usted, nosotros, **vosotros**, ellos/ustedes), affirmative/negative, statements and questions, varied verbs (regular, stem-changing, irregular: ser, ir, haber, hacer, tener, poner, venir, decir, saber, poder, salir, traer, conocer, oír, caber, dar, estar…).

The model to imitate is `/home/claude/machaque-repo/source/items.py` (units 33 and 35, already reviewed). Read it first. Use the same helper functions.

## Output

Write ONE file: `/home/claude/machaque-repo/source/units/uNN.py` (two-digit unit number), containing exactly:

```python
from items import T, G, M
UNIT = {
    "n": NN,
    "title": "<a short model sentence in Spanish, like 'Espero que lleguéis a tiempo'>",
    "struct": "<the structure in a few Spanish words>",
    "note": "<default one-line feedback in Spanish explaining the rule>",
    "items": [ ... 50 items ... ],
}
```

Then run `cd /home/claude/machaque-repo/source && python3 -c "import sys; sys.path.insert(0,'units'); import uNN; print(len(uNN.UNIT['items']))"` to make sure it imports.

## Item types (mix: about 32 T, 10 G, 8 M)

- `T(english_prompt, accepted, cue="", note="", w=False, fs="", fe="")` — translate English → Spanish.
  - `accepted` is a list of every natural correct Spanish answer, first = the model answer. Be thorough: synonyms (coger/tomar, acabar/terminar, enfadarse/molestarse where natural), word-order variants, pronoun placement variants (se lo tengo que decir / tengo que decírselo), with/without optional "que" omissions that are actually grammatical, tú vs usted only if the cue allows both. A learner who writes correct, natural Peninsular Spanish that respects the cue must be accepted. Do NOT list variants that differ only in: capitalization, punctuation, accents, explicit subject pronouns (yo/tú/él…), or -se vs -ra subjunctive — the checker already handles those.
  - `cue` pins anything the English leaves open: "tú", "usted", "vosotros", "ustedes", or a verb to use ("use esperar"), or a register "(a un amigo, coloquial)". If the English "you" is ambiguous, ALWAYS give a cue.
  - `fs` / `fe`: Spanish words given pre-filled at the start / end of the answer because they test nothing (names, places, set objects: fe="el Vega Sicilia."). Every accepted answer must start with fs and end with fe exactly. Use on ~6–10 items where the tail is just vocabulary.
- `G(spanish_with_blank, answer, note="", w=False)` — fill in the blank. Format the blank as `___ (infinitive, subject)` e.g. `"Espero que ___ (venir, vosotros) pronto."`. `answer` = only the text of the blank (string or list of acceptable strings). The context must force the answer: no other tense/mood should also be grammatical.
- `M(spanish_or_english_stem, options, note="", w=False, cue="")` — multiple choice, 4 options, FIRST is correct. Distractors must be clearly wrong (wrong mood, wrong person, wrong tense), never a second correct answer. Use for fine distinctions (indicative vs subjunctive, infinitive vs que + subjunctive, que vs de que, etc.).

## Content rules

- Spain Spanish only: vosotros (in at least 8 items), Peninsular vocabulary (coche, ordenador, móvil, piso, coger, vale, zumo, gafas, aparcar, conducir, el metro, la nevera…). "Le" for male persons is fine (also accept "lo").
- Past subjunctive, when it appears, uses -ra forms.
- Every English prompt must be natural English an American would say. Many present-subjunctive prompts are naturally English infinitive constructions ("I want you to come" → "Quiero que vengas"). Mix in "I hope…", "I'd rather…", "Tell her to…", etc.
- Vocabulary is a broad mix: daily life in Spain, food and wine, restaurants and bars, travel, work, family, friends, news, neighbours, the doctor, shopping. Not mostly wine.
- About 5 items per unit in everyday colloquial register (cue "(a un amigo, coloquial)" or similar), using things like "vale", "venga", "es que", "tío", "a ver si", "¡Ojalá!", "me da igual que…".
- Contrast items: include several items where the SAME trigger family takes the indicative or infinitive, so the learner must decide (e.g. "Quiero ir" vs "Quiero que vayas"; "Creo que viene" vs "No creo que venga").
- Weaving (units 2 and up): about 6 items with `w=True` that combine this unit's structure with a structure from an EARLIER unit (list of earlier units below). Put them at the end of the list. From unit 13 on, weaving items usually put an earlier unit's trigger into the past (e.g. unit 10's para que → para que + imperfect subjunctive) or mix this unit's structure with the present perfect subjunctive, ojalá, time clauses or commands from units 7–12.
- `note`: one short line in Spanish, explaining the point of THAT item (irregular form, trigger, why subjunctive). Leave it "" to use the unit's default note. Never write English in notes.
- Sentences: 6–18 words. Vary sentence length and person. Don't repeat the same verb more than 3 times in the unit.
- Order the list so types are mixed (not all T then all G), with weaving items last.

## The syllabus (units 1–12, Block A — present subjunctive)

1. Wishes and hopes: querer, preferir, esperar, desear que — Espero que lleguéis a tiempo.
2. Influence: pedir, aconsejar, exigir, recomendar, decir (command), prohibir, dejar que — Os pido que no hagáis ruido.
3. Emotion: alegrarse de que, molestar que, temer que, encantar que, sentir que, dar miedo/pena que — Me molesta que siempre llegue tarde.
4. Impersonal judgments: es lógico / raro / importante / necesario / mejor / una pena que; vs es verdad / está claro / es obvio que + indicative — Es lógico que estén cansados.
5. Doubt and denial vs belief: no creo que, dudo que, no es cierto que, no pienso que vs creo que / pienso que / estoy seguro de que + indicative; ¿crees que…? — No creo que tenga razón.
6. Probability: quizás, tal vez, posiblemente, probablemente (subj.) vs a lo mejor, igual (ind., colloquial) — Tal vez venga mañana.
7. Ojalá + present subjunctive (and ojalá que), for hopes about the present and future — Ojalá haga buen tiempo el sábado.
8. Present perfect subjunctive: haya + participle, after every earlier trigger, for completed actions — Espero que hayáis terminado ya. / No creo que lo haya visto.
9. Unknown or nonexistent antecedent: busco / necesito / no hay nadie / no conozco a nadie que + subj.; contrast with a known antecedent + indicative (tengo un amigo que habla…) — No hay nadie aquí que lo sepa.
10. Purpose: para que, a fin de que, con el fin de que + subj. vs para + infinitive (same subject) — Te lo explico para que lo entiendas.
11. Future time clauses: cuando, en cuanto, tan pronto como, hasta que, mientras + subj. for the future; contrast with habitual/past + indicative (cuando llego, cuando llegué); no future tense after cuando — Cuando llegues, llámame.
12. Commands: affirmative and negative imperative with pronouns (dímelo / no me lo digas), all persons incl. vosotros (sentaos, no os sentéis) and usted/ustedes; que + subj. for indirect commands (que lo haga él, que pase) — No se lo digáis.

## Block B (units 13–26) — past subjunctive and sequence of tenses

Every Block A trigger comes back in the past. Rules for these units, on top of everything above:

- Forms: imperfect subjunctive in -ra only, built on the 3rd-person plural preterite (tuvieron → tuviera, dijeron → dijera, fueron → fuera, pidieron → pidiera, durmieron → durmiera, leyeron → leyera, oyeron → oyera, trajeron → trajera, condujeron → condujera). Drill the irregular stems hard across units 13–18: ser/ir, estar, tener, hacer, poder, poner, saber, venir, decir, querer, haber, dar, traer, conducir, andar, caber, plus stem-changers (pidiera, sintiera, durmiera, prefiriera, siguiera). Nosotros forms carry the accent (viniéramos); the checker forgives a missing accent.
- Sequence of tenses: a past main verb (imperfect, preterite, pluperfect) or a conditional takes the imperfect subjunctive. Where the English is past, prompts and answers should be past.
- Peninsular present perfect: "me ha pedido que…" (today, this week) can take either the present or the imperfect subjunctive (me ha pedido que le ayude / que le ayudara). If you use the present perfect in an answer, accept both, or rewrite the English so only one reading fits. Where the English simple past could be either preterite or present perfect in Spain (e.g. "She asked me this morning…"), accept both main-clause tenses.
- Main-clause imperfect vs preterite: accept both where both are natural (quería que / quise que is NOT usually both; pidió que / pedía que often is). Don't accept a main-clause tense that changes the meaning.
- Contrast items: include several items where the learner must choose present vs imperfect subjunctive from the tense of the main verb (Quiero que vengas / Quería que vinieras), and, as in Block A, items where the same trigger takes the indicative or an infinitive.
- Never list -se forms in accepted answers (the checker turns -se into -ra). Never use -se in prompts, gaps or multiple-choice options; a multiple-choice distractor must never be the -se form of the correct answer.

| # | Structure | Model sentence |
|---|---|---|
| 13 | Imperfect subjunctive (-ra) after past wishes and preferences: quería, prefería, esperaba, deseaba, me habría gustado no; quería + infinitive vs quería que + subj. Forms are the focus of this unit. | Quería que vinieras conmigo. |
| 14 | Influence in the past: me pidió, nos aconsejó, les exigieron, os recomendó, me dijo (mandato) vs me dijo (información, indicativo), prohibieron, dejaba que, hizo que | Me pidió que le ayudara con la mudanza. |
| 15 | Emotion and impersonal judgment in the past: me molestaba que, le alegró que, temíamos que, me daba pena que, era raro / lógico / normal / importante / una pena que; vs era verdad / estaba claro que + indicative | Era raro que no contestara. |
| 16 | Doubt and denial in the past: no creía que, dudaba que, no pensaba que, no era cierto que, negó que vs creía / pensaba / estaba seguro de que + indicative; ¿creías que…? | No creía que fuera verdad. |
| 17 | Ojalá + imperfect subjunctive for unlikely or impossible present and future wishes (ojalá tuviera, ojalá estuvieras aquí), contrasted with ojalá + present subjunctive for real possibilities (ojalá venga vs ojalá viniera) | Ojalá tuviera más tiempo. |
| 18 | Como si + imperfect subjunctive (never indicative or present subjunctive after como si), in present and past narration; ni que + imperfect subjunctive (colloquial: ¡Ni que fuera tu padre!) | Habla como si lo supiera todo. |

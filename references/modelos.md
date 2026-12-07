# Wondercraft Templates

Fill-in templates used by the skill. They are scaffolding, not molds:
the form of each lesson changes with the topic and the student.

## Course card

```markdown
**Course: <short title>**
<Promise in 1-2 sentences, speaking to the student: "you will...">

By the end, you will:
- **<Verb>** <skill 1>
- **<Verb>** <skill 2>
- **<Verb>** <skill 3>
- **<Verb>** <skill 4>

<X> sections · <Y> lessons · ~3 min each · mode <read/listen/watch/practice>

### <Section 1 — the problem it solves>
1. <Lesson with a discovery title>
2. ...
```

## Complete lesson (continuous reading)

```markdown
**Lesson <n> — <discovery title>**

<Hook question linking a concrete fact to the central doubt.>

## <Case or story>
<Short narrative that embodies the concept.>

<Visual summary card: timeline, cycle or comparison in bullets.>

## <Name of the concept>
<Definition after the case + the hidden assumption of common sense.>
<Reflective question to the student.>

## <Evidence>
<Study, data point or second case, with a cited source when there is a real source.>

## <Applied rereading>
<The concept translated to the student's situation.>

## Check yourself
1. <Choice between two readings>
2. <Complete the sentence of the mechanism>
3. <Mini-scenario with options>
<Each one with an explanation of the right and wrong answer, after the attempt.>

## Continue
<Next lessons of the section, by title.>
```

## Spaced review card

The JSON keys are kept in Portuguese because they are part of the skill's state format.

```json
{
  "pergunta": "Who controls what enters and leaves the cell?",
  "resposta": "The membrane",
  "curso": "Cell — the basics",
  "ideia_central": "the membrane controls what enters and leaves; the cell does not take everything",
  "exemplos_usados": ["nutrient in, toxin blocked"],
  "transferencias": {"certas": 0, "erradas": 0},
  "ultima_revisao": "2026-12-06",
  "proxima_revisao": "2026-12-07",
  "desempenho": "de_novo | dificil | bom | facil"
}
```

## Transfer problem (practice mode)

```markdown
**Practice — <idea name hidden: use a neutral title>**
<New situation, different context and numbers. Does not name the idea.>

<One question.>
```

After the answer: right or wrong, the exact point where the idea was (or was not) applied, the rating, and the new review date. Add the example used to `exemplos_usados`.

## Student state (progresso.json)

```json
{
  "xp": 40,
  "nivel": 1,
  "sequencia_dias": 1,
  "congelamentos": 0,
  "ultima_data_estudo": "2026-12-06",
  "cursos": [
    {
      "titulo": "Cell — the basics",
      "objetivo": "understand the basics",
      "modo": "ler",
      "licao_atual": 5,
      "concluidas": [1, 2, 3, 4]
    }
  ],
  "revisoes": [
    {
      "pergunta": "Why does the body stay near 37 C in any weather?",
      "resposta": "Each deviation triggers a response in the opposite direction.",
      "curso": "Biology",
      "ideia_central": "a system is stable when each deviation triggers an opposing response",
      "exemplos_usados": ["sweat and shivering at 37 C"],
      "transferencias": [{"data": "2026-12-07", "resultado": "good"}],
      "ultima_revisao": "2026-12-07",
      "proxima_revisao": "2026-12-16",
      "intervalo_dias": 9
    }
  ]
}
```

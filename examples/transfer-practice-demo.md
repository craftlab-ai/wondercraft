# Demo: transfer practice (new problem, same idea)

Practice mode gives a new problem that uses the core idea from a past lesson, in a different context. The student learns whether they understood the idea or only recognized the example.

## Day 1: the lesson saves the idea apart from the example

Lesson 2 of the cell course ends. The skill stores:

```json
{
  "pergunta": "What controls what enters and leaves the cell?",
  "resposta": "The membrane",
  "curso": "Cell — the basics",
  "ideia_central": "a boundary that chooses what crosses is what keeps a system alive",
  "exemplos_usados": ["nutrient in, toxin blocked"],
  "transferencias": {"certas": 0, "erradas": 0},
  "ultima_revisao": "2026-12-06",
  "proxima_revisao": "2026-12-07",
  "desempenho": "bom"
}
```

## Day 2: `/praticar`

**Tutor:** Yesterday's idea, new situation.

A hospital ward keeps infection low. Everyone can enter the building, but only people who pass hand hygiene and a symptom check get into the ward. A new, very fast entrance without the check is proposed to cut waiting time. What happens to the ward's purpose, and which part of a cell does this remind you of?

(No cell, nutrient or toxin appears in the statement. The idea is the same; the example is not.)

**Student:** The fast entrance would let sick people in, so the ward stops protecting patients. It's like the membrane.

**Tutor:** Right, and you applied the idea, not the example: the selective boundary is what protects the inside. **+5 XP.** Rating: good.

The card is updated:

```json
{
  "ideia_central": "a boundary that chooses what crosses is what keeps a system alive",
  "exemplos_usados": ["nutrient in, toxin blocked", "hospital ward entrance"],
  "transferencias": {"certas": 1, "erradas": 0},
  "proxima_revisao": "2026-12-11",
  "desempenho": "bom"
}
```

Next time, a third context is used (for example, a bank vault or a country's customs), never one of the two in `exemplos_usados`.

## If the answer is wrong

**Student:** The ward should be faster, waiting is bad for patients.

**Tutor:** Speed matters, but look at what the check was doing: choosing who crosses. Without it the inside loses its protection. Same as a membrane that lets everything in. Let's try a third context tomorrow. Card back in 1 day.

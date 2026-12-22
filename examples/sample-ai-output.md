# Sample AI Output

Illustrative examples of what UaqytAI generates from a short teacher prompt. These samples are
**representative mock-ups** created for this showcase — they are not exported from a user's account.

---

## 1. Lesson plan (excerpt)

**Teacher input:** `Subject: Biology · Grade 6 · Topic: Photosynthesis`

**Generated (excerpt):**

> **Learning objective:** Explain how plants produce their own food through photosynthesis and
> identify the conditions required for the process.
>
> **Lesson stages**
>
> | Stage | Time | Teacher actions | Student actions |
> |---|---|---|---|
> | Start | 5 min | Show a plant in sunlight; ask what it needs to grow | Suggest ideas, recall prior knowledge |
> | Main | 35 min | Introduce the equation and the role of chloroplasts; guided tasks | Label a diagram, complete a worksheet, discuss in pairs |
> | End | 5 min | 3-2-1 reflection; preview next lesson | Share one new thing learned |
>
> **Descriptors (10 points):** identifies reactants and products · names where photosynthesis
> occurs · explains the role of light · …
>
> **Answers & common mistakes:** students often confuse respiration with photosynthesis —
> clarify the direction of gas exchange.

---

## 2. Quiz game (structure)

**Teacher input:** `Topic: Photosynthesis · 1 question shown`

```json
{
  "kind": "quiz",
  "title": "Photosynthesis",
  "questions": [
    {
      "question": "Where in the cell does photosynthesis happen?",
      "options": ["In the nucleus", "In chloroplasts", "In the vacuole", "In mitochondria"],
      "correct": 1,
      "explanation": "Chloroplasts contain chlorophyll, which captures light energy."
    }
  ]
}
```

The same structure powers single-player practice and live whole-class play by QR code.

---

## 3. Presentation outline

**Teacher input:** `Topic: Photosynthesis · Grade 6 · 6 slides`

1. **Title** — Photosynthesis (Biology · Grade 6)
2. **What is it?** — plants making food from light
3. **The equation** — carbon dioxide + water + light → glucose + oxygen
4. **Where it happens** — leaves and chloroplasts (with illustration)
5. **Why it matters** — oxygen and the food chain
6. **Check yourself** — three quick questions

Each slide is rendered into a styled PowerPoint and can be exported as PDF.

---

*Content is generated in Kazakh, Russian or English depending on the lesson language.*

# ACCA Flight

A quiz game for memorising ACCA formulas. You take off from London and fly as far as you can. Correct answers give you fuel, wrong answers burn it, and an empty tank means an emergency landing.

> **Status:** planning. Nothing is built yet; this README describes the first version.

## How to play

1. Take off from London with 2,000 km of fuel.
2. Answer a formula question. Each question flies you up to 500 km along the route.
3. **Correct:** you get more fuel.
4. **Wrong:** you get no fuel, lose some extra, and see the correct formula.
5. **Empty tank:** you make an emergency landing and the flight ends.
6. Try again and beat your longest flight, or make it all the way to Auckland.

## Fuel

Fuel is measured in the km it lets you fly. The tank holds up to 4,000 km.

| Answer         | Fuel change | Flying 500 km | Overall   |
| -------------- | ----------- | ------------- | --------- |
| Correct easy   | +500 km     | -500 km       | 0 km      |
| Correct medium | +700 km     | -500 km       | +200 km   |
| Correct hard   | +1,000 km   | -500 km       | +500 km   |
| Wrong          | -500 km     | -500 km       | -1,000 km |

Fuel from a correct answer is added before you fly. The loss for a wrong answer comes after, so with less than 500 km left you fly as far as you can and then land.

Two wrong answers at the start end the flight. With a full tank you can survive three in a row, but not four.

## Route

Distances are approximate.

| Stop      | Total distance from London |
| --------- | -------------------------- |
| London    | 0 km                       |
| Paris     | 350 km                     |
| Rome      | 1,450 km                   |
| Istanbul  | 2,800 km                   |
| Dubai     | 5,800 km                   |
| Mumbai    | 7,750 km                   |
| Singapore | 11,650 km                  |
| Sydney    | 17,950 km                  |
| Auckland  | 20,100 km                  |

At 500 km per question, reaching Auckland takes 41 questions.

## Questions

Questions are multiple choice, with four options, in two styles:

- **Name to formula:** "What is the formula for ROCE?"
- **Formula to name:** "Which ratio is current assets ÷ current liabilities?"

Wrong options come from other formulas in the list, from the same topic where possible. Formulas you have got wrong before come up more often.

## Formula list

All formulas live in one file, `formulas.json`, so you can add more without touching the game code:

```json
[
  {
    "name": "Return on capital employed (ROCE)",
    "formula": "Operating profit ÷ Capital employed × 100%",
    "topic": "Ratios",
    "difficulty": "easy"
  }
]
```

## First version

- [ ] Add the formula list
- [ ] Quiz with both question styles
- [ ] Fuel tank, distance and emergency landings
- [ ] Map showing the plane moving along the route
- [ ] Longest flight and past mistakes saved between games

It will be a web page that runs in the browser, with no account or internet connection needed.

## Later ideas

- Calculation questions with numbers to work out
- Choosing which topics or ACCA paper to practise
- A practice mode with unlimited fuel

## Game idea
Answer ACCA formula questions to fly around the world.
Right answer: travel further. Wrong answer: lose fuel.
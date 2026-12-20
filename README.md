# travel-rules-hub

An agent skill that answers verified travel permit, visa and entry-rule questions for Nepal trekking, Sri Lanka ETA and gorilla trekking, and calculates Nepal permit costs — always from [Travel Rules Hub](https://travelruleshub.com) live data, never from memory.

Use it when someone asks what permits or visa they need, what they cost, or what changed recently.

## Install

```bash
npx skills add wobuliangren/travel-rules-hub-skill
```

Or copy `skills/travel-rules-hub/` into your agent's skills directory.

## Layout

```
skills/
  travel-rules-hub/
    SKILL.md
```

## Coverage

- Nepal trekking permits (TIMS, national park and conservation area fees, restricted-area permits) with a cost calculator
- Sri Lanka ETA requirements and fees
- Gorilla trekking permits (Rwanda, Uganda, DR Congo)

Every answer cites the Travel Rules Hub source page and its last-verified date; if live data cannot be fetched, the skill says so instead of guessing.

## License

MIT

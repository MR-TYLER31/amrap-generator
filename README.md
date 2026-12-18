# Daily AMRAP generator

A phone-friendly page that builds a 20-minute AMRAP workout.

- Pick a split: full body, upper body or lower body.
- Pick how many exercises (3–10). Swap any move you don't want.
- Every exercise starts at 10 reps; adjust per exercise and it's remembered.
- 20:00 countdown timer and a round counter.

Live version: https://claude.ai/artifact/5nhYTmFhRK2PFjmGgGm1h4

The exercise list lives in `LIB` near the top of the script in `index.html`
(groups: upper, lower, core, total body). Full-body workouts rotate through all
four groups; upper and lower days use only their own group.

Rep changes are saved in the claude.ai artifact's database when opened there,
otherwise in the browser's localStorage.

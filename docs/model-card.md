# NFL model card

- Task: binary classification, P(player goes over the line) for NFL props.
- Inputs: a player's recent game log for the stat, plus the line.
- Output: calibrated over/under probability.
- Training data: 5,015,552 synthesized (player, line, outcome) rows from real game logs.
- Held out test: 1,039,058 rows.
- Accuracy 94.7%, Brier 0.046, log loss 0.184 vs 0.252 baseline.
- Calibration: per stat isotonic regression, swing clamped to +/-0.20.
- Known limits: Strongest of the lot. NFL prop lines move slowly and the books are soft, so the calibrated model has the most room here. One game a week also means recent form is a strong signal.
- Status: deployed, healthy.

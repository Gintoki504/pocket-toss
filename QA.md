# Pocket Toss QA checks

## Custom picker: duplicate choices

1. Open Pocket Toss in a phone browser and select **Custom picker**.
2. Enter `Walk`, `Read`, and `Walk` on separate lines.
3. Before drawing, check that the counter says **2 choices**.
4. Tap **Pick for me** several times. Each result must be either `Walk` or `Read`. Repeats are valid.
5. For a validation check, remove `Read`. The counter should show **1 choices**, and tapping **Pick for me** should show the minimum-two-choices message instead of recording a result.

### Phone test notes

@btherock504-sys reported six draws: `Read`, `Walk`, `Walk`, `Walk`, `Walk`, `Read`. All were allowed results. The counter value was not recorded, so the duplicate-count check still needs confirmation. Six draws are not a test of equal odds.

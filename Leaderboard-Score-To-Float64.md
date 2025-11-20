# Translating Leaderboard `(score, subscore)` Pairs Into float64 Values

Leaderboard records expose two integer fields (`score` and `subscore`) because Nakama stores numeric stats in a sortable, non-negative format internally. This document explains how to decode those values back into the original float64 numbers (and how to encode floats when you need to write records).

The implementation mirrors the helpers in `server/evr_statistics.go` and `server/evr_runtime_rpc_leaderboard.go`.

## Encoding model recap

- **Offset:** `ScoreOffset = 1_000_000_000_000_000` (1e15) splits the integer space into negative and non-negative regions.
- **Fraction scale:** `Scale = 1_000_000_000` (1e9) stores the fractional component with 9 decimal digits of precision.
- **Range:** Safe inputs are `[-1e15, 1e15]`.
- **Sort order:** Larger floats always yield larger `(score, subscore)` pairs, so leaderboard ordering remains correct.

### Conversion formulas

Let `S` be the stored `score`, `s` the stored `subscore`, `O` the score offset, and `F` the fractional scale.

- If `S >= O` (non-negative original values):
  - `int_part = S - O`
  - `frac_part = s / F`
  - `value = int_part + frac_part`
- If `S < O` (negative original values):
  - `int_part = O - 1 - S`
  - `frac_part = 1 - (s / (F - 1))`
  - `value = -(int_part + frac_part)`

Encoding is the inverse process:

- For `value >= 0`:
  - `int_part = floor(value)`
  - `frac_part = value - int_part`
  - `S = O + int_part`
  - `s = round(frac_part * F)`
- For `value < 0`:
  - `abs_value = -value`
  - `int_part = floor(abs_value)`
  - `frac_part = abs_value - int_part`
  - `S = O - 1 - int_part`
  - `s = round((1 - frac_part) * (F - 1))`

If you only need to **read** leaderboards you can focus on the decoding branch.

### Example values

| Original float | Stored `score` | Stored `subscore` |
| --- | --- | --- |
| `-2.5` | `999999999999997` | `499999999` |
| `-0.1` | `999999999999999` | `899999999` |
| `0` | `1000000000000000` | `0` |
| `12.75` | `1000000000000012` | `750000000` |

## Language helpers

Each snippet includes both `floatToScore` and `scoreToFloat` for completeness. All routines throw when inputs fall outside the supported range.

### Go

```go

func Float64ToScore(f float64) (int64, int64, error) {
	// Check for invalid values
	if math.IsNaN(f) || math.IsInf(f, 0) {
		return 0, 0, fmt.Errorf("invalid value: %f", f)
	}

	// Limit to reasonable range to prevent overflow
	if f > 1e15 || f < -1e15 {
		return 0, 0, fmt.Errorf("value out of range: %f", f)
	}

	const fracScale = LeaderboardScoreScalingFactor // 1e9 for fractional precision
	const scoreOffset = int64(1e15)                 // Offset to ensure all scores are non-negative

	if f < 0 {
		// For negative numbers: use lower range [0, scoreOffset)
		absF := -f
		intPart := int64(absF)              // Get the integer magnitude
		fracPart := absF - float64(intPart) // Get the fractional part (0.0 to 1.0)

		// Encode so more negative values have smaller scores
		// Use range [0, scoreOffset-1] for all negative values
		score := scoreOffset - 1 - intPart // More negative = smaller score

		// For exact integers (fracPart == 0), subscore should be 0
		// For fractional values, invert the fractional part for proper ordering
		var subscore int64
		if fracPart == 0.0 {
			subscore = 0
		} else {
			subscore = int64((1.0 - fracPart) * float64(fracScale-1))
		}

		return score, subscore, nil
	} else {
		// For zero and positive numbers: use upper range [scoreOffset, ∞)
		intPart := int64(f)              // Get the integer part
		fracPart := f - float64(intPart) // Get the fractional part

		score := scoreOffset + intPart          // Offset ensures non-negative
		subscore := int64(fracPart * fracScale) // Scale fractional part

		return score, subscore, nil
	}
}

func ScoreToFloat64(score int64, subscore int64) (float64, error) {
	// Validate input ranges
	if score < 0 {
		return 0, fmt.Errorf("invalid score: %d (must be non-negative)", score)
	}
	if subscore < 0 || subscore >= int64(LeaderboardScoreScalingFactor) {
		return 0, fmt.Errorf("invalid subscore: %d", subscore)
	}

	const fracScale = LeaderboardScoreScalingFactor
	const scoreOffset = int64(1e15)

	if score < scoreOffset {
		// Negative number: score in range [0, scoreOffset)
		intPart := scoreOffset - 1 - score // Convert back to magnitude

		// Handle exact integers vs fractional values
		var fracPart float64
		if subscore == 0 {
			fracPart = 0.0
		} else {
			fracPart = 1.0 - (float64(subscore) / float64(fracScale-1)) // Uninvert the fractional part
		}

		return -(float64(intPart) + fracPart), nil
	} else {
		// Zero or positive number: score in range [scoreOffset, ∞)
		intPart := score - scoreOffset // Remove offset
		fracPart := float64(subscore) / fracScale
		return float64(intPart) + fracPart, nil
	}
}
```

### Python

```python
import math

SCORE_OFFSET = 1_000_000_000_000_000  # 1e15
FRACTION_SCALE = 1_000_000_000        # 1e9

class LeaderboardEncodingError(ValueError):
    pass

def float_to_score(value: float) -> tuple[int, int]:
    if math.isnan(value) or math.isinf(value) or value < -1e15 or value > 1e15:
        raise LeaderboardEncodingError(f"Unsupported value: {value}")

    if value < 0:
        abs_value = -value
        int_part = math.floor(abs_value)
        frac_part = abs_value - int_part
        score = SCORE_OFFSET - 1 - int_part
        subscore = round((1.0 - frac_part) * (FRACTION_SCALE - 1))
    else:
        int_part = math.floor(value)
        frac_part = value - int_part
        score = SCORE_OFFSET + int_part
        subscore = round(frac_part * FRACTION_SCALE)

    return int(score), int(subscore)

def score_to_float(score: int, subscore: int) -> float:
    if score < 0 or subscore < 0 or subscore >= FRACTION_SCALE:
        raise LeaderboardEncodingError(f"Invalid pair: ({score}, {subscore})")

    if score < SCORE_OFFSET:
        int_part = SCORE_OFFSET - 1 - score
        frac_part = 1.0 - (subscore / (FRACTION_SCALE - 1))
        return -(int_part + frac_part)

    int_part = score - SCORE_OFFSET
    frac_part = subscore / FRACTION_SCALE
    return int_part + frac_part
```

### C#

```csharp
public static class LeaderboardScoreCodec
{
    private const long ScoreOffset = 1_000_000_000_000_000;
    private const double FractionScale = 1_000_000_000d;

    public static (long score, long subscore) FloatToScore(double value)
    {
        if (double.IsNaN(value) || double.IsInfinity(value) || value < -1e15 || value > 1e15)
        {
            throw new ArgumentOutOfRangeException(nameof(value), "Value outside supported range");
        }

        if (value < 0)
        {
            var absValue = -value;
            var intPart = (long)Math.Floor(absValue);
            var fracPart = absValue - intPart;
            var score = ScoreOffset - 1 - intPart;
            var subscore = (long)Math.Round((1.0 - fracPart) * (FractionScale - 1));
            return (score, subscore);
        }
        else
        {
            var intPart = (long)Math.Floor(value);
            var fracPart = value - intPart;
            var score = ScoreOffset + intPart;
            var subscore = (long)Math.Round(fracPart * FractionScale);
            return (score, subscore);
        }
    }

    public static double ScoreToFloat(long score, long subscore)
    {
        if (score < 0 || subscore < 0 || subscore >= FractionScale)
        {
            throw new ArgumentOutOfRangeException(nameof(score), "Invalid score/subscore pair");
        }

        if (score < ScoreOffset)
        {
            var intPart = ScoreOffset - 1 - score;
            var fracPart = 1.0 - (subscore / (FractionScale - 1));
            return -(intPart + fracPart);
        }

        var posIntPart = score - ScoreOffset;
        var posFracPart = subscore / FractionScale;
        return posIntPart + posFracPart;
    }
}
```

### JavaScript / TypeScript

```ts
const SCORE_OFFSET = 1_000_000_000_000_000n; // BigInt
const FRACTION_SCALE = 1_000_000_000n;

export function floatToScore(value: number): { score: bigint; subscore: bigint } {
    if (!Number.isFinite(value) || value < -1e15 || value > 1e15) {
        throw new RangeError(`Unsupported value: ${value}`);
    }

    if (value < 0) {
        const absValue = -value;
        const intPart = Math.floor(absValue);
        const fracPart = absValue - intPart;
        const score = SCORE_OFFSET - 1n - BigInt(intPart);
        const subscore = BigInt(Math.round((1 - fracPart) * Number(FRACTION_SCALE - 1n)));
        return { score, subscore };
    }

    const intPart = Math.floor(value);
    const fracPart = value - intPart;
    const score = SCORE_OFFSET + BigInt(intPart);
    const subscore = BigInt(Math.round(fracPart * Number(FRACTION_SCALE)));
    return { score, subscore };
}

export function scoreToFloat(score: bigint, subscore: bigint): number {
    if (score < 0n || subscore < 0n || subscore >= FRACTION_SCALE) {
        throw new RangeError(`Invalid pair: (${score}, ${subscore})`);
    }

    if (score < SCORE_OFFSET) {
        const intPart = Number(SCORE_OFFSET - 1n - score);
        const fracPart = 1 - Number(subscore) / Number(FRACTION_SCALE - 1n);
        return -(intPart + fracPart);
    }

    const intPart = Number(score - SCORE_OFFSET);
    const fracPart = Number(subscore) / Number(FRACTION_SCALE);
    return intPart + fracPart;
}



```

> **Note:** JavaScript cannot exactly represent 64-bit integers, so the helpers use `BigInt` for storage and convert to `number` only when returning floats. If your environment only supports plain numbers, ensure you stay within the safe integer range.

## Usage tips

- Always validate that `subscore` is within `[0, 1e9)`. On the wire it is a signed 64-bit integer, but the encoding never emits negatives.
- Preserve the pair exactly when caching or proxying responses. Recomputing floats should happen in the client/UI layer, not in the transport.

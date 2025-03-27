# Statistics

Statistics are stored directly in Nakama's leaderboard system. Internally it uses a pair of int64 (referred to `score` and `subscore`). 

Below are functions for encoding/decoding the int64 pairs to a 64-bit float.

## Encoding/Decoding

Below are example functions to various languages to encode/decode the to/from leaderboard record scores.

### Go Example

```go
// Float64ToInt64Pair encodes a float64 to a pair of uint64 values.
func Float64ToInt64Pair(f float64) (int64, int64) {
	bits := math.Float64bits(f)     // Get IEEE 754 representation
	high := int64(bits >> 32)       // Extract high 32 bits
	low := int64(bits & 0xFFFFFFFF) // Extract low 32 bits

	// ensure proper sorting; convert the signed int64 values to unsigned uint64 equivalents
	if high < 0 {
		high += 1 << 32
	}
	if low < 0 {
		low += 1 << 32
	}

	return high, low
}

// Int64PairToFloat64 decodes a pair of int64 values to a float64.
func Int64PairToFloat64(high, low int64) float64 {
	// Convert the unsigned uint64 equivalents back to signed int64
	if high >= 1<<32 {
		high -= 1 << 32
	}
	if low >= 1<<32 {
		low -= 1 << 32
	}

	bits := uint64(high)<<32 | uint64(low)
	return math.Float64frombits(bits)
}

```

### Python Example

```python
import struct


def int64_pair_to_float64(high: int, low: int) -> float:
    # Convert unsigned uint64 equivalents back to signed int64
    if high >= 1 << 32:
        high -= 1 << 32
    if low >= 1 << 32:
        low -= 1 << 32

    bits = (high << 32) | low
    return struct.unpack('>d', struct.pack('>Q', bits))[0]


def float64_to_int64_pair(f: float) -> tuple[int, int]:
    # Get IEEE 754 representation as an integer
    bits = struct.unpack('>Q', struct.pack('>d', f))[0]
    high = bits >> 32         # Extract high 32 bits
    low = bits & 0xFFFFFFFF   # Extract low 32 bits

    # Ensure proper sorting, convert signed int64 to unsigned uint64 equivalent
    if high < 0:
        high += 1 << 32
    if low < 0:
        low += 1 << 32

    return high, low

```

### C# Example

```csharp
using System;

public static class FloatIntConverter
{
    public static (long, long) Float64ToInt64Pair(double value)
    {
        ulong bits = BitConverter.DoubleToUInt64Bits(value); // Get IEEE 754 representation
        long high = (long)(bits >> 32);  // Extract high 32 bits
        long low = (long)(bits & 0xFFFFFFFF); // Extract low 32 bits

        // Ensure proper sorting; convert signed int64 values to unsigned equivalents
        if (high < 0) high += 1L << 32;
        if (low < 0) low += 1L << 32;

        return (high, low);
    }

    public static double Int64PairToFloat64(long high, long low)
    {
        // Convert unsigned equivalents back to signed int64
        if (high >= 1L << 32) high -= 1L << 32;
        if (low >= 1L << 32) low -= 1L << 32;

        ulong bits = ((ulong)high << 32) | (ulong)low;
        return BitConverter.UInt64BitsToDouble(bits);
    }
}
```

### Javascript Example
```javascript
function float64ToInt64Pair(f) {
    const buffer = new ArrayBuffer(8);
    const floatView = new Float64Array(buffer);
    const uintView = new Uint32Array(buffer);
    const intView = new Int32Array(buffer);
    
    floatView[0] = f;
    let high = uintView[1];
    let low = uintView[0];
    
    if (intView[1] < 0) high += 1 << 32;
    if (intView[0] < 0) low += 1 << 32;

    return [high, low];
}

function int64PairToFloat64(high, low) {
    const buffer = new ArrayBuffer(8);
    const floatView = new Float64Array(buffer);
    const uintView = new Uint32Array(buffer);
    const intView = new Int32Array(buffer);
    
    if (high >= 1 << 32) high -= 1 << 32;
    if (low >= 1 << 32) low -= 1 << 32;
    
    uintView[1] = high;
    uintView[0] = low;
    
    return floatView[0];
}
```


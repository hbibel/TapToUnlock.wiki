This should provide some key space estimation on how large the tapping key space
is compared other key spaces.

# Assumptions
For estimating the size of the key space the following assumptions where made:

## Duration of the Tap Sequence
For a tap pattern to be useful it must not take the user longer than other
unlocking methods such as PIN code or drawing a pattern. The time it usually
takes to enter a PIN code on the phone is rather short.

The measurements perfomed showed that entering a 0-9 PIN code of length 4 takes
usually something around 2 seconds:
![Entering a PIN code](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/PIN%20Entry%20Acelleration.png)

## Tapping Speed
From our measurements, the maximum tapping speed when tapping a phone from
different sides is about 3.5 taps per second
![Tapping different sides](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/Fast%20Tapping%20from%20all%20sides.png)

Of course staying on one side allows faster taps up to 10 taps per second when
using three fingers of a hand
![Tapping same sides](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/Fast%20Tapping%20Staying%20on%20one%20Side.png)

Therefore the average tapping speed will be assumed to be 5 taps per second or
200 milliseconds.

## Tapping Zones and distinguishable taps
There are four natural tapping zones on a device, the front, back, top, bottom
left and right device sides. Large sides like the device front an back can
furthermore be separated in a bottom and top half, thus leaving 6 different tap
zones: Top Half and Bottom Half of Front and Back, Top, Bottom, Left and Right
Device Side

If we assume a device can safely differentiate between light and strong taps the
total amount of differentiable taps will be 12.

# Lower Bound for the Key Space size
A lower bound can be easily found if the model is restricted by the condition
that a tap can only happen at times `t0 + i * dTap` for

- `i` being a natural number including 0
- `t0` being the time of the first tap
- `dTap` being the minimum interval between two taps

The lower bound can be described by the following python model:

```
from math import *

def binom(n, i):
    return factorial(n) / (factorial(i) * factorial(n - i))

combinations += binom(t/dTap, n - 2) * z ** n

print combinations
```

where

- `t`: Duration of the pattern
- `n`: The amount taps to be done
- `dTap`: Minimum interval between two taps on the device. Hence `t/dTap`
   calculates the maximum amount of taps for a given tapping speed and tap
   pattern duration
- `z`: Amount of "tap zones" on the device (e.g. Right side of screen)

The `- 2` is subtracted from the binomial since the timings of the first tap
(`t0`) and the last tap (`t`) is predefined already an thus only `n - 2` taps
can be distribute.

For `z` being 12 as assumed before this shows that tapping already provides a
larger key space as a 0-9 digit PIN code of length n whose combinations are only
`10 ** n`.

This implicitly assumes that the attacker knows the amount of taps and and the
total duration of the tap pattern. If the attacker only knows the total duration
`t` but not the amount of taps the key space rises to:

```
from math import *

def binom(n, i):
    return factorial(n) / (factorial(i) * factorial(n - i))

combinations = 0
for i in range(1, n - 1):
    combinations += binom(t/dTap, i) * z ** n

print combinations
```

At last, 62660372594688 different combinations are possible if the assumptions
from the top are entered as

```
t = 2000
dTap = 200
n = t/dTap # Maximum amount of taps that fit in two seconds
z = 12
```

This is significantly larger than the 10000 combinations of a 0-9 PIN code of
length 4.

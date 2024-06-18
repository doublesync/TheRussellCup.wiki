**pHeight.py**
```python
# Python imports
import random


# A function used to return an accurate range by including the end of the range
def real_range(start: int, end: int) -> range:
    return range(start, (end + 1))


# Default height and wingspan odds used for skilled and athletic players
height_odds = {
    "PG": {
        real_range(1, 4): 72,
        real_range(5, 30): 73,
        real_range(31, 70): 74,
        real_range(71, 95): 75,
        real_range(96, 100): 76,
    },
    "SG": {
        real_range(1, 4): 74,
        real_range(5, 30): 75,
        real_range(31, 71): 76,
        real_range(72, 96): 77,
        real_range(97, 100): 78,
    },
    "SF": {
        real_range(1, 3): 76,
        real_range(4, 28): 77,
        real_range(29, 70): 78,
        real_range(71, 95): 79,
        real_range(96, 100): 80,
    },
    "PF": {
        real_range(1, 3): 78,
        real_range(4, 28): 79,
        real_range(29, 70): 80,
        real_range(71, 95): 81,
        real_range(96, 100): 82,
    },
    "C": {
        real_range(1, 4): 80,
        real_range(5, 28): 81,
        real_range(29, 70): 82,
        real_range(71, 95): 83,
        real_range(96, 100): 84,
    },
}


# Roll for the players height
def height_roll(position):
    roll = random.randint(1, 100)
    for key, value in height_odds[position].items():
        if roll in key:
            return value
            
print(height_roll("PG"))
```

**pWeight.py**
```python
# Python imports
import random

# The weight is cosmetic
position_weight_ranges = {
    "PG": range(170, 211), # Weight range
    "SG": range(180, 231),
    "SF": range(190, 251),
    "PF": range(200, 271),
    "C": range(210, 291),
}

# The strength & acceleration are random numbers between ranges
physical_effect_ranges = {
    "PG": [
        range(50, 76), # Strength range
        range(78, 100) # Acceleration range
    ],
    "SG": [
        range(55, 81), 
        range(75, 96)
    ],
    "SF": [
        range(65, 86), '
        range(70, 91)
    ],
    "PF": [
        range(70, 91), 
        range(65, 76)
    ],
    "C": [
        range(75, 100), 
        range(50, 71)
    ]
}

# Code snippet
position = "PG" # comes from the submitted form
weight_range = position_weight_ranges[position]
physical_range = physical_effect_ranges[position]
strength = 0 # player.attributes["Strength"]
acceleration = 0 # player.attributes["Acceleration"]

weight = random.randint(weight_range[0], weight_range[-1])
strength = random.randint(physical_range[0][0], physical_range[0][-1])
acceleration = random.randint(physical_range[1][0], physical_range[1][-1])

print(f"Weight: {weight}\nStrength: {strength}\nAcceleration: {acceleration}")
```
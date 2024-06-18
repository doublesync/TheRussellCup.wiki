**playerWeight.py**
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
```python
def slider_to_wingspan(slider_value, height_in_inches):
    if not 0 <= slider_value <= 100:
        raise ValueError("Slider value must be between 0 and 100.")

    # Known points for height 72 inches (6'0")
    base_wingspan = 68  # Corresponds to slider value 0
    mid_wingspan = 75   # Corresponds to slider value 50
    max_wingspan = 83   # Corresponds to slider value 100

    # Linear interpolation based on the slider value
    if height_in_inches == 72:
        wingspan_in_inches = 0.15 * slider_value + base_wingspan
    else:
        # Calculate the wingspan range proportionally for different heights
        base_wingspan_ratio = base_wingspan / 72
        mid_wingspan_ratio = mid_wingspan / 72
        max_wingspan_ratio = max_wingspan / 72

        wingspan_range = max_wingspan_ratio - base_wingspan_ratio
        wingspan_in_inches = (base_wingspan_ratio + (slider_value / 100) * wingspan_range) * height_in_inches

    # Convert to feet and inches
    feet = int(wingspan_in_inches // 12)
    inches = wingspan_in_inches % 12

    return feet, inches

# Example usage:
slider_value = 45
height_in_inches = 76 # 6'4"
feet, inches = slider_to_wingspan(slider_value, height_in_inches)
print(f"Slider value: {slider_value}, Height: {height_in_inches}\" -> Wingspan: {feet}'{int(inches)}\"")

```

### Stats Schema Test
![Capture](https://github.com/doublesync/TheRussellCup/assets/80734143/7810b046-af0c-455f-a78f-1620542dbfa4)

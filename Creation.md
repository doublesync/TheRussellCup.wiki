![A basketball player animation.](https://i.redd.it/cbxl36kjvqj01.jpg)

## Craft Your Basketball Prodigy
The journey begins with you. Here's where you take the reins and sculpt the ultimate baller.

* **Become the Architect:** Mold your player's identity – choose their first name, last name, position, and even their national and collegiate background. 
* **The Body Canvas:** While you define their identity, the game assigns height, weight, and wingspan based on their chosen position. 
* **A Foundation of Skills:** Every player starts with a neutral base – all attributes sit at a solid 55, and badges are yet to be earned.

## Embracing the Random

Leave some aspects to fate! These player characteristics are randomly generated.

* **Height in Harmony:** Heights are determined by position, ensuring a realistic range for point guards, centers, and everyone in between.
* **Weight Within Reason:** Similar to height, weight is influenced by position, creating a believable physical build.
* **Wingspan: A Reach for Greatness:** Wingspans are randomly assigned within a broad range (40-100), adding a unique element to each player.
* **A Signature Shot:** Based on your player's height, a jump shot animation is automatically assigned. Don't worry, you can personalize this later with earned XP!

### Height Logic
Imagine you have the numbers **(1-100)** in a hat. To decide on a player's height, we're going to draw one number. Once we have our number, we will check a table that has the odds/range for each possible height. 

For the sake of league integrity, we won't publicly display height probabilities, but you can find them [here](https://github.com/doublesync/TheRussellCup/blob/main/simulation/scripts/height.py).

**Simplified**
```
    Number = Random number from (1-100)
    Point Guard
        if (Number) lands in (1-4), height = 72,
        if (Number) lands in (5-30), height =  73,
        if (Number) lands in (31-70), height = 74,
        if (Number) lands in (71-95), height = 75,
        if (Number) lands in (96-100), height = 76,

    Example:
        Number = 76 (lands in 71-95)
        Height = 75 (6'3)

```

> The height is displayed in inches.

## The Physical Powerhouse

Let's delve into the physical aspects that define your player.

* **Height Matters:**  As your player towers over the court, expect their speed, ball handling, acceleration, and leaping ability to be fine-tuned accordingly. 
* **Weight Packs a Punch:**  A heavier frame translates to increased strength, making them a force to be reckoned with down low.

## Uncapping Potential

There are no hard limits! Here's what sets our player creation apart.

* **Unrestricted Growth:**  There's no ceiling to your player's attribute development. Train hard and watch them soar!
* **The Body You're Given:** Player heights and weights are permanent, reflecting the unique physicality you drafted.
* **Badges: Earned, Not Given:**  Badge acquisition is based on position. Check out the restrictions [here](#) to see what fits your player's path.

## A Touch of the Unexpected

A sprinkle of anomaly can transform your player's trajectory.

* **Unexpected Growth Spurt:**  Lady Luck might bless you with a random height boost between (1-3) inches.
* **Financial Head Start:**  Anomalies come with a perk - a 30% increase in starting currency to fuel your player's development.
* **Genetic Freak:** Physical attributes will be increased randomly between (5-10).

## Positional Limits
**📢 Announcement: New Positional Height Limits 📏**

Attention, managers! 🚨 As we continuously strive to enhance our league's competitive balance, we've implemented new positional height limits starting this season. Please ensure your rosters adhere to these updated guidelines:

- **🧑‍✈️ Point Guard (PG):** Maximum height of 6'5"
- **🏀 Shooting Guard (SG):** Maximum height of 6'7"
- **🛡️ Small Forward (SF):** Maximum height of 6'9"
- **💪 Power Forward (PF):** Maximum height of 6'11"
- **👑 Center (C):** No maximum height.

> There may be occurrences of players being taller than the limit, which is okay, as long as they are within that position.

# Mandatory Surge Service
**📢 Announcement: Mandatory Year in the Surge for New Players 🚀**

Attention! 🎯 All new players created after the **Season 2 Draft** will now be required to play a mandatory year in the Surge before joining a team. This policy ensures that these players develop their skills and are fully prepared for the competitive intensity of our league. 
# Item Grade

# Weapon Grade
all weapon and apparel can spawn with grade.

* Mortal
* Ordinary
* Earth
* Heaven
* Mysterious
* Divine
* Emperor
* Dao

as weapon, Item Grade apply a multiplier to their out going damage(after armor reduction). the multiplier apply as follow.(o)
* Mortal => x1.0
* Ordinary => x1.1
* Earth => x1.25
* Heaven => x1.5
* Mysterious => x1.75
* Divine => x2.0
* Emperor => x2.25
* Dao => x2.5

note the Green text showing that this Item with Earth grade, have x1.25 modifier.

<img width="643" height="389" alt="Screenshot 2026-04-17 073308" src="https://github.com/user-attachments/assets/c4fb80a0-e151-4a4a-ab90-02b059350239" />

# Apparel Grade
as Apparel, Item Grade determine the damage reduction. this have to mode

### Singular mode. 
enabled by default in mod setting. in this mode, only one Apparel with the highest grade will take effect.

* Mortal => x1.0
* Ordinary => x0.8
* Earth => x0.5
* Heaven => x0.5
* Mysterious => x0.5
* Divine => x0.25
* Emperor => x0.25
* Dao => x0.10

note the Green text showing that this Item with Heaven grade, have x0.5 modifier.

<img width="689" height="224" alt="image" src="https://github.com/user-attachments/assets/db8892c0-e4c4-4624-be2f-f3e09d05b116" />

### Multiplicative mode. 
in this mode, all apparel will stack multiplicatively, 

IE.T-Shirt Earth grade(x0.85), Pant with Mysterious grade(x0.8), Helmet with Dao grade(x0.5)
will result in = 100% * 0.85 * 0.8 * 0.5 = 34% damage received.

the image below show Helmet with Heaven grade. which give x0.825 to the modifier
<img width="685" height="224" alt="image" src="https://github.com/user-attachments/assets/d4d79b91-2e51-4d9e-af08-a3824d475b50" />

# Final Calculation
during final calculation, the final damage will be
Base Damage x Weapon Grade Modifier x Armor Grade Modifier.

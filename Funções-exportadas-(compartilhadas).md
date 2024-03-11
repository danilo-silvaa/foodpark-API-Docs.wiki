## **giveWeaponCustom**
\- This function gives a specific weapon to a certain player.

```
bool giveWeaponCustom(element Player, int Weapon, int Object [, int Ammo = 30, int Damage, int Clip])
```

| Required arguments | Description                                                                                                   |
| :----------------- | :------------------------------------------------------------------------------------------------------------ |
| **Player**         | The player which you want to gives weapon to.                                                                 |
| **Weapon**         | The [weapon](https://wiki.multitheftauto.com/wiki/Weapons) ID that you want to give.                          |
| **Object**         | The object ID of the you loaded the texture.                                                                  |

| Optional arguments | Description                                      |
| :----------------- | :----------------------------------------------- |
| **Ammo**           | The amount of ammunition.                        |
| **Damage**         | The amount of damage.                            |
| **Clip**           | The maximum ammo in the magazine/clip.           |

**Returns:** Returns true if element was successfully attached, false otherwise. (only on server side)

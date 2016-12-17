## VideoGame Title: 
[???]

## VideoGame Development Name:
Orthanc

## Theme:
Tower defense based on two battles of the [Lord Of The Rings](http://lotr.wikia.com/wiki/The_Lord_of_the_Rings) world. 

The battles are: 

1. [Battle of Isengard](http://lotr.wikia.com/wiki/Battle_of_Isengard)
2. [Battle of Pelennor Fields](http://lotr.wikia.com/wiki/Battle_of_the_Pelennor_Fields)


### Battle of Isengard 
#### DEFENSE 
By order of power:

* Isengard tower
> 15 x 15 x 100 m

* Saruman the White
> 1,96m

* Lurtz (Uruk Hai)
> Orc: 2.3 m

* Barracks with orc warriors
> Orc: 2.3 m
Barrack: 3.5 x 3.5 x 2.5 m

* Scaffold with orc archers
> Orc: 1,5 m
Scaffold: 3.5 x 1.5 x 4 m

* Mercenary human
> 1,8 m


#### ATTACK
By order of power:
* Ent
> 5 m

* Huorn
> 3.5 m

* Wild Elf
> 2 m

* Hobbit
> 1.1 m

### Battle of Pelennor Fields
#### DEFENSE 
By order of power:
* Minas Tirith
> 150 x 120 x 90 m

* Ship with Army of the Dead
> Ghost: 2 m  Ship: 30 x 8 x 20 m

* Barracks with Riders of Rohan
> Rider: 1.8m Horse: 2 m  Barracks: 3.5 x 3.5 x 2.5 m

* Trebuchet
> 3 x 6 x 3 m

#### ATTACK
By order of power:
* Winged beast with Nazgul
> 4 x 4 x (2 - 2.5) m

* Oliphant
> 3 x 4 x 6 m

* Battering Ram
> 3 x 6 x 4 m

* Orc
> 1.8 m

### Defense Animations Name

**Name for attack : "Attack"**
**Name for recharge : "Recharge"**
**Name for idle: "Idle"**
**If can rotate: "Rotate"**

### Enemy Animations Name

** Name for walk: "Walk"
** Name for recharge : "Recharge"
** Name for attack : "Attack"

DEPRECATED:::


### Defense Animations Trebuchet

    |Prefab                        |    Name for attack            |   Name for recharge    |    Name for idle           |  Name for rotation
    ---------------------------------------------------------------------------------------------------------------------------------------                                                                                      
    |defense1_Trebuchet_MT	   |   A_Trebuchet_attack          |   A_Trebuchet_recharge |   A_Trebuchet_idle         | A_Trebuchet_rotation



### Defense Animations Name

    |Prefab                        |    Name for attack            |   Name for recharge             |    Name for idle             
    ----------------------------------------------------------------------------------------------------------------------
    |defense1_Saruman_I	           |   A_Saruman_attack            |   A_Saruman_recharge            |   A_Saruman_idle           
    |defense2_OrcArcher_I          |   A_OrcArcher_attack (1.25)   |   A_OrcArcher_recharge (0.75)   |   A_OrcArcher_idle(0.25)   
    |defense3_MercenaryHuman_I     |   A_Mercenary_attack          |   A_Mercenary_recharge          |   A_Mercenary_idle   
    |defense4_Lurtz_I              |   A_Lurtz_attack              |   A_Lurtz_recharge              |   A_Lurtz_idle
    |defense5_OrcWarrior_I         |   A_OrcWarrior_attack (1.25)  |            ------               |   A_OrcWarrior_idle(0.25)   
          
    |defense2_RohanBarracks_MT     |   A_RBarracks_attack          |   A_Barracks_recharge           |   A_Barracks_idle          
    |defense2P_RohanHorse_MT       |   A_RHorse_attack             |            ------               |   A_RHorse_run                                                 
    |defense3P_Ghost_MT            |   A_Ghost_attack              |            ------               |   A_Ghost_run           
    |defender5_Gandalf_MT          |   A_Gandalf_attack            |            ------               |   A_Gandalf_run          
    |defenser4_Aragorn_MT          |   A_Aragorn_attack            |            ------               |   A_Aragorn_run          



### Attack Animations Name

    |Prefab                        |    Name for attack     |   Name for moving    
    ------------------------------------------------------------------------------
    |attack4_BatteringRam_MT	   |   A_Battering_attack   |   A_Battering_moving   
    |attack2_Oliphant_MT           |   A_Oliphant_attack    |   A_Oliphant_moving
    |attack1_Orc_MT                |   A_Orc_attack         |   A_Orc_moving
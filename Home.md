# [[VELLAND'S COMBAT SYSTEM  WITH VOICE COMMANDS | vcswvc]]

INSTALLATION AND SETUP for UO evolution Shard - 2023

By Velland (Discord guicampos)

About the system: 

## Autocombat: 
- [[Easy to install! | vcswvc#install]]
- [[Velland's Foundry Mark | vcswvc#configuration]] - You can add some new features without the need to code!
- [[Intelligent system startup | vcswvc#shortcuts]], suspension and shutdown 
- World save pauses
- Easy to use ingame voice commands to toggle any individual feature 
- Graphical DPS counter
- Graphical System Status and feature toggle
- 4 combat modes with auto dress and configurable ability attack
 - Auto combat mode included!
- 6 intelligent auto casting spells, with collision protection and timed semaphores pre-configured for sampire spells/fighting style
 - Consecrate Weapon, Divine Fury, Enemy of one, Confidence, Evasion, Counter Attack
- Visual timers for every spell delay
- Auto bandage self (for poison and health limit)
- Auto honor
- Auto get gold from the ground
- Auto Triple Slash
- Auto looter for jewelry
- Reload Command 

## Full Framework 
- +100 functions included so you can write your own scripts.

## Other Modules
- Advanced [[Panning System | Gold Panning]] with Spot Marker and Auto Pan
- Advanced [[Treasure hunting]] with portable tmap library
- Pet mode 
- [[Animal Taming helper]]
- [[Area Lumber]]
- Mining helper
- [[Market Scrapper]]
- [[Collections System]]
- In game to discord bot
- Parallel Auto Bandage friends
- Poor Man's Master Key

### Easy Setup
1. Open your Orion and configure as below.

![image](https://github.com/guicampos/uo-scripts/assets/702055/ea0d684b-b9ac-46a5-afaa-d5bed604d396)

**Profile configuration**

> Red and Greens are required to be the same as shown. Yellows and unmarked can be altered as you wish.

![image](https://github.com/guicampos/uo-scripts/assets/702055/52d0d6e8-e2d4-4fbf-8b60-64ed6cf514c8)

![image](https://github.com/guicampos/uo-scripts/assets/702055/0b23b22c-8b89-46cc-b9a0-ae43f2290d1b)

![image](https://github.com/guicampos/uo-scripts/assets/702055/d8f0a783-60f8-43e4-8530-8044fe59117e)


2. Open or reopen Orion and check your new configurations.

### Pet and Friend list
Create an ignore list called ‘my_pet_list’. Add each of your pets you want to heal to the list.

![image](https://github.com/guicampos/uo-scripts/assets/702055/89c87c07-1d17-4e4f-b4fd-47f0eb977b98)

Add your friends to the friends list. **Only friends inside the list will be healed**

![image](https://github.com/guicampos/uo-scripts/assets/702055/4067a945-34e9-466b-b438-8ce862d0bacf)

> Note: Do not rely on the guild tag part. It is not passed to the script

### Velland's Combat System With Voice Commands Install

1. Choose a folder inside your computer and unpack all the files.
2. Open the script tab
3. Select ‘Scripts from folder’ tab, click on the folder icon and select the folder where you placed your scripts files.
4. Select the main.oajs file from Orion’s list of scripts

![image](https://github.com/guicampos/uo-scripts/assets/702055/493612cc-4322-4fb4-90cb-6f0bf1c8cf8f)

5. When you’re done, hit the green round button at the top of the script to reload all libraries.

![image](https://github.com/guicampos/uo-scripts/assets/702055/a7db45d2-02c3-4acb-ac10-0ce9a5eaa620)

6. Select the _**Show all Scripts**_ and **_Show running scripts gump_** options

![image](https://github.com/guicampos/uo-scripts/assets/702055/f9ec5fad-555d-42f9-b4de-98ba5b1fa5d1)

7. You should be seeing all available functions and loops in the handling list. You can startup your copy of the system by running ‘system_intialization’ function.

8. All system's features are handled by a single starter called '_**system_initialization**_'. Start this function to make the full system run. To stop the system, you must call '_**haltAllScripts**_' function.

### Adding hotkeys.

* For the Velland's Combat System With Voice Commands, all you need is one hotkey calling 
‘_**system_initialization**_’ function and another one calling ‘_**haltAllScripts**_’. 

![image](https://github.com/guicampos/uo-scripts/assets/702055/95c96cd7-d2b4-443a-a295-40bd9f164c3a)

* Some features may need aditional setup or calls.

* Feel free to explore all the available functions and features!

> **Any function marked with a precending '_' shouldn't be called or used alone. They are base functions for the whole system.**

- You start adding hotkeys by expanding the scripts area and double-clicking the option 
to the left.

![image](https://github.com/guicampos/uo-scripts/assets/702055/5c2acb59-d44e-4694-8598-a886eb925224)

- Then configure it as you wish. Please note the details of the hotkey setup

![image](https://github.com/guicampos/uo-scripts/assets/702055/0f6489b8-02b5-41cb-b86d-e94fdb29dd2e)


**I use it like this: **

![image](https://github.com/guicampos/uo-scripts/assets/702055/ab70790f-4bfe-405a-9f45-84f2accf9060)

### Configuring dress code

VCSWVC can switch your items set to adapt to your fighting style, based on your combat mode.

Implemented combat modes (see the ```features``` variable at the vcswvc.oajs file for more): 
* Single mode
* Champion mode
* Ranged mode
* Auto mode


![image](https://github.com/guicampos/uo-scripts/assets/702055/c8fd2fab-8599-4ab9-803f-0dcb590c60e1)

- Note that the equipment set must have the same name as the feature section of the  script: 

![image](https://github.com/guicampos/uo-scripts/assets/702055/d47414da-4810-44cb-bd3c-d72a736a71d2)

- Keep only the first option checked.

- Add your equipment to the list.
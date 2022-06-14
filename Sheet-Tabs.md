```
LC - Left Click Action
RC - Right Click Action
```

This page goes over specific tabs of the [Actor Sheets](https://github.com/moo-man/WFRP4e-FoundryVTT/wiki/Sheets)

# Skills Tab

The Skills tab lists all the skills of the Actor. It is separated into two sections: `Basic` and `Grouped & Advanced`

The **Basic** section only contains basic skills that don't have any specializations (specializations such as Stealth (Underground) or Melee (Basic))

The **Grouped & Advanced** section contains any skill that has a specialization ("grouped", includes any basic skills that have specializations) as well as any Advanced skills (grouped or not). When creating a new character, the Grouped & Advanced list will start out with grouped Basic skills, without a group. These are placeholders for you to fill in.

**Example**: _When creating a new character, by default they start out with Ride, Melee, Stealth, and Entertain and Art in their **Grouped & Advanced** Skill section. These are all Grouped skills but without a group, and shouldn't be advanced until they are given a specialization. See |Skill Item Sheet| for more on skill specializations._ 

## Extended Tests

There's two "modes" for the skills tab, Skills and Extended Tests. Extended Tests (image, right) lists all the currently Extended Tests the Actor is doing. 

***

![skills](https://user-images.githubusercontent.com/28637157/173696062-9f4a31c8-27fc-4a5e-b9e2-b97c1aca9f40.jpg)

**1. Skill Header** - Header for each skill section, listing the column names.
  * **LC** - Left click on the `+` symbol to create a new, blank skill in that section

**2. Skill Row** - Lists the details of the skill, including name, characteristic, characteristic value, advancement value, and total skill value.
  * **LC** - Left click on a skill name or total to |Roll a Skill|
  * **LC** - Left click on the trash can icon to delete the skill
  * **RC** - Right click on a skill name to open up the |Skill Item Sheet|

  * **Advancement Indicators** - Next to some skill names you may see a `+` or a `✓`. These are **Advancement Indicators** and mark the skill as available to advance (either derived from the career or marked specifically in the |Item Sheet|). Note that the `✓` means that the skill is sufficiently advanced to be considered complete in the Actor's current Career.
     * **LC**- Left click on an Advancement Indicator to Advance the skill and spend the appropriate amount of Experience
     * **RC**- Right click on an Advancement Indicator to un-Advance the skill, refunding the appropriate amount of Experience
 
**3. Extended Tests** - Shows the number of Extended Tests active
  * **LC** - Left Click on the label or arrow to view the Extended Tests list

**4. Untrained Skills** - These are skills that are available to advance from your Career, but that the character doesn't currently have.
  * **LC** - Left click to add the skill to the actor, making it available to use and advance
  * **RC** - Right click to open the skill's sheet 

**5. Extended Tests Header** - Header for the Extended Test list
  * **LC** - Left click the arrow to go back to the normal skill view
  * **LC** - Left click the `+` icon to add a blank Extended Test item

**6. Extended Test Row** - Lists details of a particular Extended Test, including name and current progress. See the |Extended Test Item Sheet| for more on how to configure Extended Tests.
  * **LC** - Left click on the name of the Extended Test to |Roll an Extended Test|
  * **LC/RC** - Left/Right Click on the SL Counter of an Extended Test to Increment/Decrement (respectively) the SL.
  * **Item Controls**
    * Speech Bubble - |Post| the Extended Test to Chat
    * Notepad - Open the |Extended Test Sheet|
    * Chevron - Open the Dropdown for the Extended Test
    * Trash Can - Delete the Extended Test

# Talents Tab 

The Talents tab displays the list of Talents that the Actor currently owns, while showing the number of times taken and the `Tests` value.

![talents](https://user-images.githubusercontent.com/28637157/173695910-c64b47f8-9473-46d0-a1f6-9315aedccfc7.jpg)

**1. Talent Header** - Header describing the talents.
  * **LC** - Left click on the A-Z sorting button to reorder the talents alphabetically.
  * **LC** - Left click on the `+` symbol to create a new, blank skill in that section

**2. Talent Row** - Lists the details of the Talent: Times taken, and the `Tests` property, if it exists.
  * **LC** - Left click on the name of the Talent to show the full description in a dropdown menu
  * **LC/RC** - If the Times Taken value is **bold**, that means it can be advanced (either provided from the career or forced from the |Talent Sheet|). left click to Advance the Talent and deduct appropriate experience, or right click to reverse the process. 
  * **Item Controls**
    * Speech Bubble - |Post| the Talent to Chat
    * Notepad - Open the |Talent Sheet|
    * Chevron - Open the Dropdown for the Talent
    * Trash Can - Delete the Talent

**3. Untrained Talents** - These are Talents that are available to purchase from your Career, but that the character doesn't currently have.
  * **LC** - Left click to purchase the Talent, deducting Experience as appropriate
  * **RC** - Right click to open the Talent's sheet

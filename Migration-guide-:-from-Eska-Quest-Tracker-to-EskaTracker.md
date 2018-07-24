## Background
Eska Quest Tracker has been splitted in two addons:
- [EskaTracker](https://wow.curseforge.com/projects/eskatracker), representing the core functionalities
- [EskaTracker : Objectives](https://wow.curseforge.com/projects/eskatracker-objectives), containing all features relative to tracked content (e.g, quests, scenario, keystone, ...)

The goal was to separate the things which are common and those which are specific to such content.

In addition to be the Eska Quest Tracker successor, EskaTracker adds new major features. We're going talk about that later in this article.

***
## Installation
- Install [EskaTracker](https://wow.curseforge.com/projects/eskatracker) (addon core).
- Install [EskaTracker : Objectives](https://wow.curseforge.com/projects/eskatracker-objectives) (extension of EskaTracker).

**Note:** PLoop and Scorpio are still needed.

**_Important:_** Your settings from Eska Quest Tracker won't be transfered in the new addon, so they will be lost

***
## Plugins
Unlike the Eska Quest Tracker, EskaTracker has been designed differently, the addon is generic so will do nothing specific to a content.

So, i'm anticipating the following question: How EskaTracker will display my quests ? The answer is the plugins.

The plugins are here for saying to EskaTracker how tracks and displays this content, but can also add new features. It's important to known EskaTracker is extensible.

The goal behind that is open new possibilities for addon. By example, a plugin can be created for adding to EskaTracker:
- A way to track the golds of your characters.
- A cooldown tracking system.
- A notes system for raid.

***

## New Features
### Multi-tracker system
There is now possible to create as tracker you want. For each of them, you can decide which are the elements are displayed.

#### 1. Create a tracker 
![](https://image.ibb.co/mTzm4J/create_a_tracker.jpg)

#### 2. Select the content which must be displayed
![](https://image.ibb.co/nh3FWy/select_tracker_block.jpg)

Each block (content) can be displayed only by a one tracker. If you select a block which is already associated with an another tracker, it will be removed from this last one.

### Profiles system
Thanks to profiles, you can now switch quickly between various configurations.
![](https://image.ibb.co/dxOMPJ/profile_option.jpg)

The addon includes 3 special profiles:
* **Global profile**. All characters shared this configuration.
* **Character profile.** Every character has their own configuration.
* **Specialization profile.** Every specialization of character has their own configuration. 

In addition of these profiles, you could also create your own profile.
### Displaying rules 

You are now able to set the conditions for a tracker is displayed or not. 

There are 3 methods you must select one of them:
- Predefined
- Conditional macro
- Status function

#### Predefined method
This method targets anybody having no knowledge in the WoW Macro system and LUA or the available cases are enough. 

![](https://image.ibb.co/jb2Rry/conditional_macro_predefined.jpg)

#### Condtional macro
This method convers more cases than the previous one but asking to know the WoW Macro system. [More info here](https://wow.gamepedia.com/Macro_conditionals)

![](https://image.ibb.co/mWOMPJ/conditional_macro_conditionals.jpg)

**Example:**

`[petbattle][raid] hide; show`

The tracker will be hidden when you're in pet battle or in raid. It's very important to keep the _'show'_ in order to the tracker is displayed in the case where the conditions of _'hide'_ are not verified.

#### Status function
This method is for the people knows LUA and WoW API. The advantage of this method is you can make the cases the more complex, you're only limited by your imagination.

![](https://image.ibb.co/btmHgy/conditional_status_function.jpg)

**Example:**
```lua
function()
  if IsInRaid() or C_PetBattles.IsInBattle() then
    return false
  end
  
  return true
end
```
The behavior will be the same than in the previous example. Take note, returning nil is equivalent to false. This is why here it's important to return true to the tracker is displayed in the case where our two conditions are not verified.

### Action bars

EskaTracker provide a simple way the plugins are able to create their action buttons. By example, the plugin EskaTracker : Objective use it for quest items.

#### 1. Create an action bar 
![](https://image.ibb.co/b2XuZJ/create_an_actionbar.jpg)
You can type you want, here i decided to name it 'Quest items'.

#### 2. Edit the action bar settings
Once created, you can customizing some settings. 
![](https://image.ibb.co/mnWeZJ/actionbar_setting.jpg)

#### 3. Link a category
As there is no category linked with our action bar, no action buttons will be displayed. We can fix that in our action bar options in going to \'Action Buttons\' tab.

![](https://image.ibb.co/gOUSMy/actionbar_link_buttons.jpg)

Here, we've linked the category `Quest Items` to our action bar. When a plugin will create an action button with `Quest Items` category , this one will be displayed by our action bar. So, we have created a quest items bar.

Other things, don't pay attention about Custom Mode. It's something which isn't implemented.

### Notification system
The Notification system is a tool could be used by plugins or external addons for alerting the player when he should be.

You can select which tracker will be used for displaying the notifications from options.
![](https://image.ibb.co/hsmBio/notification_option.jpg)

The plugin EskaTracker : Objectives uses this system for showing the quest popup.
![](https://image.ibb.co/f70U3o/notification_design_compare.jpg)

### Idle Mode (Experimental)
The idle mode is a feature which controls the transparence of tracker when it has no activity since x seconds.
![](https://image.ibb.co/nfxa8d/tracker_idle_mode.jpg)

**Important:** The idle mode depends on other plugins for knowing if an activity has occurred.

Currently, the idle mode is experimental, so you may expect some issues.

***
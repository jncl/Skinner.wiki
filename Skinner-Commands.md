The following options are accessed through the `/Skinner` menu. 
Some changes to the skinning options will occur without a reload of the UI, the rest will only happen after, these are identified with (`/RL`).
All changes to turn off skinning must be followed by a reload of the UI.

***

### General
* **errors** - Toggle the Showing of Errors
* **warnings** - Toggle the Showing of Warnings
* **minimapicon** - Toggle the showing of the Minimap icon
* **frameborders** - Frame Borders have no Background or Gradient textures
  * _Change the Inactive Tab & DropDown Texture settings_ (/RL)
    * **textureddd** - Toggle the Texture of the DropDowns
    * **texturedtab** - Toggle the Tabs between textured and normal
    * **tabddfile** - Set Inactive Tab & DropDown Texture Filename
    * **tabddtexture** - Choose the Texture for the Inactive Tab & DropDowns
  * _Change the Skinning Delays settings_
    * **init** - Set the delay in skinning the Blizzard Frames (/RL)
    * **addons** - Set the delay in skinning the Addon Frames (/RL)
  * _Change the Fade Height settings_
    * **enable** - Enable the Global Fade Height (/RL)
    * **value** - Set the Fade Height (/RL)
    * **force** - Force the Global Fade Height (/RL)
  * _Change the Status Bar settings_
    * **texture** - Choose the Texture for the Status Bars
    * **bgcolour** - Change the Colour of the Status Bar Background

***

### Backdrop
_Change Backdrop Settings_ (/RL)
* **bddefault** - Toggle between Skinner Default and these settings
* **bdfile** - Enter a Backdrop Texture filename
* **bdtexture** - Choose the Texture for the Backdrop
* **bdtilesize** - The Tile Size for the texture
* **bdedgefile** - Enter a Border Texture filename
* **bdbordertexture** - Choose the Texture for the Border
* **bdedgesize** - The Edge Size for the border
* **bdinset** - The Inset for the Background

***

### Background
_Change Background Settings_ (/RL)
* **bgusetex** -Toggle the Background Texture
* **bgfile** - Enter a Background Texture filename
* **bgtexture** - Choose the Texture for the Background
* **bgtile** - Choose to Tile or Stretch Background
* **lfgtexture** - Toggle the background texture of the LFG Popup

***

### Colours
_Change Colour settings_ (/RL)
* **classclrbd** - Toggle the use of Class Colour for Border
* **classclrbg** - Toggle the use of Class Colour for Background
* **classclrgr** - Toggle the use of Class Colour for Gradient
* **classclrtt** - Toggle the use of Class Colour for Tooltip
* **tooltipborder** - Use the Color Picker to set the Tooltip Border colours and Alpha value
* **backdrop** - Use the Color Picker to set the Backdrop colours and Alpha value
* **backdropborder** - Use the Color Picker to set the Backdrop Border colours and Alpha value
* **sliderborder** - Use the Color Picker to set the Slider & EditBox Border colours and Alpha value 
* **headtext** - Use the Color Picker to set the Header Text colours
* **bodytext** - Use the Color Picker to set the Body Text colours
* **ignoredtext** - Use the Color Picker to set the Ignored Text colours
* **gradientmin** - Use the Color Picker to set the Gradient Minimum colours
* **gradientmax** - Use the Color Picker to set the Gradient Maximum colours
* **bagginsbbc** - Use the Color Picker to set Baggins Bank Bags Colour (Only if Baggins is loaded)

***

### Gradient
_Change the Gradient settings_ (/RL)
* **enable** - Toggle the Gradient effect
* **texture** - Choose the Texture for the Gradient
* **invert** - Invert the Gradient Effect
* **rotate** - Rotate the Gradient Effect
* **char** - Enable Character Frames Gradient
* **ui** - Enable UserInterface Frames Gradient
* **npc** - Enable NPC Frames Gradient
* **skinner** - Enable Skinner Frames Gradient
* **addon** - Enable AddOn Frames Gradient

***

### Modules
_Module settings_
* _Change the Button settings_ **uibuttons** (/RL)
  * **buttons** - Toggle the skinning of the UI Buttons
  * **buttonborders** - Toggle the skinning of the Button Borders
  * **checkbuttons** - Toggle the skinning of the Check Buttons
  * _Item Quality Border settings_ (Only appears when AdiBags, Fizzle, oGlowClassic or XLoot AddOns are loaded)
    * **file** - Enter a Border Texture filename
    * **texture** - Choose the Texture for the Border

_Change ViewPort settings_ **viewport**
* **shown** - Toggle the Viewport Bars
* **overlay** - Toggle the Overlay
* _Change Overlay Settings_ (/RL)
  * **colour** - Use the Color Picker to set the Overlay colours
  * **texfile** - Enter a Viewport Texture filename
  * **texture** - Choose the Texture for the Viewport
  * **tile** - Tile or Stretch the Texture
* **top** - Set the Height of the Top bar
* **bottom** - Set the Height of the Bottom bar
* **left** - Change Width of the Left Band
* **right** - Change Width of the Right Band

_Change the TopFrame settings_ **topframe**
* **shown** - Toggle the TopFrame
* **xyOff** - Allow the Top and Left Border to be hidden
* **borderOff** - Toggle the Border (/RL)
* **invert** - Invert the Gradient Effect (/RL)
* **rotate** - Rotate the Gradient Effect (/RL)
* **height** - Set the Height of the TopFrame
* **width** - Set the Width of the TopFrame
* **alpha** - Change the alpha setting (/RL)
* **fheight** - Set the Fade Height of the TopFrame (/RL)

_Change the MiddleFrame(s) **middleframes**

**N.B.** to move a MiddleFrame hold the Alt key whilst moving the mouse, to resize a MiddleFrame hold the Ctrl key whilst moving the mouse

* **lock** - Toggle the Frame Lock
* **fixedfh** - Fix the Height of the Fade Effect (/RL)
* **colour** - Change the Colour (/RL)
* **fheight** - Set the Fade Height (/RL)
* **name** - Toggle the Frame Name(s) (/RL)
* **borderOff** - Toggle the Border (/RL)
_MiddleFrame1 settings_ **mf1** (repeats for mf2 - mf9)
* **shown**- Toggle the MiddleFrame 1
* **flevel** - Set the Frame Level
* **fstrata** - Set the Frame Strata

_Change the BottomFrame settings_ **bottomframe**
* **shown** - Toggle the BottomFrame
* **xyOff** - Allow the Bottom and Left Border to be hidden
* **borderOff** - Toggle the Border (/RL)
* **invert** - Invert the Gradient Effect (/RL)
* **rotate** - Rotate the Gradient Effect (/RL)
* **height** - Set the Height of the BottomFrame
* **width** - Set the Width of the BottomFrame
* **alpha** - Change the alpha setting (/RL)
* **fheight** - Set the Fade Height of the BottomFrame (/RL)

_Change the Unit Frame settings_ **unitframes** (Not Retail)
* **player** - Toggle the skinning of the Player UnitFrame (/RL)
* **pet** - Toggle the skinning of the Pet UnitFrame, if player class is Hunter or Warlock (/RL)
* **target** - Toggle the skinning of the Target UnitFrame (/RL)
* **focus** - Toggle the skinning of the Focus UnitFrame (/RL)
* **party** - Toggle the skinning of the Party UnitFrames (/RL)
* **arena** - Toggle the skinning of the Arena UnitFrames (/RL)
* **alpha** - Change Opacity value of the UnitFrames Background (/RL)

***

### NPC Frames
_Change NPC Frame settings_ **npcframes**
* **none** - Disable ALL NPC Frames from being skinned
* **alliedracesui** - Toggle the skinning of the Allied Races UI (Retail only)
* **arenaframe** - Toggle the skinning of the Arena Frame (Classic only)
* **arenaregistrarframe** - Toggle the skinning of the Arena Registrar Frame (Classic only)
* **auctionhouseui** - Toggle the skinning of the Auction House UI
* **azeriterespecui** - Toggle the skinning of the Azerite Respec UI (Retail only)
* **bankframe** - Toggle the skinning of the Bank Frame
* **blackmarketui** - Toggle the skinning of the Black Market UI (Retail only)
* **chromietimeui** - Toggle the skinning of the Chromie Time UI (Retail only)
* **covenantpreviewui** - Toggle the skinning of the Covenant Preview UI (Retail only)
* **covenantrenown** - Toggle the skinning of the Covenant Renown (Retail only)
* **covenantsanctum** - Toggle the skinning of the Covenant Sanctum (Retail only)
* **flightmap** - Toggle the skinning of the Flight Map
* **gossipframe** - Toggle the skinning of the Gossip Frame (Not Classic Era)
* **guildregistrar** - Toggle the skinning of the Guild Registrar Frame
* **iteminteractionui** - Toggle the skinning of the Item Interaction UI (Retail only)
* **itemupgradeui** - Toggle the skinning of the Item Upgrade UI (Retail only)
* **merchantframe** - Toggle the skinning of the Merchant Frame
* **newplayerexperienceguide** - Toggle the skinning of the New Player Experience Guide Frame (Retail only)
* **petition** - Toggle the skinning of the Petition Frame
* **petstableframe** - Toggle the skinning of the Stable Frame
* **questframe** - Toggle the skinning of the Quest Frame
* **questinfo** - Toggle the skinning of the Quest Info Frame
* **runeforgeui** - Toggle the skinning of the Rune Forge UI (Retail only)
* **tabard** - Toggle the skinning of the Tabard Frame
* **taxiframe** - Toggle the skinning of the Taxi Frame
* **tradingpost** - Toggle the skinning of the Trading Post (Retail only)
* **trainerui** - Toggle the skinning of the Trainer UI
* **generictraitui** - Toggle the skinning of the Trait UI (Retail only)
* **voidstorageui** - Toggle the skinning of the Void Storage UI (Retail only)

***

### Player Frames
_Change Player Frames settings_ **playerframes**
* **none** - Disable ALL Player Frames from being skinned
* **encounterjournal** - Toggle the skinning of the Adventure Guide
* **archaeologyui** - Toggle the skinning of the Archaeology UI  (Retail only)
* **artifactui** - Toggle the skinning of the Artifact UI (Retail only)
* **azeriteessenceui** - Toggle the skinning of the Azerite Essence UI (Retail only)
* **azeriteui** - Toggle the skinning of the Azerite UI (Retail only)
* **buffs** - Toggle the skinning of the Buffs Buttons
* **charactercustomize** - Toggle the skinning of the Character Customize Frame (Retail only)
* **characterframes** - Toggle the skinning of the Character Frames
* **classtalentui** - Toggle the skinning of the Class Talent UI (Retail only)
* **collections** - Toggle the skinning of the Collection Journal (Retail only)
* **communities** - Toggle the skinning of the Communities UI (Retail only)
* **compactframes** - Toggle the skinning of the Compact Frames (Classic only)
* **dressupframe** - Toggle the skinning of the Dressing Room Frame
* **equipmentflyout** - Toggle the skinning of the Equipment Flyout Frame (Retail only)
* **friendsframe** - Toggle the skinning of the Social Frame
* **guildcontrolui** - Toggle the skinning of the Guild Control UI (Retail only)
* **guildinvite** - Toggle the skinning of the Guild Invite Frame (Retail only)
* **guildui** - Toggle the skinning of the Guild UI (Retail only)
* **inspectui** - Toggle the skinning of the Inspect UI
* **itemsocketingui** - Toggle the skinning of the Item Sockecting UI
* **lookingforguild** - Toggle the skinning of the Looking for Guild UI (Retail only)
* **loothistory** - Toggle the skinning of the Loot History Frame
* **professions** - Toggle the skinning of the Professions (Retail only)
* **pvpui** - Toggle the skinning of the PVP Frame (Retail only)
* **raidui** - Toggle the skinning of the Raid UI
* **readycheck** - Toggle the skinning of the Ready Check Frame
* **rolepollpopup** - Toggle the skinning of the Role Poll Popup (Retail only)
* **spellbookframe** - Toggle the skinning of the SpellBook Frame
* **talentui** - Toggle the skinning of the Talent UI (Classic only)
* **tokenui** - Toggle the skinning of the Token UI (Classic only)
* **tradeframe** - Toggle the skinning of the Trade Frame
* **tradeskillui** - Toggle the skinning of the Trade Skill UI (Classic only)
* **watchframe** - Toggle the skinning of the Watch Frame (Classic only)
  * _Change the Achievement UI settings_ **achievementui**
    * **style** - Set the Achievement style (Textured, Untextured)
    * **skin** - Toggle the skinning of the Achievement UI
  * _Change Casting Bar Frames settings_ **castingbar**
    * **skin** - Toggle the skinning of the Casting Bar
    * **glaze** - Toggle the glazing of the Casting Bar
  * _Change the Container Frames settings_ **containerframes**
    * **skin** - Toggle the skinning of the Container Frames
    * **fheight** - Change the Height of the Fade Effect
  * _Change the Loot Frames settings_ **lootframes**
    * **skin** - Toggle the skinning of the Loot Frames
    * **size** - Set the GroupLoot size (Normal, Small, Micro)
  * _Change the ObjectiveTracker Frame settings_ **objectivetracker** (Retail only)
    * **skin** - Toggle the skinning of the Tracker Frame
    * **popups** - Toggle the skinning of the AutoPopups
    * **headers** - Toggle the skinning of the Header Blocks
    * **animapowers** - Toggle the skinning of the Anima Powers
  * _Change the Timer Frames settings_ **mirrortimers**
    * **skin** - Toggle the skinning of the Timer Bars
    * **glaze** - Toggle the glazing of the Timer Bars (/RL)

***

### UI Frames
_Change User Interface settings_ **uiframes**
* **none** - Disable ALL UI Frames from being skinned
* **addonlist** - Toggle the skinning of the Addon List Frame
* **adventuremap** - Toggle the skinning of the Adventure Map (Retail only)
* **alertframes** - Toggle the skinning of the Alert Frames
* **animadiversionui** - Toggle the skinning of the Anima Diversion UI (Retail only)
* **animadiversionui** - Toggle the skinning of the Anima Diversion UI (Retail only)
* **autocomplete** - Toggle the skinning of the Auto Complete Frame
* **azeriteitemtoasts** - Toggle the skinning of the Azerite Item Toasts (Retail only)
* **battlefield** - Toggle the skinning of the Battlefield Frame (Not Retail)
* **battlefieldmap** - Toggle the skinning of the Battlefield Map Frame
* **bindingui** - Toggle the skinning of the Key Bindings UI (Not Retail)
* **bnframes** - Toggle the skinning of the BattleNet Frames
* **bossbannertoast** - Toggle the skinning of the Boss Banner Toast (Retail only)
* **calendar** - Toggle the skinning of the Calendar Frame
* **challengesui** - Toggle the skinning of the Challenges UI (Retail only)
* **chatchannelsui** - Toggle the skinning of the Chat Channels UI (Retail only)
* **cinematicframe** - Toggle the skinning of the Cinematic Frame
* **classtrial** - Toggle the skinning of the Class Trial Frames (Retail only)
* **coinpickup** - Toggle the skinning of the Coin Pickup Frame
* **colorpicker** - Toggle the skinning of the Color Picker Frame
* **console** - Toggle the skinning of the Developer Console Frame (Retail only)
* **contribution** - Toggle the skinning of the Contribution Frame (Retail only)
* **covenanttoasts** - Toggle the skinning of the Covenant Toasts (Retail only)
* **deathrecap** - Toggle the skinning of the Death Recap Frame (Retail only)
* **debugtools** - Toggle the skinning of the Debug Tools Frames
* **destinyframe** - Toggle the skinning of the Destiny Frame (Retail only)
* **console** - Toggle the skinning of the Developer Console Frame
* **editmode** - Toggle the skinning of the Edit Mode (Retail only)
* **eventtoastmanager** - Toggle the skinning of the Event Toast Manager Frame (Retail only)
* **eventtrace** - Toggle the skinning of the Event Trace Frame
* **expansionlandingpage** - Toggle the skinning of the Expansion Landing Page (Retail only)
* **garrisonui** - Toggle the skinning of the Garrison UI (Retail only)
* **ghostframe** - Toggle the skinning of the Ghost Frame (Retail only)
* **gmchatui** - Toggle the skinning of the GM Chat UI
* **gmcsurveyui** - Toggle the skinning of the GM Survey UI (Classic Era only)
* **guildbankui** - Toggle the skinning of the GuildBankUI Frame
* **helpframe** - Toggle the skinning of the Customer Support Frame
* **helptip** - Toggle the skinning of the Help Tips (Retail only)
* **interfaceoptions** - Toggle the skinning of the Interface Options Frames (Not Retail)
* **islandspartyposeui** - Toggle the skinning of the Islands Party Pose UI (Retail only)
* **islandsqueueui** - Toggle the skinning of the Islands Queue UI (Retail only)
* **itemtext** - Toggle the skinning of the Item Text Frame
* **levelupdisplay** - Toggle the skinning of the Level Up Display (Retail only)
* **lossofcontrol** - Toggle the skinning of the Loss Of Control Frame (Retail only)
* **lookingforgroupui** - Toggle the skinning of the Group Finder (Classic only)
* **lfglfm** - Toggle the skinning of the LFGLFM (Classic Era only)
* **macroui** - Toggle the skinning of the Macro UI
* **mailframe** - Toggle the skinning of the Mail Frame
* **majorfactions** - Toggle the skinning of the Major Factions UI (Retail only)
* **menuframes** - Toggle the skinning of the Menu Frames
* **movepad** - Toggle the skinning of the Move Pad
* **movieframe** - Toggle the skinning of Movie Frame
* **nameplates** - Toggle the skinning of the Nameplates (Not Retail)
* **navigationbar** - Toggle the skinning of the Navigation Bar (Retail only)
* **newplayerexperience** - Toggle the skinning of the New Player Experience (Retail only)
* **obliterumui** - Toggle the skinning of the Obliterum UI (Retail only)
* **orderhallui** - Toggle the skinning of the OrderHall UI (Retail only)
* **overrideactionbar** - Toggle the skinning of the Vehicle UI (Not Classic Era)
* **petbattleui** - Toggle the skinning of the Pet Battle UI (Retail only)
* **playerchoiceframe** - Toggle the skinning of the Player Choice Frame (Retail only)
* **productchoiceframe** - Toggle the skinning of the Product Choice Frame (Not Retail)
* **pvpframe** - Toggle the skinning of the Group Finder Frame (Retail only)
* **pvpframe** - Toggle the skinning of the PVP Frame (Classic only)
* **pvpmatch** - Toggle the skinning of the PVP Match Frame (Retail only)
* **questlog** - Toggle the skinning of the Quest Log (Not Retail)
* **questmap** - Toggle the skinning of the Quest Map (Retail only)
* **questtimer** - Toggle the skinning of the Quest Timer (Not Retail)
* **queuesession** - Toggle the skinning of the Queue Session Frames (Retail only)
* **queuestatusframe** - Toggle the skinning of the Queue Status Frame (Retail only)
* **raidframe** - Toggle the skinning of the Raid Frame
* **scrappingmachineui** - Toggle the skinning of the Scrapping Machine UI (Retail only)
* **settings** - Toggle the skinning of the Options (Retail only)
* **sharedbasiccontrols** - Toggle the skinning of the Script Errors Frame
* **soulbinds** - Toggle the skinning of the Soulbinds Frame (Retail only)
* **splashframe** - Toggle the skinning of the What's New Frame (Retail only)
* **spellflyout** - Toggle the skinning of the Spell Flyout (Retail only)
* **stacksplit** - Toggle the skinning of the Stack Split Frame
* **staticpopups** - Toggle the skinning of the Static Popups
* **subscriptioninterstitialui** - Toggle the skinning of the Subscription Interstitial UI (Retail only)
* **systemoptions** - Toggle the skinning of the System Options (Not Retail)
* **talkingheadui** - Toggle the skinning of the Talking Head (Retail only)
* **texttospeechframe** - Toggle the skinning of the Text To Speech Frame
* **timemanager** - Toggle the skinning of the Time Manager Frame
* **torghastlevelpicker** - Toggle the skinning of the Torghast Level Picker (Retail only)
* **tutorial** - Toggle the skinning of the Tutorial Frame
* **tutorialmanager** - Toggle the skinning of the Tutorial Manager (Retail only)
* **uidropdownmenu** - Toggle the skinning of the DropDown Panels
* **uiwidgets** - Toggle the skinning of the UI Widgets
* **unitpopup** - Toggle the skinning of the Unit Popups
* **warfrontspartyposeui** - Toggle the skinning of the Warfronts Party Pose UI (Retail only)
* **weeklyrewards** - Toggle the skinning of the Weekly Rewards Frame (Retail only)
* **worldstatescoreframe** - Toggle the skinning of the Battle Score Frame (Not Retail)
* **zoneability** - Toggle the skinning of the Zone Ability (Retail only)
  * _Change the Chat Bubbles settings_ **chatbubbles**
    * **skin** - Toggle the skinning of the Chat Bubbles
    * **alpha** - Change the alpha setting (/RL)
  * _Change the Chat EditBox settings_ **chateditbox**
    * **skin** - Toggle the skinning of the Chat Edit Box
    * **style** - Choose between Frame Border (1) or EditBox Border (2) (/RL)
  * _Change the Chat Sub Frames settings_ **chatopts**
    * **chatmenus** - Toggle the skinning of the Chat Menus
    * **chatconfig** - Toggle the skinning of the Chat Config Frame
    * **chattabs** - Toggle the skinning of the Chat Tabs
    * **chattabsfade** - Toggle the fading of the Chat Tabs
    * **chatframes** - Toggle the skinning of the Chat Frames
    * **chatbuttons** - Toggle the skinning of the Chat Buttons
    * **combatlogqbf** - Toggle the skinning of the CombatLog Quick Button Frame
  * _Change the Main Menu Bar settings_ **mainmenubar**
    * **skin** - Toggle the skinning of the Main Menu Bar
    * **glazesb** - Toggle the glazing of the Main Menu Bar Status Bar (/RL)
    * **actbtns** - Toggle the skinning of the Action Buttons
    * **altpowerbar** - Toggle the skinning of the Alternate Power Bars (Retail only)
    * **extraab** - Toggle the skinning of the Extra Action Button (Retail only)
  * _Change the Minimap Button Options settings_ **minimapbuttons**
    * **skin** - Toggle the skinning of the Minimap Buttons
    * **style** - Toggle the style of the Minimap Buttons
  * _Change the Minimap Options settings_ **minimap**
    * **skin** - Toggle the skinning of the Minimap
    * **style** - Toggle the Gloss Effect for the Minimap
  * _Change the Tooltip settings_ **tooltips**
    * **skin** - Toggle the skinning of the Tooltips
    * **glazesb** - Toggle the glazing of the Status Bar (/RL)
    * **style** - Choose between Rounded (1), Flat (2) or Custom (3) (/RL)
    * **border** - Choose between Default (1) or Custom (2) Colour (/RL)
  * _Change the World Map settings_ **worldmap**
    * **skin** - Toggle the skinning of the World Map Frame
    * **size** - Set the World Map size (Normal, Fullscreen) (/RL)

***

### Disabled Skins
_Change AddOn/Library Skins settings_
* **none** - Disable ALL AddOn/Library skins

***

### Profiles
_Change Profile settings_

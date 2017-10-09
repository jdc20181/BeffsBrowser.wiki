**Final Version 2.3 Notes**

All things listed are final, and completed pretty well. A patch release will be released sometime in November to patch things up a bit and add more fixes.


**Whats in this release?**

This release will be focused on Private Browsing and optomizing performance. As well as Feature updates and under the hood mechanics that will make BB more stable.

Some plans:

- Add Private Browsing Shortcuts

- Add Better design to Private Browsing.

- Fix more bugs.

- Design Settings

- Improvements to Update Panel/Update System.

- Design/Layout Changes

- Simplified Updating mechanism

- Archiving/depreciation of arcade

- Auto-Saving Settings Beta (see below for important details)

- Added 2 new Search engine options
   - Duck Duck Go (Search with Privacy)
   - Yahoo Search (Search.Yahoo.Com)

- Splash Screen Removal (see below)

- Adjustments to Private Browsing
  - Fullscreen will go to maxamized window upon Exiting out of FS Mode instead of a small window.

- Start Page Design adjustments

- Tweaks to Tab Warning dialog. 
  - Will be adding this to private browsing also.

- Updates to Restore mechanism. 
  - Addressing a bug with first time installers having massive amounts of tabs opening (Bug is fixed with the addition of the new paremeters)
  - Adding a Enable/Disable setting - Enabled by default.
  - Updating the paremeters to only save if there is 2 or more tabs. **Major Change**
  - Restore will only work if you have 2+ tabs, however - it will not work if you have a large number, like somewhere around 120+ More details on this will be released soon.

- Bug Fix - Borderless Forms don't like to move around, so I tweaked it with a under the hood component that allows it to be moved around, this was especially needed for developers with multi-monitor setups. (see below)


- Last moment design improvement, updated history panel with dynamic background (the list is now the same as the background instead of white!)


**Installer Based Issues**

- Bug Fix (in progress)- Some users reported issues with Application Data files installing, resulting in warnings. This issue is being investigated. 

- Issue with Uninstaller - BeffsBrowser doesn't appear in Apps & Programs.

- Issue with some Data not being uninstalled.


# Details on Updates 
**Design settings BETA**

In version 2.2, the URL box design was changed. In this next update, you will be able to set some custom settings for the design and appearance of BeffsBrowser. 

The design controls are going to be pretty simple, however, eventually they will become more and more advance with updates. At this time only a few things are planned to be customized and more details will be given soon!


**Changes to Settings Panel Part 2**

Part 1 was launched with Version 2.2, Version 2.3 will have improvments ,finishing touches on the new design, and new layout configuring. 

**Depreciation of Arcade, shifting focus to utilities, and extending BB**

Over the last few releases, I have focused mainly on the browser component and the whole shell of BB, and other misc under the hood components as well as some designer things, the focus will now shift on improving bb, and a more effecient useful browser is what everyone wants. 

To achieve this officially as of 2.3, arcade will no longer be accessible. 

Arcade has seen better days, and the legacy it has had on BB will not be forgotten. 

**Settings Auto-Saving Beta**

Settings will begin Auto saving over the next few releases, in 2.3 your search provider settings will be autosaved. Eventually everything in Settings will be autosaved.

During the beta period, please be advised *not* to overuse settings, changing constantly within a small amount of time, it could produce unwanted results. 

All new settings will be auto-Saved. Old Settings during the beta testing stage will remain as they are, but will begin transitioning. 

**Removal of Splash Screen**

The Splash screen will be successfully removed Temp. during the 2.3 release. During this period, it will be determined whether to keep it. Many other browsers do not have such splash screens. 


**Fixes to Borderless Forms - Making them moveable again**

Fixed! I fixed the small glitch, seems to be caused by the background image, easily fixed. You must click the border to drag it, you may have had a easier experience with a bordered form, however, you can click up to the middle of the form to drag it, just can't click in the middle, it will not move. 

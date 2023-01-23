![PrgLnch Pic](https://www.autohotkey.com/boards/download/file.php?id=20537)

## Welcome to the PrgLnch Wiki!

Project created with [AutoHotkey](https://autohotkey.com/) launches programs according to resolution, monitors, and more.

# In particular:
 
> Recommended for older games (or programs) having limited in-game resolutions,
> or those games or utilities best run in Batch on multi monitor configurations.
> For those with rapidly devolving vowels, this program endeavours to bring
> a special consonance between the Prg of execution and the operating host
> channeled by an aura of immaculate Lnch!
> Could there be some kind of karma permeating through the outer shell of Prg already?... :coffee:

 
Features:
* Selectable Resolution for Prg
* Batch Processing of Prgs
* Prg Info Stored in _ini_ File
* Support for Prg on Multiple Displays
* Http Download to Update Prg
* Optional LAA Patch which can be Applied to Prg
* An Additional Serving of Delectable Oddities Available to Prg of Limited Perceivable Use

Accompanied by a bunch of explanatory ramblings wrapped up in a contextual help file. 

Requirements: Windows- (XP and up that can run 64 bit code.)

Status: 
Late Beta Release.

### Download: [Blob](https://github.com/lmstearn/PrgLnch/archive/refs/heads/master.zip) included in git.

Handle downloaded file:
(The signed PrgLnch code will not preclude a few Defender and SmartScreen warnings.
Those can be changed or muted according to the option list selection atop the Apps & Features section in Windows Settings.)

What to do?
Check that additional monitors for use are connected to the desktop, (one working monitor is fine).
Copy the file into a folder of choice, (if the package is zipped, extract exe) then launch PrgLnch. It creates an ini file if one is not present, else most extant ini files from 1.X are compatible.
To get started with Bethesda game mods now, go to the NexusMods [Oblivion page](https://www.nexusmods.com/oblivion/mods/52541).
Click Prg Config, and choose an empty slot on the top left to add or drag in desired program (Prg), checking options
for the Prg such as resolution, options for resolution, priority, command line parameters and the rest.
Use the button (question mark at top right of dialog) for context help, also refer to "Getting Started" section in Help.

* 1.1 Update:
* Fix Prg removal while active in both test and batch modes
* Fixed launch splash not showing when Status_doubleclick
* Fixed no updates on active on select a new preset
* Disabled Buttons during launch
* Improved Prg Cancel Routines
* 1.2:
* Pictorial Aids added to Help: Getting Started
* Fixed Prgs not running in additional monitors
* Enhanced, repaired and refactored multi-monitor functionality
* Extra Ini file settings
* Repaired the timers & Prg cleanup routine
* Improved Res changes switching from PrgLnch to Prgs
* 1.2.1
* Help file enhancements
* 1.2.2
* Fixed clipped Properties Screen
* Fixed unused monitor slots 0
* Fixed All Compatible Res modes
* Click Monitor for Tooltip info
* 1.2.3
* Fixed Make Shortcut check for Prgs 10-12
* Fixed Wrong Working directory in Lnch
* 1.2.4
* Fixed Shortcuts once more
* 1.2.5 (Beta)
* Fix WorkingDir_BackTo:
* Kill Props on GoConfig
* 1.3.0
* Fixed CmdLine active on lnk
* Fixed Presets Deletion
* Fixed help context not firing in Opt
* Fixed wrong PrgChoice Prompt
* Fixed Preset Names
* Overhauled Update URL
* Extended Help topics
* Bug Fixes
* Del hotkey: Feature or ...?
* 1.3.1
* Versioning overhaul
* Corrected PrgCanBeShortct
* Fixed wrong Splash Image install
* Check URL types
* 1.3.2
* Fixed issues with Preset clicks
* Reverted a previous edits around FrontendInit 
* Re-organized & renamed temp variables
* Refresh PrglnchOpt on activate
* Resolved remaining PrgCanBeShortct issues
* 2.0
* Removed bad variable assignments.
* Upgrade old ini files.
* Restart Admin on access error.
* Re-integration of Resolve Shortcuts.
* Handles Windows associations.
* Min-Normal-Max Window launched Prgs.
* Detect running Prgs on PrgLnch init.
* Introducing Lnch Pad Slots.
* GUI can be run from any monitor attached to desktop.
* Batch Presets with Active Prgs can be removed.
* Code & Help files through the rinser.
* 2.1
* Fixed selected Prgs in Batch Prg list.
* Fixed cursor location on Prg cancel.
* Fixed Properties & Splash postions on non-default monitor.
* Match Batched Prgs on init detect.
* Fixed certain Prgs not showing active on Preset select.
* "List all compatible" selections disabled.
* Fixed Lnch Pad Slots not loading.
* Fixed various restart issues.
* Revisited text input validation.
* Added support for UNC paths.
* Revamped Borderless.
* 2.2
* Support for drag in files to Options.
* Gui layout revision for main form.
* New LnchPad Setup for game mods.
* Initialisation of single DOSBox game.
* Fixed cursor repositioning post multi-monitor batch run.
* Test run Prg resolution fixed on startup.
* Unsupported resolutions in ini addressed.
* Fixed file clean up on exit.
* Fixed write to no-existent ini file.
* Screensaver as resolved "-config" verb.
* Fixed Ctrl-Alt-P repositioning.
* Close Props in Ctrl-Alt-P reposition.
* CTRL-Z retrieval in edit boxes.
* Fixed monitor PID of active association.
* Resize RH buttons.
* Refactored Prg decomp.
* Fixed LnchPad Slot list input issue.
* Fixed SysWow64 redirection.
* Fix Del key on IniSlots.
* Fixed issues with Working Directory.
* Fixed folder shortcuts in Properties.
* Fixed folder shortcuts in test run.
* Tooltip monitor info on Monitor Name click.
* Fixed Del shortcut, "Resolve shortcut" revert to Nav.
* Fixed Prg find file Error followed by version error.
* New icon for PrgLnch.
* Disable Change Res for Folder shortcuts & special links.
* Plus a cast of unmentionable thousands.

* 2.3:
* Updated monitor detection & default monitor label.
* Extended command line parsing.Fixes for defPrgStrng.
* CTRL-Z Undo toggles.
* Drag'n Drop fix.
* Dialog replacement with Task Dialog.
* Fixed DoVersionErrorMessage.
* SelIniChoicePath now property.
* Fix RevertResLastPrgProc.
* PrgChgResPrgOnClose integration.
* TaskDialog Warning for ANSI build.
* ANSI fix in ChangeRes.
* Fixed KillPrg.
* Fix incorrect default resolution.
* Make regovar property.
* Fix no detection of Prg on startup.
* CopyToFromResdefaults for efficiency.
* Fix PrgLnch realignment on user Prg close.
* Decompile Executable Wrn in Ini file.
* Reposition form after ChangeRes only.
* CheckDefMissingMsg for monitor misconfig.
* Add Verify Device Numbers gui for monitorOrder.
* Added Missing Stock Resolutions gui.
* Fix TaskDialog positioning.
* Overhaul resolutions again.
* Add [Splashy: A SplashImage Replacement](https://github.com/lmstearn/Splashy/wiki).
* More resolution/multi monitor fixes.
* Store embedded splash images.
* All internal splash images fixed.
* Extra code for one monitor rigs.
* Finalized Splashy integration.
* Fixed ChgResonclose & CopyToFromRes.
* Fixed chm positions & StoreFetchPrgRes.
* Fixed RunChm: first run.
* ChkExistingProcess: non exec pathing.
* WarnAlreadyRunning: clarified Power Plan info.
* Fixed StoreFetchPrgRes.
* Fixed Monitor Bad Status message.
* Fixed DefResNoMatchRes.
* Fixed superfluous calls to GetResInfo.
* Fixed unsupported monitors.
* Var. checks & fixed LnchPad launch errors.
* Fix oldRedirectionValue & CleanupPID.
* Fixed launch splash error.
* Fixed Borderless.
* Fixed current/default resolution.
* Fixed List all compatible.
* Fixed FindStoredRes.
* Introduced KeepFilesInDir for PrgLnch files.
* Fixed fontDPI in LnchPad for oversize LB.
* Fixed Physical_Monitor.
* Implement PrgLnch.64Bit().
* Splashy 1.6
* Various issues fixed in LnchPad
* Plus a cast of unmentionable extras.

* 3.0:
* Implement Active Window Properties.
* Provision for TES utilities.
* Plus a stable of apprehended instablities.

* 3.1:
* Correct hang on certain resolution sets
* Remove unnecessary resolution mismatch dialogs.
* Fix reading of Skyrim (SSE) registry install key.
* Updated help file links to StearnVault.com.
* Plus a tiny troupe of dishevelled oddities.
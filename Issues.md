## Known issues in rc2
### Firefox
* Symptoms: History -> Recently closed * is permanently empty, firefox fails to restore a session
* somehow firefox fails to properly save it's profile when running under blackbox, this happened somewhere between v25 and v26
* probably we can track this down if we compare firefox' error console's output when running under explorer against the output when running under blackbox

### Core
* Menus
 * icons are fully saturated and not properly sized
* Workspace (probably issues with admin rights)
 * sometimes windows disappear completely when using workspaces, making the feature a russian roulette
 * some windows (like visual studio 2012/2013) refuse to disappear most of the time when switching workspaces
* Multimonitor
 * setwindowpos forces positive values for x/y, making screens left of the main unsuable for plugins
* misc
 * sometimes right clicks on plugins wouldn't work (I disable desktop right click with this line [#disable right-click blackbox.desktop.RightClick: ] in extension.rc.)

### bbLeanSkin
* 32bit application windows on 64bit
 * Symptoms: unskinned windows :(
* bbLeanSkin flicker
 * Symptoms: bbLeanSkin fails to detect that an application provides it's own frame and fights with it for dominance. requires annoying manual exclusion
* aero wonkyness
 * Symptoms: when aero is turned on, bbleanskin messes up badly. for now it should detect that aero is on and nicely shut itself off

### Theo's plugins
* they don't load (fixed in devel-branch)

### bbXO
* color-combinations may make it hard to see the playing pieces
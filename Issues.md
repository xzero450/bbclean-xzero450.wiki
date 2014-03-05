### Core
* Menus
 * some items set their options accordingly, but the options do not get saved
 * some items so not work as expected (separators)
* Workspace (probably issues with admin rights)
 * sometimes windows disappear completely when using workspaces, making the feature a russian roulette
 * some windows (like visual studio 2012/2013) refuse to disappear most of the time when switching workspaces
* Multimonitor
 * setwindowpos forces positive values for x/y, making screens left of the main unsuable for plugins
* misc
 * sometimes right clicks on plugins wouldn't work (I disable desktop right click with this line [#disable right-click blackbox.desktop.RightClick: ] in extension.rc.)

### bbLeanSkin
* bbLeanSkin flicker
 * Symptoms: bbLeanSkin fails to detect that an application provides it's own frame and fights with it for dominance. requires annoying manual exclusion
* aero wonkyness
 * Symptoms: when aero is turned on, bbleanskin messes up badly. for now it should detect that aero is on and nicely shut itself off

### bbXO
* color-combinations may make it hard to see the playing pieces
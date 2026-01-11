This page is where I set arbitrary standards to build towards, and then subsequently have to redo them. :)

# Standard file formats

## File Saves
The .dpy file was the realpolitik file extension for game saves, and held data as plaintext. With this, the data was stored in an accessible way, but with caveats on how the data was interpreted against fixed maps

The goal of this new standard is to adapt some technical 'improvements' for an updated .dpy standard. 

Option 1, the .dpy file will be a zipped folder (or unzipped in rare cases), and house detailed files with dedicated purposes (manifest, gamedata, gamehistory, gamestate, map, etc).
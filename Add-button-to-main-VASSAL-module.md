The VMDX release is designed to be an extension to VASSAL, but the ZIP can be used to add this functionality to the main module. 

In order to start, the customization needs to be placed into the module. I'll provide one method of doing this, but there may be other (better) methods.

# Get It
1. Download the ZIP release from the ArmadaData latest release.

# Put it into the VMOD
1. Rename the module from "ArmadaModule_-_4.4.0.vmod" to "ArmadaModule_-_4.4.0.zip" (changing it's ending to ".zip")
2. Open it in your favourite zip file editor
3. Copy the contents of the file ArmadaData.zip to the root of the zip file 
    a. This should be the first folder, with folders "sounds" and "images" in it.
    b. In the folder with folders "sounds" and "images", there should now be a new folder "com"
4. Rename the module from "ArmadaModule_-_4.4.0.zip" to "ArmadaModule_-_4.4.0.vmod" (changing it's ending to ".vmod")

# Add it so VASSAL knows what to do with it
1. Open Vassal, edit the module.
2. Right-click the top-level item "Star Wa...".
3. Click "Add imported class"
4. In the dialog box, type "com.geeksong.ArmadaData.ArmadaDataConfigurable" and click OK.
5. A new dialog will appear with the title "ArmadaDataConfigurable", click OK.
6. Save the module

Rejoice!
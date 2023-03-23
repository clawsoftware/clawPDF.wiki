# Intro

ClawPDF supports various actions that are executed after document creation. These allow to automate various workflows.

# Run Script

## Scenario 1

A workflow is to be created, which creates a zip archive from the document(s) after document creation. For this you can use an archiving program of your choice via `Run script`. In this example we use 7-Zip to create an archive. In addition, we set all the settings in the profile so that the document is created without saving dialog and opening the default viewer.

## Settings

Specify the following settings in the `Run Script`-Action:

- Script File: `C:\Program Files\7-Zip\7z.exe`
- Additional Script Parameters: `a "C:\Users\clawPDF\Desktop\Actions\Zip\<InputFilename>.zip"`
- Hide the process execution: `true`

![RunScript](https://raw.githubusercontent.com/clawsoftware/clawPDF/master/docs/images/RunScript/RunScript.png "Run Script")

- To save the document without displaying a save dialog, you can enable the `Auto Save` setting.

![AutoSave](https://raw.githubusercontent.com/clawsoftware/clawPDF/master/docs/images/General/AutoSave.png "Auto Save")

- To prevent the document from being opened with the default viewer after conversion, you can disable the `Open with default viewer after conversion` setting.

![OpenViewer](https://raw.githubusercontent.com/clawsoftware/clawPDF/master/docs/images/General/OpenViewer.png "Open Viewer")

## Demo

![RunScript](https://raw.githubusercontent.com/clawsoftware/clawPDF/master/docs/images/RunScript/RunScript.gif "Run Script")


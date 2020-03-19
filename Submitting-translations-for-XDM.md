# Create, Test and Submission of translation files

* Download english language file from: https://github.com/subhra74/xdm/blob/master/app/translations/en.txt
* Make changes to the file. Replace the engilsh text with your language text and save it with your languages locale code as filename ( like en for english, de for german )
* Save the file with UTF-8 encoding
* To Test it, goto XDM installation folder and copy xdman.jar to your Desktop or any other folder (on windows it should be in a folder named XDM in program files, on linux it should /opt/xdman, on mac os x its in Applications directory)
* Rename the file xdman.zip
* Open the file in any archiver, and extract the lang folder from the zip file
* Put your new translation file inside.
* Edit the map file. To make an entry put your file name without .txt extension along with the language name in english and your language, like de=German(Deutsch)
* Save the map file in UTF-8 option.
* Now add the lang folder back to the zip file.
* Rename the zip file back to the jar extension.
* Exit XDM from XDM menu File->Exit
* Copy the file back into XDM installation folder
* Start XDM and goto Tools->Language and select your language.
* Restart XDM.
* Check each screen and see all text are properly visible.
* Create a new issue to submit the translation

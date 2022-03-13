The Upload Action automates the synchronization process from GitHub to the Crowdin project by updating the source files.

The action knows which file to update by comparing the export path of the Crowdin source file with the location of the updated file, that means a new `en-US.ini` needs to get uploaded and configured manually on Crowdin to get updated the next time it changes.

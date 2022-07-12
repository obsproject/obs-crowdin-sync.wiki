The Upload Action automates the synchronization process from GitHub to the Crowdin project by updating the source files.

The action knows which file to update by comparing the export path of the Crowdin source file with the location of the updated file. It also uploads newly added files and removes deleted files on Crowdin.
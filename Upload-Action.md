The Upload Action automates the synchronization process from GitHub to the Crowdin project by updating the source files.

## Notice

The action knows which file to update by comparing the export path of the Crowdin source file with the location of the updated file, that means a new `en-US.ini` needs to get uploaded and configured manually on Crowdin to get updated the next time it changes.

## Update Process

As Crowdin's API doesn't provide the same features as the UI, the way you have to update a source file to achieve the same result is complicated.

**What is different in these methods?**

Using the API, moving a string in the English source file makes the strings on Crowdin get removed and re-added.

**What is the problem with that?**

Translators need to spend valuable time re-translating these strings and inactive languages simply loose the translations as there isn't anybody fixing it.

**How do you fix that?**

Through an overengineered workaround: (there is more to this story but nobody will understand either way)

1. Before updating the file on Crowdin, revert textual changes and keep the translations for changed (moved) strings.
2. If there have been textual changes, update the file on Crowdin again, but this time with the textual changes and without keeping translations.

This project includes a semi-automated translation system to keep pot file and other translations up to date.

There are 3 main operations when strings are changed:

1. Updating the `.pot` file.
2. Translating the strings and creating the `.po` and `.mo` files.
3. Updating the translation `.json` files for the javascript translations.

Updating the pot and producing the json files are done using wp-cli.  An operational WordPress install is required to run wp-cli.

1. The pot file is updated by manually triggering the make-pot.yml workload. This will produce a PR with an updated pot if strings, or their location in files, has changed.
1. When the PR is merged to develop with the updated pot PTC.WPML runs and should generate fresh po files and mo files with the new strings translated, opening a PR with them. This happens off-site in their system, and how fast the PR appears varies between just a minute or 2 up to as long as half an hour.
* * A translations PR sometimes appears even if the pot file hasn't changed,  this appears to happen if PTC decides it has found better translations for some string. I suggest we don't merge in those changes until a release is being prepped bacuse it can be a never ending cycle of little changes.
1. On translation branches the make-pot.yml workload runs automatically and will generate updated json files for the translations. A PR will be opened with the updates.
* * The json file PR should be merged into the translations PR.
* * The translations PR should be merged into develop.

Note: Review the new translations it is creating. Sometimes it just rewords existing translations and adds no value. Also, ensure that it translates the new strings that have been added.
This project includes a semi-automated translation system to keep pot file and other translations up to date.

1. When a PR pointing to develop has commits, an action runs that checks if the pot file has changed. If so, it regenerates the base pot file and opens a PR pointing to the base branch with the changes. This is the `make-pot.yml` action in the repo.
2. Merge that PR into the base branch.
3. When the PR is merged to develop PTC.WPML runs and should generate fresh po files and mo files with the new strings translated and open a PR with them. This happens off-site in their system, and how fast the PR appears varies between just a minute or 2 up to as long as half an hour.
4. That PR should be merged to develop to roll in the new translations.

Note: Review the new translations it is creating. Sometimes it just rewords existing translations and adds no value. Also, ensure that it translates the new strings that have been added.
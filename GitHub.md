# Branching
## master
This is the stable version that is tested and ready for use.
## staging
This is the most up-to-date version but is not fully tested out.

# Initial Cloning and Subsequent Pulls
To be safe whenever the repository is cloned or pulls are made you want to make sure all necessary packages are installed locally on your machine. The command to install all those packages is: `flutter pub get`.
# Merging
Before any merges happen run the following command: `dart fix --apply`. This will ensure that all the warnings that come from the linter are fixed. This will help avoid unnecessary merge conflicts that are only in conflict due to code formatting.
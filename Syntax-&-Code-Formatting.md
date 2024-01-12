# Naming Conventions & Style
All naming conventions and style used throughout this application come from the ones given by Dart: https://dart.dev/effective-dart/style
# Text Editor Formatting
The editor formatting is the default one for Dart. No additional changes should be made to avoid unnecessary merge conflicts.
## Additional Notes
### Trailing Commas 
* Trailing commas are to be used to allow for better auto-formatting from Dart. To ensure this `analysis_options.yaml` has a rule which requires trailing commas in the linter. 
### Method Parameters
* All parameters in a method should be named parameters as opposed to positional parameters
  `randomMethod({int title})` as opposed to `randomMethod(int title)`
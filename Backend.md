# Realm Utils

global config, write more...

# Model Creation

All Realm Models created in the codebase are to be **singular**. For example, if the model represents a car the model will be `Car` as opposed to a plural name that represent the corresponding table which in this case would be `Cars`.

Ex:
```dart
@RealmModel()
class _Car {
  @PrimaryKey()
  late ObjectId id;

  late String make;
  late String? model;
  late int? miles;
}
```
# After Schema Changes

After any changes to the schema.
1. The following command should be run: `dart run realm generate`
2. After running this command open the file: `realm_utils.dart` (should be under the path: `lib/utils/realm_utils.dart`)
3. In that realm file near the top the config variable is set, go to that variable.
4. In that variable add this additional parameter: `shouldDeleteIfMigrationNeeded: true`. It should now look like this
```
final Configuration config = Configuration.local(
  ...other parameters,
  shouldDeleteIfMigrationNeeded: true,
);
```
5. Do an action (such as creating a new avatar or clicking an old one) that should trigger a call to the DB. This should then delete the realm file since a migration is needed. At this point, you may need to restart your emulator to get back to the initial start screen. From there do an action that triggers a call to the DB again and it should now create the new realm file with the new schema on the emulator device.


# Accessing Realm File with Android Emulator
This assumes that you have not changed the path the realm file should be loaded on

1. Open Android Studio
2. Once the emulator is up and running click "Device Explorer" which should be on the side panel that's on the right side of the screen.
3. The path should be: `/data/data/<your-app-package-name>/files/default.realm`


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

After any changes to the schema the following command should be run: `dart run realm generate`

# Accessing Realm File with Android Emulator
This assumes that you have not changed the path the realm file should be loaded on

1. Open Android Studio
2. Once the emulator is up and running click "Device Explorer" which should be on the side panel that's on the right side of the screen.
3. The path should be: `/data/data/<your-app-package-name>/files/default.realm`

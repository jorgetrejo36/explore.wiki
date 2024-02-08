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
# Breaking Changes

- Connection event has changed: `loaded` is now `ready`
- Models are now directly available in `db` and `db.models` have been removed
- Model names are now in **CamelCase**
- `model.all` has been renamed into `model.find`, so the old `model.find` that get only one row does not exists anymore
- `db.modelsDir` has been renames into `db.load` and easier to use since the given paths are relative to the file that call the function.

## Dropped features

Some features that were deprecated in **0.7** are now removed:
- all *async* functions
- *required* validation rules

Other features have also been removed:
- `model.count` has been removed because it have been replaced by aggregate functions (see below).
- old `model.find` method does not exists anymore
- hooks *beforeSave* and *afterSave* have been removed because it's not pertinent to have a function that takes differents parameters you cannot distinguish

# Others new features

- An **use** method has been added to change the database after the connection
- An **escape** method has been added, that escapes the data (of the type you want) to make it injection proof
- Default values have been added at the connection
- A `close` event has been added
- Aggregation functions are now managed in the SELECT clause. For exemple, `COUNT(*)` will be `fields: [{count: '*'}]`
- In the **infos** object you get after a query, there is now two new values: `queryTime`, which is the time used by the query, and `totalTime`, which is the time used by the orm to create the query and execute it.

## Non-breaking removals

Some useless things that were not pertinent have been removed:
- type of fields in model definition
- size of fields in model definition
- keys in model definition

# Corrected bugs

- All the data were managed as strings. Now it also considers the type of the data sent
- Aliases fields are managed in all the queries
- Fields that are not defined in the model are still added to the query
- `between`, `min` and `max` validation rules now manage floating numbers

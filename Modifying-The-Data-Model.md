The data model is comprised of all the Mongoose schemas in the `models` directory. In order to ensure stability, there are a few rules for modifying the data model. Please find the appropriate heading and follow the recommended steps.

# Adding A Schema

Adding an object is always safe. New schemas may have required properties without default values because no data for this Schema exists in production yet. Adding default values is recommended for all properties that are not required.

# Adding A Property

All new properties **must** have a default value. Without a default value, each brigade will need to run a migration on their MongoDb instance. This is a high cost that we can easily avoid. If a default value does not make sense, consider adding a new schema and performing a query instead.

# Deleting A Property

Remove the property and all code that references the property in the same commit. This ensures that each commit can be safely and atomically pushed to production.

# Deleting A Schema

Remove the schema and all code that references the property in the same commit. This ensures that each commit can be safely and atomically pushed to production.
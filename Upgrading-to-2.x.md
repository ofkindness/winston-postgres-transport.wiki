1. Change winston transports name from pgNative to Postgres.
2. Remove tableName property from options object.
3. Specify either `sqlStatement` or a `tableConfig` property in the options object. 
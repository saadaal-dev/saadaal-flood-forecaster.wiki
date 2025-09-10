# Data Model remarks

- In `public` schema, the `sensor_readings` table marks `station_id` as foreign key for the table `station`, but the values of station_id are for example `BAIDOA_MOH` and the `id` in table `station` are for example `1`, `6`, `17`. So in case of join, they will never match.
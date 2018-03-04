<h2>Intro to flyway Configuration.</h2>
<h3>Create A New migration file</h3>
When making a change in db schema, you should name it as > V_1.0__add_tables.sql
First V then (_) then version name, must followed by previous version, then (__)double_under_score then action discription with `sql` suffix.
for additional : [Flyway Naming](https://flywaydb.org/documentation/migrations#naming)
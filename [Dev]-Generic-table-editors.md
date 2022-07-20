# Generic table editors (for developers)

<img width="1048" alt="image" src="https://user-images.githubusercontent.com/5689666/176902027-9cb857b0-9850-49e3-93a2-d52e93715c73.png">

In some cases it makes sense to create a specialized editor, e.g. `smart_scripts` internal structure (in the database) is a little bit compound (e.g. a way to link multiple actions), therefor `SmartScripts` has a special editor displaying events and actions.

However, in some cases there is no way to create anything but a generic view for table, columns and row. In this case `WDE.DatabaseEditors` project is used. Both the tables view on the left and the `game_event` editor is provided by this project. 

It is fully generic, i.e. it loads the tables definition from `json` files. The `json` files are stored in [`WDE.DatabaseEditors/DbDefinitions`](https://github.com/BAndysc/WoWDatabaseEditor/tree/master/WDE.DatabaseEditors/DbDefinitions) folder.

You might ask: if this is generic, why do we even need a json definition, why not generate it automatically using database columns? The thing is, this is a generic view, but thanks to the definition, the editor can interpret the data in a specific way. I.e. TrinityCore's `holiday_dates` table has a column `date_value` which is a number - seconds since 1st of January 2000 (a unix epoch time with an offset). Thanks to the provided definition, the editor will display the date in a human readable form:
<img width="617" alt="image" src="https://user-images.githubusercontent.com/5689666/180081612-d48be6bc-f39b-4b4d-8b15-f0754f197a11.png">

## Table editor modes

The generic table editor can work in three different modes, depending on a field `record_mode` in the json definition. Depending on the mode, the view is different and the generated query may vary.

### Template

<img width="1464" alt="image" src="https://user-images.githubusercontent.com/5689666/180081779-894526cf-cc43-4b8c-9d0e-fa21a48c061f.png">

`Template` mode can be used for tables that have a primary key consisting of **one** column, i.e. `creature_template`. 
In this mode, the user has to pick the key that one wants to edit.
This view presents table "column" in a vertical form - as rows. This is mainly due to the fact that `_template` tables usually have a lot of columns and scrolling horizontally is extremely inconvenient while vertical view makes much more sense.

<img width="877" alt="image" src="https://user-images.githubusercontent.com/5689666/180082463-c6c5e3e2-e3fb-47d4-bcc7-fd40c58c972d.png">

you can also use `search` option to quickly find a field by name.

The generated query will always be `update`, unless you insert a completely new key. This is due to the fact, that we shall never delete + insert from `_template` tables (for retail-like content). If however you are creating custom stuff, you can insert a new key and it will correctly generate insert query.

### SingleRow

<img width="1292" alt="image" src="https://user-images.githubusercontent.com/5689666/180083374-7007ed6f-9f2d-4cbb-a3fd-4c3190e5af4e.png">

`SingleRow` mode is the most universal, it can be used for tables with any primary key, as long as the columns in the key are numbers only (so no strings in table key). The view is very similar to a generic SQL viewers, **but** it makes use of the provided definition and presents the fields in a special way. I.e. in the screenshot above, `Start/End Time` columns are unix timestamp in the database, here displayed in a human-friendly form, `Holiday` is an entry from a DBC, here the corresponding name is shown.

In this mode, the user don't select any key to display, this view always displays all the rows, with pagination (in the bottom right corner) and with an ability to write a custom SQL query to filter.

The user can delete rows (DELETE query will be generated), can insert new rows (INSERT query will be generated), can edit non-key columns (UPDATE query will be generated) and can edit key columns (DELETE + INSERT will be generated, because changing a key is treated as a deletion + insertion in the editor).

### MultiRecord

<img width="1292" alt="image" src="https://user-images.githubusercontent.com/5689666/180085258-8fae8391-36d7-40c3-a42b-3e5f1b1cb949.png">

`MultiRecord` mode is the most specific one. It can be used for tables whose primary key contains **at least two columns**, yet _one of them_ is usually the one the user want to edit it by. I.e. Trinity's `creature_text` has a primary key of `(CreatureId, GroupId, Id)`. `Creature id` is a creature entry, while `group id` and `id` are just some consecutive numbers _per entry_. In other words: it doesn't make sense to edit (at once) _'all the creature texts, that has group id 1'_, yet it makes a lot of sense to edit (at once) _'all the creature texts, that belongs to creature id XYZ'_

In this mode, the user has to select the key one wants to edit. And despite the primary key having multiple columns, the user selects just one column, e.g. in the `creature_text` example, the user has to select the creature entry whose texts we want to edit.

In the view there is no pagination, there is no filtering, because by design we already see the rows which matches our selected key.

Also, when it comes to the query generation, it **never** generates UPDATE query, it always generates DELETE + INSERT query by the selected key.

# Generating definitions

As I've mentioned before, the table json definitions need to be provided, because without one the editor doesn't know how to display the data, however, it is possible to generate the definitions automatically and then modify it according to our needs.

To access this feature, open the settings and select 'Database table editor' tab:

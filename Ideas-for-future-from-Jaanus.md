Here I try to express my ideas for the future of Fabrik in hope that it would be helpful for the further development. 

## Packages
### Today
We have 2 ways to create packages

1 we choose lists & forms and export them for other sites
2 for own site we can create package only by installing an exported package
### Suggestion
Packages are created by default: when creating list & form we create also a new package or choose an existing package under which we create them. So they work also like categories.

We can export each package, including or excluding optionally visualizations. In case when we need (do we?) to choose lists/forms to be included/excluded, we do it for both lists and corresponding forms (not separately). 

We can import packages. In case when a package with this name already exists we can choose another name. 

## Joins: autocreated table and element names
### Today
List joins - when creating a group and then making it as repeated, we get a new table named parent_table_name_group_id_repeat with elements that we already created for this group plus autocreated field 'parent_id'

Repeatelements - when creating dbjoin/cdd as checkboxes or multiselect, fileupload in ajax mode etc, we get a bridge table named [your_parent_table_name]_repeat_[your_element_name] containing fields 'parent_id' and [your_element_name]

### Suggestions
Autocreated table name 

for group: [your_parent_table_name]_repeat_[user_defined_name]

when [user_defined_name] could be a custom one or the name of an existing db table

for repeatelement: [your_parent_table_pk]_repeat_[your_element_name]

for both: parent id field name = [your_parent_table_name]_[your_parent_table_pk], e.g cities_id or counties_MKOOD , depending on the real name of the existing pk

What if you try to create 
* new repeat group under list with main table [your_parent_table_name], you choose your [user_defined_name] and there is already one table named [user_defined_name]_repeat_[your_parent_table_name] (see the order of table names!)
* new repeatelement [your_element_name] under list with main table [your_parent_table_name] or in joined group that belongs to [your_parent_table_name] and there is already a table [your_element_name]_repeat_[your_parent_table_pk] (see again the order)

A dialog window asks: 

* group: there is already a bridge table between [your_parent_table_name] and [user_defined_name]. Would you still like to create a new one? Options "No, use an existing one", "Yes, create new", "cancel". 
* repeatelement: there is already a bridge table between db fields [your_parent_table_pk] and [your_element_name]. Would you still like to create a new one? Options "No, use an existing one", "Yes, create new", "cancel". 
(to be continued)
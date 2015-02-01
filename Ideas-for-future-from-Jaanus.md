Here I try to express my ideas for the future of Fabrik in hope that it would be helpful for the further development. 

## Packages
### Today
We have 2 ways to create packages
1) we choose lists & forms and export them for other sites
2) for own site we can create package only by installing an exported package
### Suggestion
Packages are created by default: when creating list & form we create also a new package or choose an existing package under which we create them. So they work also like categories. 
We can export each package, including or excluding optionally visualizations. In case when we need (do we?) to choose lists/forms to be included/excluded, we do it for both lists and corresponding forms (not separately). 
We can import packages. In case when a package with this name already exists we can choose another name. 

## Joins: autocreated table and element names
### Today
List joins - when creating a group and then making it as repeated, we get a new table with group id in its name and with an autocreated field 'parent_id'
Repeatelements - when creating dbjoin/cdd as checkboxes or multiselect, fileupload in ajax mode etc, we get a bridge table containing field parent_id and the same field name like the main element has.
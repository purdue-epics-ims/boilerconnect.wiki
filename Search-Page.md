The search feature has been updated to allow searching of objects of a specific model by certain criteria. 

Previously, the search only searched groups and matched base on groupname.  However, with the addition of linked category tags on Jobs and Organizations, it becomes necessary to search groups based on Category.

The search page now accepts more robust search terms in the form of **search**,**search_model** and **search_by** GET attributes.

## What the parameters do
* The **search** attribute is still used for the search string, as it was before the change.

* **search_model** is the kind of object you are searching for.  In most cases this will be *organization*

* **search_by** is the attribute or relation where the **search** string should be applied.

## Examples
These are examples of desired searches and their accompanying GET parameters.
* To find all Organizations which have 'foobar' in their name
  * **search** - foobar
  * **search_model** - organization
  * **search_by** - name
* To list all Organizations in a particular Category 'foobar'
  * **search** - foobar
  * **search_model** - organization
  * **search_by** - category

Only a minimal set of search parameters are supported right now. Check the *search* view in views.py to see what is supported.

`WWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWW`


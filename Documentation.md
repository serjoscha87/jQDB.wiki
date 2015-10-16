# Documentation

## js-side configuration properties
__bold__ properties are required

> * [connector](#connector)
> * [__db__](#db)
> * [__primary_key_fields__](#primary_key_fields)
> * [__fields__](#fields)
>  * [editable](#editable)
>  * [type](#type)
>  * [label](#label)
>  * [_select_elements_](#select_elements) (for type:=select only)
>  * [_select_free_edit_](#select_free_edit) (for type:=select only)
> * [condition](#condition)
> * [elements_per_page](#elements_per_page)
> * [delete_permitted](#delete_permitted)
> * [create_permitted](#create_permitted)
> * [init_page](#init_page)
> * [codebase](#codebase)
> * [row_delete_markup](#row_delete_markup)
> * [paging_entry_markup](#paging_entry_markup)
> * [prompt_before_delete](#prompt_before_delete)
> * [callbacks](#callbacks)
>  * [dataLoaded](#dataLoaded)
>  * [updateSuccess](#updateSuccess)
>  * [insertSuccess](#insertSuccess)
>  * [deleteSuccess](#deleteSuccess)

## property detail
### connector
Concrete connectors are defined in php on the server-side. Currently there is only a mysql connector coming with jQDB. Within the connector definition there is a method called 
```php
public function getIdentifier()
```
which's returned value must be use in the 'connector' js-config property

***

### __db__
The database jQDB shall be displaying inline. Note that this table can be clearly restricted when using "useSecureMode" in the config.class.inc.php 

***

### __primary_key_fields__
One single column name or js array with column names for a combined key which is used to clearly determine a primary key for each tuple which is used for updating and deletion

***

### __fields__
The fields that shall be displayed and how they are displayed by jQDB.
use a js object to list the desired fields. See demo if you don't know how to

> #### editable
> Sub-config property of [__fields__](#fields)

> **Possible values:** true, false<br/>
> **Default if unset:** false

> If set to true this field / column will be editable in **all** rows

***

> #### type
> Sub-config property of [__fields__](#fields)

> The type definition determines what cell editor jQDB shall be using for this field's data.<br/>
> If you want everything to be plain input fields use 'string' or omit the type configuration

> **Possible values:**
> * string _(a plain input that **could** be used for every datatype)_
> * int _(input for numbers only)_
> * bool _(checkbox input for yes/no ; true / false ; 1/0)_
> * select _(a dropdown box with predefined options to choose from)_

> **Default if unset:** string 

***

> #### label
> Sub-config property of [__fields__](#fields)

> What shall be displayed in the jQDB table header above the column which belongs to the currently configured field. 
> Omitting this will cause jQDB to print the field-name as label

***

> #### _select_elements_
> Sub-config property of [__fields__](#fields)

> **required if type := select**

> **Expects:** js array of values that shall be displayed in the dropdown box<br/>
> **If unset:** jQDB will not work

> example
> ```javascript
>  select_elements : ['a','b','c']
> ```

***

> #### _select_free_edit_
> Sub-config property of [__fields__](#fields)

> **CURRENTLY required if type := select**

> **Possible values:** true, false<br/>
> **Default if unset:** crash<br/>
> ToDo make false on default<br/>
> So currently this fields cannot be omitted

***

### condition
<h1>UNDER CONSTRUCTION</h1>
### elements_per_page
### delete_permitted
### create_permitted
### init_page
### codebase
### row_delete_markup
### paging_entry_markup
### prompt_before_delete
### callbacks
#### dataLoaded
#### updateSuccess
#### insertSuccess
#### deleteSuccess
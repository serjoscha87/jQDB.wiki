# Documentation

## js-side configuration properties
__bold__ properties are required

* [connector](#connector)
* [__db__](#db)
* [__primary_key_fields__](#primary_key_fields)
* [__fields__](#fields)
 * [editable](#editable)
 * [type](#type)
 * [label](#label)
 * [_select_elements_](#select_elements) (for type:=select only)
 * [_select_free_edit_](#select_free_edit) (for type:=select only)
* [condition](#condition)
* [elements_per_page](#elements_per_page)
* [delete_permitted](#delete_permitted)
* [create_permitted](#create_permitted)
* [init_page](#init_page)
* [codebase](#codebase)
* [row_delete_markup](#row_delete_markup)
* [paging_entry_markup](#paging_entry_markup)
* [prompt_before_delete](#prompt_before_delete)
* [callbacks](#callbacks)
 * [dataLoaded](#dataLoaded)
 * [updateSuccess](#updateSuccess)
 * [insertSuccess](#insertSuccess)
 * [deleteSuccess](#deleteSuccess)

## property detail
### connector
Connectors are defined in php on the server-side. Currently there is only a mysql connector. Within the connector definition there is a method called 
```php
public function getIdentifier()
```
which's returned label must be use in 
### __db__
### __primary_key_fields__
### __fields__
#### editable
#### type
#### label
#### _select_elements_
#### _select_free_edit_
### condition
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
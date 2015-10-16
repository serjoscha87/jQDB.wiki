<h1>DOM needed</h1>

<h2>document header</h2>
```html
<!-- ... -->
<head>
  <script src="jquery.min.js"></script>
  <script src="jQDB/jQDB.js" ></script><!-- the script lib -->
  <script src="script.js" ></script><!-- your custom script to make configuration and definitions -->
  <link type="text/css" href="jQDB/jQDB.css" rel="stylesheet" /><!-- default styles from and for jQDB -->
</head>
<!-- more html -->
```

<h2>document body</h2>
**Note:** Always use a table as base dom-element! jQDB relies on this
```html
<!-- ... -->
<body>
   <table class="jQDB"></table>
</body>
<!-- more html -->
```
That's all for the DOM!

<h1>script.js (sample!)</h1>
This sample configuration lists nearly all possible config values
```javascript
$(document).ready(function() {

   $('table.jQDB').jQDB({
      //connector            : 'mysql', // can be omitted - the default connector is mysql
      db                   : 'test',
      table                : 'test_1',
      primary_key_fields   : ['id'], //['foo','bar'], // the id field(s) of the table declared using an array.. example: composed PK from ['name','surname','address']
      
      fields : {
         // fields that shall not be displayed may simply be omitted in the conf
         //id : {
             //editable : false
         //},
         foo : {
            editable : true,
            type : 'string'
         },
         bar : {
            editable : true,
            type : 'int',
            label : 'bar!!'
         },
         some_bool : {
            editable : true,
            type : 'bool'
         },
         dropdown : {
            editable : true,
            type : 'select',
            select_elements : [
               '',
               'foo',
               'bar',
               'quxx',
               'bla'
            ],
            select_free_edit : true // enables to right click the select box to enter a free value
         }
      },
      //order_by : ['foo', 'ASC'],
      condition : [
         //['foo', 'LIKE', '%test%', 'OR'],
         //['bar', 'LIKE', '%test%']
         //['id', '=', 66]
      ],
      elements_per_page : 10,
      delete_permitted : true,
      create_permitted : true,
      //init_page : 3,
      codebase : './', // where jQDB sources are located; in most cases this prop can be bypassed
      //row_delete_markup : '<b title="DELETE">X</b>',
      paging_entry_markup : '<b title="PAGE %num">%num</b>',
      prompt_before_delete : 'Are you sure?', // [false | string | <UNSET/property completely omitted>] ; don't use true
      //prompt_before_delete : false,
      callbacks : {
         dataLoaded : function(res) {
            //console.info(res);
         },
         updateSuccess : function(res) {
            //console.info(res);
         },
         insertSuccess : function (res) {
            //console.info(res);
         },
         deleteSuccess : function (res) {
            //console.info(res);
         }
      }
   });

});
```

<h1>Server-Side php configuration</h1>
<h3>("config.class.inc.php" within jQDB dir)</h3>
The usage should be self-explaining: the first three methods must return your DB-connection credentials
```php
<?php

namespace jQDB;

class Config implements iConfig {
   
   public static function getHost() {
      return "localhost";
   }
   
   public static function getPassword() {
      return "pass";
   }
   
   public static function getUsername() {
      return "user";
   }
   
   public static function useSecureMode() {
//      return true;
      return false;
   }
   
   /*
    * ONLY NEEDED WHEN useSecureMode RETURNS TRUE (and so secure mode is enabled)
    */
   public static function getValidTables() {
      return array(
          'test_1' => array(
              // valid fields (all that are used for any query must be defined, otherwise secure mode blocks using a used field)
              'id',
              'foo',
              'bar',
              'some_bool'
              ),
          );
   }
   
   /*
    * useSecureMode => TRUE only
    */
   public static function getValidDBs() {
      return array('test');
   }
   
}
```

<h1>Everything put together</h1>
```html
<!DOCTYPE html>
<html>
   <head>
      <meta charset="UTF-8">
      <title>jQDB - demo</title>
      <script src="jquery-2.1.1.min.js"></script>
      <script src="jquery-ui.min.js"></script><!-- nice to have, but not required -->
      <script src="jQDB/jQDB.js" ></script><!-- the script lib -->
      <script src="script.js" ></script><!-- your custom script to make configuration and definitions -->
      <link type="text/css" href="jQDB/jQDB.css" rel="stylesheet" /><!-- default styles from and for jQDB -->
      <style type="text/css"></style>
   </head>
   <body>      
      <table class="jQDB">
      </table>
   </body>
</html>
```
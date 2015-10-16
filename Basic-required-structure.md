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

<h2>script.js (sample!)</h2>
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
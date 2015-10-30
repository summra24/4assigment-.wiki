###Q1                                        ##### DataType in MySQL .....
   ###DataType......
Data type is a term used in programing.it is a classification of data that help to defined the variable in database.
variable is a space in a memory . each veriable has its own datatype...
some important datatype in MySQL are as follows.........
     ###1.Numeric DataType.
     ###2.String DataType.
     ###3.Data And Time DataType.
###Numeric DataType......
this data type is use for normal numbers. its contain integer and float values.like 1,2,3....
1.0,3.6,4.7..........
they can be added , subtracted , multiplied and devided...
         ###Description
###**TINYINT** A very small integer 
###**SMALLINT** A small integer 
###**MEDIUMINT** A medium-sized integer 
###**INT** A standard integer 
###**BIGINT** A large integer 
###**DECIMAL** A fixed-point number 
###**FLOAT** A single-precision floating-point number 
###**DOUBLE** A double-precision floating-point number
      ###String Data Type......
 this data type is used for text and binary data number store in a text base field and not available for use in mathematical equation without converting them...
            ### Description
###**CHAR** A fixed-length non-binary (character) string
###**VARCHAR** A variable-length non-binary string 
###**BINARY** A fixed-length binary string 
###**VARBINARY** A variable-length binary string 
###**TINYBLOB** A very small BLOB (binary large object) 
###**BLOB** A small BLOB 
###**MEDIUMBLOB** A medium-sized BLOB 
###**LONGBLOB** A large BLOB 
 __________________________________________________________________________________________________________________
###Q2
           ### what is the DDL and DML .......

  ####DDL......
it stand for Data Definition Language .it is used for defined the structure of database.
some DDL statements are as follows...◦CREATE - to create objects in the database
◦ALTER - alters the structure of the database
◦DROP - delete objects from the database
◦TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed
◦COMMENT - add comments to the data dictionary
◦RENAME - rename an object
   ###DML
Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples:
◦SELECT - retrieve data from the a database
◦INSERT - insert data into a table
◦UPDATE - updates existing data within a table
◦DELETE - deletes all records from a table, the space for the records remain
◦MERGE - UPSERT operation (insert or update)
◦CALL - call a PL/SQL or Java subprogram
◦EXPLAIN PLAN - explain access path to data
◦LOCK TABLE - control concurry
________________________________________________________________________________________________________________
###Q3
                ##### What is Difference between Varchar and Char.......

                             ###Varchar..........
     1.it is a variable length.
     2.it is used dynamic memory location.
     3.it is used to store alphanumeric data variable length.
     4.it is slow.
                            ###Char..............
     1.it is fixed length.
     2.if your content is a fixed size you get better performance with char it mean row of your table must contain all fixed size field.
    3.it hold 225 character.
    4.it use static memory location .
    5.it is faster.
                                                                                 SummraMunawar Roll No 50
_________________________________________________________________________________________________________________
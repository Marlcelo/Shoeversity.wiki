## Tables
1. Plural names for tables
2. Camel Case for table names 
3. Prefix all table names with "tbl" (_e.g. tblUsers, tblBrands_)
4. Singular names for columns/attributes
5. Lowercase + underscore for attributes
6. Prefix all attributes with the starting letter of its table (_e.g. u_id, u_firstname_)


## Stored Procedures
1. Uppercase + underscore for all stored procedure names
2. Precede all stored procedure names with "SP_" (_e.g. SP_INS_NEWUSER()_)
3. Follow this format when naming: `SP_<action>_<object>()` 
   Where `<action>` can be any of the following:
   > * ADD - used for `INSERT` statements
   > * GET - used for `SELECT` statements
   > * DEL - used for `DELETE` statements
   > * SET - used for `UPDATE` statements
   >
   For example, `SP_ADD_NEWUSER()`
   >
   **Note**: If you're unfamiliar with Stored Procedures, check out [this link](https://www.sitepoint.com/stored-procedures-mysql-php/).  


## Functions
1. Uppercase + underscore for all function names
2. Precede all function names with "FN_" (_e.g. FN_SET_HASHEDPASSWORD()_)
3. Follow this format when naming: `FN_<action>_<object>()` 
   Where `<action>` can be any of the following:
   > * ADD - used for `INSERT` statements
   > * GET - used for `SELECT` statements
   > * DEL - used for `DELETE` statements
   > * SET - used for `UPDATE` statements or when manipulating data (_ex: hashing a password_)
   >
   **Note**: If you're unfamiliar with MySQL Functions, check out [this link](https://dev.mysql.com/doc/refman/5.7/en/create-procedure.html).  
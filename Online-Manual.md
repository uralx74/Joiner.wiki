To configure the Joiner need to create xml configure file. 
Also you can create bat file for start execute. Execute trought bat file provides more features like:
* Silence mode
* Logging to .log file
* Automatically close the program after the task is completed
* and more...

## Command-line using

In general, the format of the command line looks like this:  
```javascript
Joiner [-c=путь_к_файлу] [-du=my_user1 -dp=my_password1] [-su=my_user2 -sp=my_password2] [-h] [...]
```
### Command-line arguments

```javascript
  -h | -help - Show help
  -i | -info - Show info about author
  -c | -config = <path_to_file> - Specify path to the xml config file

  -su | -srcuser - Source Database Username in open text
  -sp | -srcpassword - Source Database Password in open text
  -du | -dstuser - Destination Database Username in open text
  -dp | -dstpassword - Destination Database Password in open text
  -gp | -getpassword - Show encoded value of password
   
  -ac | -accesscode - Show encoded value of username and password
  -acp | -accesscodepersonal - Show encoded value of username and password linked to OS user  (not realised)
  -acw | -accesscodeworkstation - Show encoded value of username and password linked to personal workstation (not realised)
   
  -s | -silent - Silent mode
  -a | -auto - Auto start execute (not needs with -s/-silent option)
  -ae | -autoexit - Auto exit after execute (not needs with -s/-silent option)
  -l | -log = <path_to_file> - Specify path to the log file
  -lr | -logrewrite - Rewrite log file
```

---

## Features of use
### Excel files
You can use .xls/.xlsx file like sorce and like destination. 
First (title) row - of xls or xlsx file must be row with names of fields. First blank value in this row will be sign that table is end.

### Text files
You can use txt file only like destination. And in this case you needs to mark fields in text like ":field_name".

---

## Examples Xml config file

#### Excel to Dbf
```xml
<?xml version="1.0" encoding="windows-1251"?>
<config>
  <import>
      <excel file="..\data\*_import.xlsx" />
  </import>
  <export>
    <dbase4 file="..\data\result.dbf" truncate="true">
      <field name="t" name_src="t" type="C" length="20"/>
    </dbase4>
  </export>
</config>
```

#### Excel to Excel (Multiple files to one file)

```xml
<?xml version="1.0" encoding="windows-1251"?>
<config>
  <import>
      <excel file="..\data\*_import.xlsx" />
  </import>
  <export>
    <excel file="..\data\result.xlsx" truncate="true">
      <field name="t" name_src="t" format="@"/>
    </excel>
  </export>
</config>
```

#### Dbf to Oracle throuth Pl/Sql-procedure (Multiple files to one file)
```xml
<?xml version="1.0" encoding="windows-1251"?>
<config>
  <import>
      <dbase4 file="s:\CMI\Joiner\input_mailbank\bd*.dbf"/>
  </import>
  <export>
    <oraproc server="10.7.0.10:1521:esale" procedure="PK_ADMIN_EDIT.P_MAILBANK_ADD_ED_new" table="nasel_mailbank" truncate="true" code="йr.%eфquot;fЧД5">
      <field name="p_nsezon" name_src="nsezon"/>
      <field name="p_summa_e" name_src="summa_e"/>
      <field name="p_p_nd" name_src="p_nd"/>
      <!-- Disabled -->
      <field name="gorod" type="C" length="40" enable="false"/>
    </oraproc>
  </export>
</config>
```

## Examples command line
```javascript
joiner -c="..\config\config_xlsx2dbf.xml" -l="..\log\%%d_%%t_joiner_xlsx2dbf.log" -lr -a
```
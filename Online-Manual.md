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

## Config file format
```xml
<?xml version="1.0" encoding="windows-1251"?>
<config>
    <import>

        Source settings

    </import>
    <export>
    
        Destination (result) setting

    </export>
</config>
```


### Source settings example
```xml
<dbase4 file="s:\path\input_mailbank\*.dbf"/>
```
```xml
<dbase4 file="s:\path\bd_the_file.dbf"/>
```
```xml
<excel file="..\data\*_import.xlsx" />
```
```xml
<orasql sql="c:\path\import.sql" server="10.7.0.10:1521:esale" code="adfadfgreqb34fhgjhds1435" retry_count="1" retry_interval="10"/>
```
```xml
<orasql sql="c:\path\import.sql" server="10.7.0.10:1521:esale" username="myusername" password="mypwd" />
```
```xml
<oratable table="sales" server="10.7.0.10:1521:esale" username="myusername" password="mypwd" /> 
```
### Destination (result) settings example

#### Dbf
```xml
<dbase4 file="..\data\result.dbf" truncate="true" retry_count="3" retry_interval="60">
    <field name="first_name" name_src="field_in_souce01" type="C" length="60"/>
    <field name="second_name" name_src="field_in_souce02" type="C" length="60" active="true"/>
    <field name="cars_pcs" type="N" length="2" decimals="0" enable="false"/>
    <field name="saldo" type="N" length="9" decimals="2"/>
    <field name="pay_dt" type="D"/> 
</dbase4>
```

**Type** must be one of the following values: C, D, F, L, M, N



#### Excel
```xml
<excel file="c:\myfolder\result.xlsx" truncate="true" retry_count="3" retry_interval="60">
    <field name="column_title01" name_src="field_in_souce01" format="@" active="true"/>
    <field name="column_title02" name_src="field_in_souce02" format="0.00"/>
    <field name="column_title03" format="0.00"/>
</excel>
```

#### Oracle Procedure
```xml
<oraproc server="10.7.0.10:1521:GREATTUBE" procedure="PIPE_STGUP_PKG.p_stageup_pipe" table="pipe" truncate="true" username="stageup_operator" password="Oasys174">
    <field name="pipe_id" name_src="pipe_no"/>
    <field name="tns" name_src="weight"/>
    <field name="wall" name_src="wall_width"/>
    <field name="diam" name_src="size "/>
        <!-- Disabled -->
    <field name="manufacture" enable="false"/>
</oraproc>
``` 

#### Oracle Table
```xml
<oratable server="10.7.0.10:1521:esale" table="pipe" truncate="true" username="stageup_operator" password="Oasys174">
    <field name="pipe_id" name_src="pipe_no"/>
    <field name="tns" name_src="weight"/>
    <field name="wall" name_src="wall_width"/>
    <field name="diam" name_src="size"/>
        <!-- Disabled -->
    <field name="manufacture" enable="false"/>
</oratable> 
```

#### Sql text
```xml
<sqltext template="c:\example\export.sql" file="c:\Output\result.sql">
    <field name="dt" name_src="char_val_dttm"/>
    <field name="test_field" name_src="test_field"/>
</sqltext> 
```
Template file c:\example\export.sql must be text file like:

```sql
select 
  ci_acct.acct_id
  , decode (pp.acct_id, null, 0, 1) pp
  , to_date('/**:dt**/','yyyy-mm-dd') dt
  , /**:test_field**/ test_field
from ci_acct
```

Then fields like /**:test_field**/ and /**:dt**/ will be replaced to values in fields test_field and char_val_dttm in first row of source.

### Common parameters
**name_src:**
The name of field at Source.
If name_src not specified then this parameter equals name.

**Code:**
This is an encrypted username and password value. To get this value you need to run a program with special keys.

**Truncate:**
If truncate is true then Destination before loading data table would be truncated.

**Retry_interval:**
Interval in seconds between attempts to open a dataset.

**Active:**
If Active is true (default: true), then the application will use this field during data copying. Otherwise, the field will simply be created in the Destination (if it did not exist before).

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
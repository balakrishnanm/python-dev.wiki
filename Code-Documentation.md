In this wiki, we defined the format to write code documentation ( with docstring ) for our python code which contains functions, classes & modules.

# Functions : 
There are 5 sections in function docstring such as summary, parameters, example, returns and raises. <br>

Follow the below format to write it ( indentation matters ),
* first line with function summary
* blank line
* function parameters with format ( :param <parameter1>: <description>). if multiple inputs, write it in next line.
* blank line
* function return values with format ( :return: <return description>)
* function return type with format ( :rtype: <type> )
* blank line
* example to show how to call this function ( :Example: )
* blank line
* relevant code for example 
* blank line
* if function raises any exception, write one by one with format ( :raises <Exception_name>: <description>)

A function(update_time) written with docstring with above format,
```
    def update_time(self, val):
        """Do set environment TZ to UTC timezone
        
        :param val1: ( Integer ) input time

        :return: epoch time of input.
        :rtype: int.
		
        :Example:

        >>> import cmppackage.bkpmon
        >>> Bkpmon1 = cmppackage.bkpmon.Bkpmon('ICP','icphdb.wdf.sap.corp','20190401000000','20190414000000')
        >>> Bkpmon1.update_time('20190415011010')
            1555270810 
      
        :raises Exception: raised with customer message if input time in invalid.
        
        """
		
        if val < 1:
            raise Exception("update_time : Input parameter val contains negative number.")
        os.environ['TZ']='UTC'
        date_time = val
        pattern = '%Y%m%d%H%M%S'
        """input epoch time gets converted here to format yyyymmddhhmmss"""
        epoch = int(time.mktime(time.strptime(date_time,pattern)))
        return epoch
```

In above sections, optional sections are,
* parameters - if no arguments to function
* returns - if no return values
* raises - if no exception raised
* Example - this is not required for all functions, identify some important functions and write it.

Sphinx html page show this as, <br>
<img src="https://github.com/standard_code_documentation/docstring_function.png" width="500" height="250">
<br>


# Modules
Module is a member of a package, the docstring for module contains sections such as module-oneline-summary, module description, usage, attributes ( module level variables ) , tasks

Follow the below format to write it,
* oneline module summary
* blank line
* description about module with ( 2 3 lines )
* blank line
* "Usage :" and in next line underline it with -
* blank line
* usage_info with indentation
* if code block, add :: at end of usage_info
* blank line
* "Attributes :" and in next line underline it with -
* blank line
* module parameters with format ( parameter 1 : ( type ) description )
* "Tasks/Todo : " and in next line underline it with -
* blank line
* bullet points to list module tasks.
* blank line.

```
"""
main module for myproject.

This module is developed to explore python toolkit. for code documentation, 
sphinx is going to be used. this project will get few command line arguments, 
get respective backup data from BKPMON and list the backups.

Usage :
--------

    The code block can be written using(::). This project be executed like::

        $ python myproject.py -s icphdb.wdf.sap.corp -d ICP -n 5

Attributes :
------------

    There is no module level variable
	
Tasks :
-------

    * communicate to CMP
    * get_backup_data webservice
    * fetch backup list.
	
For obtaining backup list of a database system (db_name+db_host) for a period.

"""
```
All sections are mandatory for module docstring.

Sphinx html page show this as,<br>
<img src="https://github.com/standard_code_documentation/docstring_module.png" width="500" height="400">
<br>


# Classes
Class is a member of a module, the docstring for class contains sections such as module-oneline-summary, module description, usage, attributes ( module level variables ) , tasks

Follow the below format to write it,
* oneline module summary
* blank line
* description about class with ( 2 3 lines )
* blank line
* "Parameters :"
* blank line
* parameters list received by __init__ method in bullet ted list.
* blank line
* "Attributes :"
* blank line
* class variables list in bullet ted list.
* blank line
* Example to describe how to invoke this class with format( :Example: )
* blank line.
* code block to show about invoking this class.
* blank line.
* "Raises :"
* blank line
* list the exceptions one by one.
* blank line.
* "Note :"
* blank line.
* provide any additional info required.

```
class Bkpmon:
    """This Bkpmon class is for triggering a web service call.

    This zbaws_backup_get_backup_time in CMP is responsible for providing
    backup data for given input parameters such db sid, db host, starttime, 
    end time and level ( optional ).

    Parameters ( received by __init__ ) :
	
    * dbname: ( str ) database name.
    * dbhost: ( str ) database host.
    * starttime: ( date ) from date.
    * endtime: ( date ) to date.

    Attributes ( class variables ) :
	
    * URL: ( str ) cmp url.
    * headers: ( str ) cmp header details.
    * data: ( str ) actual webservice xml.
	
    :Example:

    >>> import cmppackage.bkpmon
    >>> Bkpmon1 = cmppackage.bkpmon.Bkpmon('ICP','icphdb.wdf.sap.corp','20190401000000','20190414000000')
    
    Raises :
   
    Exception : raised with custom message when output returned by bkpmon is invalid.

    Note :

    none.
	
    """
    def __init__(self, dbname, dbhost, starttime, endtime):
```

Except "Raises :" and "Note : " sections, all other sections are mandatory.

Sphinx html page show this as,<br>
<img src="https://github.com/standard_code_documentation/docstring_class.png" width="500" height="400">
<br>


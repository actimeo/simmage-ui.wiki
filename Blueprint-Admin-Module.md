- To create a new module for the admin side, use the following command : 
     * ng g(enerate) admin-module admin/_module-name_

- Below is the list of the files which need to be modified : 
     * _module-name_.service.ts : 
           - replace all urls used for pgcall to match the pg functions
           - add all necessary fields to match the class(es) generated from the database table(s)
           - uncomment the import line at the top of the file, remove the fake-class (used to avoid any error when trying to run the website just after generating the module), and update the import link accordingly to retrieve the class(es) which are used in the file
     * _module-name_-list.component.ts : 
           - update _iseSelected_ function at the end of file so the id name matches the one of the class
     * _module-name_-list.component.html : 
           - bla
- To create a new module for the admin side, use the following command : 
     * ng g(enerate) admin-module admin/_module-name_

- Bellow is the list of the files which need to be modified : 
     * _module-name_.service.ts : 
           - replace all urls used for __pgcall__ to match the pg functions
           - add all necessary fields to match the class(es) generated from the database table(s)
           - uncomment the import line at the top of the file, remove the fake-class (used to avoid any error when trying to run the website just after generating the module), and update the import link accordingly to retrieve the class(es) which are used in the file
     * _module-name_-list.component.ts : 
           - update __isSelected__ function at the end of file so the id name matches the one of the class
     * _module-name_-list.component.html : 
           - add all necessary fields that should be shown on each object occurrence
           - replace all fields names to match the class used
     * _module-name_-form.component.ts : 
           - add any _FormControl_ required to match the number of fields in the class
           - add those fields in _originalData_, and replace those already existing by the class fields
           - inside __ngOnInit__ function, initialize the new form controls, add them to the _Form_Builder_, and add their set values (either to the ones retrieved from the route or default values)
           - update __setOriginalDataFromFields__ and __originalDataChanged__ to replace _originalData_ fields values and to check whether those values were changed or not
     * _module-name_-form.component.html : 
           - add new inputs/selector/checkbox/etc... to match the formControls created before
     * admin.routing.ts : 
           - add a new path to match the new module (__path__ name must be "_module-name_" ; __loadChildren__ must be "app/admin/_module-name_/_module-name_.module#*ModuleName*Module")
     * all files ending with .spec.ts : 
           - update all tests files to match the calls defined in _module-name_.service.ts file
           - be aware of field names !
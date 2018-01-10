The destination view allows the user to specify the contact group to be used for generating the temporary contacts  for the *Holiday Card* friendly mailing list.

* _group_: Specifies the contact group container to use for housing the temporary contact entries. Note: This group must be empty. If it is not empty, any attempt to generate the mailing list contacts will result in an error and the destination group will remain unchanged.
***
* _Reset Mailing List_: The reset button will delete all of the contact entries within the currently selected destination _group_. This action is **_permanent_** and cannot be undone. The application will warn the user of the number of entries that are about to be deleted before the committing the operation.
* _Generate Mailing List_: The generate button will:  
    * Ensure that the destination _group_ is empty.  
    * Generate temporary contact entries from the source _container_ where both the specified _related name_ and _postal address_ are found.  
    * Store the generated contact entries in the destination _group_
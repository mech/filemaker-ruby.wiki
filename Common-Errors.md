## Followings are common errors you may encountered

* **101 (Record is missing)** - As the recid is incremental, if we create a record that has error, it will not be saved and thus the recid has been used and thrown away. You can expect a black hole here.
* **102 (Field is missing)** - Please check your `fm_name` to see if the field name is spelled correctly.
* **303 (Database schema is in use by another user)** - This happen when database designer is modifying the field options and in the process of defining the database schema.
* **401 (No records match the request)** - The query does not match anything returned from FileMaker. Usually, we will just return an empty array.
* **8003 (Lock conflict with database users or other error)** - Undocumented error code. This happen often when client is still editing the record when we try to save it?

## Find Operators

[FileMaker find operators](http://help.filemaker.com/app/answers/detail/a_id/13715/~/refining-find-requests-in-filemaker-pro-using-find-operators)

If you want to search for email, you need to use `\@` to escape it:

`User.where(email: 'bob\@example.com')`
Followings are common errors you may encountered

* **303 (Database schema is in use by another user)** - This happen when database designer is modifying the field options and in the process of defining the database schema.
* **401 (No records match the request)** - The query does not match anything returned from FileMaker. Usually, we will just return an empty array.
* **8003 (Lock conflict with database users or other error)** - Undocumented error code. This happen often when client is still editing the record when we try to save it?
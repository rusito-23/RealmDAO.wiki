## Important Observations:
* All of these functions run in a background thread!
* Please check *every* required type for each function
* Every GET method (findAll, findByPk ... ) returns the S associated type and not the object!
Unless you defined the transfer() method to return self.

## Available methods:

* save
* saveAutoincrement
* saveAll
* findAll
* findByPrimaryKey
* updateByPrimaryKEy
* deleteAll
* resolve

## Available attributes

* realm

## Method specification

### save(_ object: T, completion: @escaping (_ : Bool) -> () )
This function saves the object using realm

### saveAutoincrement<T>(_ object: T, completion: @escaping (Bool) -> ()) where T:Object, T:Transferrable, T:Autoincrement

In order to call this function, you need your object to extend:
* Object
* Transferrable
* Autoincrement

Using this method, your object id will auto-increment (using the max saved id in db)

### saveAll(_ objects: [T], completion: @escaping (_ : Int) -> () )

This function calls the save() method for every object in the parameter list.


## realm attribute explanation

If you wish to use Realm() in your project, besides the RealmDAO, you may find some problems.
In order to allow the user to have access to the same Realm the library uses, the GenericDAO contains this attribute, which allows you to make your own queries.
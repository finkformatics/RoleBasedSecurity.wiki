# Important classes

On this page we shortly explain the most important classes of our implementation. With this information one should be able to understand the rough part of our structure.

#####AbstractController:
The AbstractController is a superclass for all other controller which are made to
manage DataObjects. It contains functions to get the current user and his roles.
While it offers the ability to check the read, write and delete rights on a given
object, it is also possible to modify them. 
Furthermore the controller can set a HintMessage which can be displayed once on
the page mapped by the controller method. This provides the ability to show success
or error messages.

#####DataObjectController:
The DataObjectController extends the AbstractController and provides a way to handle
all objects which do extend the DataObject and are set up in a similar way to the
TestApp objects: Book and Author.

#####RoleController:
The RoleController is just as the UserController an admin only controller which
means the every method is protected to the isAdmin check provided by the 
AbstractController. The controller was made to make the roles manageable.

#####UserController:
The UserController is just as the RoleController an admin only controller which
means the every method is protected to the isAdmin check provided by the 
AbstractController. The controller was made to make the users manageable.

#####DataObject:
The DataObject is a superclass for all other objects which shall be used with the
approach. It creates the auto incremental primary key and to maintain the 
assoziation to roles a connection to RoleObject is set. 

#####RoleObject:

Each RoleObject connects an object with a specific role. It handles the read, write
and delete rights fo the object and makes the core of the access control approach.
Note: It is possible to assign multiple roles to a given object, therfore multiple
RoleObjects may be created for the same DataObject.

#####Role:
The Role class is the heart of the RBAC approach. It maintains all RoleObjects
assoziated with the role. This is needed to check wether the role has specific
rights to a given DataObject or not. There are also two methods provided by
Role which ensure right consistency, this means that a father role must always
have more rights the child.

#####Repositories:
All repositories used in this framework extend the Spring CrudRepository and are 
created to load the corresponding objects from the database. Spring provides a
special naming syntax for the methods to get objects by specified input.
After building and installing the application just as described in the [README.md](https://github.com/lukaswerner/RoleBasedSecurity/blob/master/README.md) file, you can access it by starting your favorite browser and type [http://localhost:8080](http://localhost:8080).

You are then faced with the starting page and by clicking on "Guest" in the upper right corner and then in the dropdown menu on "Sign in" you'll navigate to the login page, where you can see the test login credentials on the right side of the page. You'll be redirected either to the last page you wanted to visit or the home page.

The test application consists of three main views:
## Object overview
Here you can see all the objects and your rights on them in a data table. Here you can see all of them, regardless of the rights you have on them.
## Books
This is a test type of an restrictable object. Here you can create, read, update and delete (CRUD) these data objects. At creation and editing you're also able to specify rights for roles on the particular object.
## Authors
Same as "Books".

In the test application you're also able to manage users and roles, to find under "Manage"/"Users" and "Manage"/"Roles" respectively.

There are also possibilities to register a new user account and to edit the user profile settings, but these are just cosmetical features.

So feel free and try out!
Well, as this is an app originated in a research context, it isn't perfect at all. There are several points to make, when you consider this app critically.

## Don't always load data from db
In the object controllers (e.g. [de.unileipzig.bis.rbs.testApp.controllers.AuthorController](https://github.com/lukaswerner/RoleBasedSecurity/blob/master/src/main/java/de/unileipzig/bis/rbs/testApp/controllers/AuthorController.java)) we fetch the data objects to check the rights for roles on them. We could improve the performance of these request by just using the object id to get the rights.

## Improve the role hierarchy performance
Our role hierarchy is relatively simple because we made the restriction, that a child role never can have more rights on a data object then its parent role. This is ensured by traversing the tree each time, rights are assigned. The advantage is, that the "normal use" of an secured app is very performant, as we just have to directly check the rights of the questioned role. The obvious disadvantage is, that if you often assign new rights or create new data objects, each time you have to traverse the hierarchy. This can be really slow, so you could improve this mechanism for example by caching the tree structure.

## More test cases
There should be more test cases and in general more tests. We hadn't the time to focus on that, but if you are using this code in a productive environment, you should implement more tests.

## New types are not that simple
The inheritance strategy of the data objects isn't realized perfectly. If you want to add new types (such as Author and Book) and already have records to insert, you'll have to transform the ids, because all data objects (regardless of the table, which they're stored in) share them. So you cannot have an author with id 1 and a book with id 1. We thought about improving this strategy by associating the child data objects (author/book) not by the id only, but by a local (table specific) id and the table name. This would improve the efforts at extending this app.


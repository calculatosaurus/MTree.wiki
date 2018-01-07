# What is an M-Tree
An M-Tree (or Metric Tree) is a data structure designed to facilitate similarity searches within a given data set. Its design is intended to greatly reduce the number of comparisons between objects when performing these searches. When dealing with incredibly large data sets, checking if an item is similar to every other item in the set becomes a really expensive operation. The M-Tree makes it so that not every item is looked at when doing searches.

The idea of a "similarity search" sounds very abstract. A simple example of where an M-Tree would be useful is looking for restaurants close to a given location. The M-Tree would contain all the restaurants in question along with their location, and the user would perform a search on the tree providing their location. The search results would be all the restaurants that have a "similar" location to the one provided, "similar" being defined as how far away it is.

### Defining a Metric
The example above uses distance as a metric, and this is probably the most obvious example of a metric. This distance can be the distance between two points on a plane (Pythagorean Theorem) or the distance between two locations on the earth (Haversine formula). But the metric doesn't need to be distance. From what I've seen, it is commonly used in media retrieval within databases, allowing for the database to easily retrieve media "similar" to a another piece of media provided by a user.

Any distance metric `d()` can be defined, so long as it satisfies the following:
1. `d(x, y) > 0` whenever x and y are different. Also called "positivity". If `x = y`, then it must be that `d(x, y) = 0` since they are the same.
2. `d(x, y) = d(y, x)`. Also called "symmetry". This sounds silly, but it can really screw stuff up if your metric doesn't have symmetry.
3. `d(x, y) + d(y, x) >= d(x, z)`. This is the "Triangle Inequality" and is the most important property that the metric must adhere to, since it is fundamental to how the M-Tree functions. If you don't know what the Triangle Inequality is, then you should spend some time researching it before defining your own metric.

To save you some trouble, the example distance metrics mentioned here (Pythagorean Theorem and Haversine formula) posses these three properties. They're safe to use.

# Using the M-Tree
Once you've created instance of an M-Tree (as shown below), there are only 3 things you can do with it:
1. Add new items.
2. Perform range searches (get all items with a given distance to your item).
3. Perform k-nearest neighbor searches (get the k items closest to your item).

Right now there is no functionality for removing items from the M-Tree. The original paper that this implementation is based on didn't provide an algorithm for removing items. I've tinkered around with creating a `Remove()` method, but I haven't been able to give it the amount of time and effort that it requires.

### Creating a new M-Tree
There are two constructors available for creating a new instance of an M-Tree.

`MTree<T> tree = new MTree<T>(Func<T, T, double> distanceMetric);`

The single parameter in the constructor is the distance metric that the tree is to use. It can be passed in as a lambda.

`MTree<T> tree = new MTree<T>(Func<T, T, double> distanceMetric, int maxNodeSize);`

This constructor adds a parameter for how large the internal nodes within the M-Tree are allowed to get before splitting. Changing this value can have varying impact on the performance of the M-Tree as the size of your data set increases. The impact can be seen in both adding elements to the tree and searching the tree, but the impact can vary depending on your metric. If you don't provide this parameter, then the tree will have a maxNodeSize of 25. 25 has shown to provide the best trade-off in terms of adding and searching with data sets of ~5,000,000.

The test solution in this repo has a class of "performance tests" (there's no way to fail them) that let you tinker with finding the best maxNodeSize for your situation. It will write to the standard output how long it takes (in clock ticks) to perform adding and searching of elements.


I have also provided two sample classes that can be easily used with the M-Tree.

`CartesianPoint`: represents an (x,y) point on a flat plane. It has a static Func `PythagoreanTheorem `that defines the distance between two points. You can use it with the M-Tree like this:

`MTree<CartesianPoint> tree = new MTree<CartesianPoint>(CartesianPoint.PythagoreanTheorem);`


`GeographicPoint`: represents a point on the earth using Latitude and Longitude. Has a static Func `HaversineFormula`that defines the distance between two locations on the earth. You can use it with the M-Tree like this:

`MTree<GeographicPoint> tree = new MTree<GeographicPoint>(GeographicPoint.HaversineFormula);`

### Adding Items to the M-Tree
`tree.Add(T item);`

It doesn't get any easier than that.

### Performing Range Searches
A range search is when you want all elements within a given distance to your item. You give the item your item and the distance from your item you want to search:
`var nearbyItems = tree.RangeSearch(T item, double range);`

The method returns a `List<T>` containing all the items in your tree that are within the given range of the item provided. Continuing with the example of looking for nearby restaurants, you would provide the tree your location and how far away you're willing to drive. And the tree would give you back a list of all the restaurants that satisfy your request.

**NOTE:** The list is not ordered. The items are returned in the order that they were found by the tree.

### Performing K-Nearest Neighbor Searches
A k-nearest neighbor search is when you want the k items closest to your item, regardless of how far away they are. As long as there are at least k items in the tree, then you will always get k items back.
`var nearbyItems = tree.KNearestNeighborSearch(T item, int k);`

The method returns a `PriorityQueue<T>` containing the k items closest to the item provided, ordered from closest to farthest. C# does not have an implementation of a PriorityQueue, so I created one specifically for use in the M-Tree. See below for how the PriorityQueue works.

# The Priority Queue
The `PriorityQueue<T>` used in the M-Tree is one I made specifically for use here. It's internals use a linked list structure. It has most of your typical priority queue functionality with a few added features that are only really useful to the M-Tree. This priority queue implementation is not intended to be used in other contexts, so you probably shouldn't try. You won't be happy.

Below are the primary ways for you to use this priority queue when the M-Tree gives you one after a k-nearest neighbor search.
### Dequeue()
Returns a `KeyValuePair<double, T>` for the item at the top of the queue. When `Dequeue()` is called, the item at the top of the queue is removed from the queue and returned to the user. The `Key` is the distance of the returned item from the item provided in the search. The `Value` is the returned item.

If you ever get a negative distance (i.e. - the key is negative) then your distance metric is bad. You should never get a negative distance.
### HasNext
A bool indicating if there is another item in the queue. Will return false when the queue is empty.
### IsEmpty
A bool telling you if the queue is empty.
### First()
Returns a `KeyValuePair<double, T>` of the item at the top (or front) of the queue, _but does not remove it from the queue_. The same item will be returned if you call `Dequeue()` after calling `First()`.
### Last()
Returns a `KeyValuePair<double, T>` of the item at the bottom (or back) of the queue, _but does not remove it from the queue_.
### ToList()
Returns a `List<T>` of the items contained in the queue, while still preserving the queue. Meaning, calling `ToList()` will not remove any items from the queue. The items returned in the list are in the same order as in the queue. The list is of the items themselves, not the KeyValuePairs that you would get if you were to call `Dequeue()`, `First()`, or `Last()`.

# Development Status
For all intents and purposes, this implementation is M-Tree is done. There isn't any active development going on other than minor formatting changes made here and there.
Feel free to contact me with questions.
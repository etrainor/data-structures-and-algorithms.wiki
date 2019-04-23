# Insertion Sort
Resources - [Insertion Sort](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/InsertionSort)

Insertion sort is one of the three common “simple sorts”. The following are generally referred to as simple sorts:

* Bubble Sort
* Selection Sort
* Insertion Sort.

All the simple sorts are brute force algorithm and have worst-case quadratic time complexity. It starts at the left most element in the array and moves right, sorting everything behind the initial pointer as it moves through the array.

Insertion is what we call “stable”. A stable sort means that it will keep the original relative order of the input set. A stable sort guarantees that the relative ordering for equivalent values be maintained, while an unstable sort makes no such promises. Both bubble and insertion sort are stable, while selection sort is not.

Insertion sort can also be done in place, giving us an O(1) space.

An advantage to insertion sort is if you are incrementally building a list, you can do it as items are received. Insertion sort is really only beneficial on small lists. The threshold for this is approximately 50 items.

Resources - [Why Tailor's use insertion sort](http://computationaltales.blogspot.com/2011/04/why-tailors-use-insertion-sort.html)


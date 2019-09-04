Welcome to the demo_visitor_20190904 wiki!

This is a simple visitor pattern demo.
It is built on the top of a [composite design-patterns](https://refactoring.guru/design-patterns/composite).
The file system items are based on the composite pattern, while the features of the file system are implemented as a visitor class.

**CountingVisitor** is recusively count the subtree and print out the counted item types: 
dirCount, and fileCount

**SummingVisitor** is recursively sums the size of items
  
The result printout of the main function is: 

`Composite filesystem : `

`root`

`---- dir1`

`---- ---- dir2`

`---- ---- sf1`

`---- ---- sf2`

`---- rf1`

`---- rf2`


`CountV: dirCount: 3 fileCount: 4`

`SummiV: allFileSize: 12`


`Process finished with exit code 0`

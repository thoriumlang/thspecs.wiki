Every [Class](Class) and [Type](Type) belongs to a namespace. 

The namespace is fully defined by the physical location on disk, i.e. the path of the file defining it, from the root namespace. This means that unlike Java, we don't have a `package`-like keyword to set the namespace of a type or class.

The root namespace folder is defined as the first folder containing an (empty) file named `.throot`, starting in the file's folder, going up the folder tree. This namespace's name is `root` but it's never used in practice.


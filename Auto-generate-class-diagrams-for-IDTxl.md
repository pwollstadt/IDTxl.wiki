IDTxl's [`dev`](https://github.com/pwollstadt/IDTxl/tree/master/dev) folder contains [UML class diagrams](https://github.com/pwollstadt/IDTxl/blob/master/dev/classes_idtxl.png) that are automatically generated from the source code using [pyreverse](https://www.logilab.org/blogentry/6883) (part of the [pylint](https://www.logilab.org/project/pylint) package).

By default, pyreverse creates two diagrams, `packages_[packagename].*` and
`classes_[packagename].*`:

```
$ pyreverse -o svg -p idtxl [path2idtxl]/IDTxl/idtxl
[...]
creating diagram packages_idtxl.png
creating diagram classes_idtxl.png
```

- -o sets the output format
- -p [name] defines the target package

Call
```
pyreverse -f ALL -o svg -p idtxl [path2idtxl]/IDTxl/idtxl
```
to also include private methods and attributes. Other options are

```
-a N, -A    depth of research for ancestors
-s N, -S    depth of research for associated classes
-A, -S      all ancestors, resp. all associated
-m[yn]      add or remove the module name
-f MOD      filter the attributes : PUB_ONLY/SPECIAL/OTHER/ALL
-k          show only the classes (no attributes and methods)
-b          show 'builtin' objects
-c <class>  create  a  class  diagram  with  all classes related to
	    <class>  [current: none] the class must be in the  file
	    <modules>.  By default, this will include all ancestors
	    and associated classes of <class>  and  include  module
	    names (i.e. '-ASmy' ).
```

For all full list of settings, see the [documentation](https://docs.oracle.com/cd/E36784_01/html/E36870/pyreverse-1.html)


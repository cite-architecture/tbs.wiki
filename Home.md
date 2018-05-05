Design goals for `tbs` library:

-  implement and test a `Tbs` class representing a single text-bearing surface
-  implement and test a `TbsCollection`class represenitng  an ordered sequence of `Tbs` objects.  This class needs:
    - a (scala) Vector of  `Tbs` objects
    - CITE Collection metadata about the collection
-  construct a `TbsCollection` from a `CiteCollection` implementing the `tbs` data model
-  serialize a `CiteCollection` implementing the `tbs` data model as IIIF


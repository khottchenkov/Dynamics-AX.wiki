Some forms uses UnitOfWork for their data source processing, especially for Inner and Outer joined data sources.

The UnitOfWork is not(?) reachable from code, so to make data sources work fine, there should be some correct setup done.

The inner/outer joined data source should have a Relation of type ForeignKey to its parent data source. Then Unit of work will do its job automatically.

In additional to the ForeignKey releation on table, read the following articles about the data source properties and event sequence.

In case of UnitOfWork, the form data source method Write() is not triggered, but Writing() + Written() are.

Event sequence for UnitOfWork data sources: http://msdn.microsoft.com/en-us/library/aa628445.aspx

In case of UnitOfWork some additional data source properties are relevant to play with, like OptionalRecordMode.

Data source properties related to inner/outer joins and UnitOfWork: http://msdn.microsoft.com/en-us/library/jj129662.aspx
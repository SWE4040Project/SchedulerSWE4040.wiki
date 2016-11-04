Note: everything here may change, a lot of it will

* Database columns are defined by [Java.sql](https://docs.oracle.com/javase/7/docs/api/java/sql/package-summary.html).(Time, Timestamp, Date).
* In general we will convert these to their equivalents in the [Java.time](http://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html) package in our objects and won't have to deal with the sql types.
* [Here](http://stackoverflow.com/questions/22470150/how-to-get-a-java-time-object-from-a-java-sql-timestamp-without-a-jdbc-4-2-drive) is a brief explanation about converting back and forth.
###Some notes on using SQLite:

* For the most part, it can be used as a drop-in replacement for MySQL in environments where a DB store is not required to be a separate server.
* Yii2 supports it along with a handful of other DB technologies. Most classes [abstract away the quirks](http://www.yiiframework.com/doc-2.0/yii-db-schema.html) of various SQL dialects, so much of your code will remain unchanged if you change databases.
* The latest stable version has support for the following features:
 * [Indexing](https://www.sqlite.org/lang_createindex.html)
 * [Foreign Keys](https://www.sqlite.org/foreignkeys.html)

For additional information on SQLite features and syntax, [browse their website](https://www.sqlite.org/docs.html), which incidentally is running SQLite in their technology stack.

* [return to home](../wiki)
* [return to tutorial](http://vybeauregard.github.io/Yii2-Cupcakes)

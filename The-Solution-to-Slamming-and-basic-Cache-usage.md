No Slam Cache Package is a solution to Cache Slamming Problem, providing process synchronisation using PECL Synch package (SyncReaderWriter Class: http://php.net/manual/en/class.syncreaderwriter.php), and many readers one writer at once synchronisation model.

Using No Slam Cache requires different than usual approach to creating the resource, NOT like this:

`if (!resurce in cache) {`

`1. create resource`

`2. put in cache`

`}`

It must be done like this:

`$cache = new CacheMethodObject();`

`$cache->get($group, $key, $lifetimeInSeconds, $createCallback);`

Where **$group** is a cache group - think of it like name of SQL table, and **$key** is a cache key, think of it like unique ID of row in the table. Pair $group and $key must be unique, but $key value can be repeated in different groups.

**$lifetimeInSeconds** - self explanatory

**$createCallback** - it's no arguments callback function which will create the resource, but only, if resource is expired or not exist in the cache. 

It will be done with synchronisation, **that is: only one process will write to the cache while others will wait and then get freshly created resource, instead of slamming the cache**.

Real example with cache method file:

`$group = 'products';`

`$key = 150;`

`$lifetimeInSeconds = 30;`


`$createCallback = function() use($group, $key) { return 'I was created at '.date('Y-m-d H:i:s').' for group '.$group.' and key '.$key; }`

`$dir = __DIR__.'/inopx_cache';`

`if (!file_exists($dir)) {`

  `mkdir($dir, 0775);`

`}`
  
`$cache = new \inopx\cache\CacheMethodFile($dir);`
  
`echo 'Cached value = '.$cache->get($group, $key, $lifetimeInSeconds, $createCallback);`


When using any kind of process synchronisation, a Deadlock problem may occur.

It happens when:
1. process nr 1 acquire lock A
1. then process nr 2 acquire lock B
1. then process nr 1 is trying to acquire lock B while process nr 2 is trying to acquire lock A

This leads to never-ending or lock timeout error situation called Deadlock.

If you need more detailed explanation, search the web, for example: https://en.wikipedia.org/wiki/Deadlock

The best solution to avoid deadlocks is to never use nested locks, that is: when you acquire first lock, do not acquire any other locks until you unlock the first lock. This is smart usage of locking and guarantees no deadlocks.

Regarding No Slam Cache, it means you should never do any synchronisation inside callback function creating the resource, especially using the cache with synchronisation.

Callback like this is WRONG:

`$createCallback = function() use($group, $key) `

`{ `

  `$value = 'My Value';`

  `$cache = new \inopx\cache\CacheMethodFile('inopx_cache');`

  `$value2 = $cache->get('mygroup',123,30, function() { return uniqid(''); });`

  `return $value . ' ' . $value2;`

`}`

..because if it's used with cache, it will create nested lock, and if other process is locking in reversed order, there is possibility of deadlock.
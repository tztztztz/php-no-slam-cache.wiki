Cache slamming is a big issue, people often doesn't know about. It makes most of the existing caching systems pretty ineffective.

This problem occurs in any type of cache storage whether is in files, memcached, database or anything else, because problem lies in lack of process synchronisation.

Here is example:

Let's say we have very resource consuming work, that we want to cache. Let's say it involves several DB calls, and overally it takes few seconds to complete, which is very long on busy sytems.

Now, on busy system, where can be few or more requests per sec. demanding such resource, here is what happens when resource is not cached, or expired:

1. First process fails to extract cached resource, so it begins to create it, which will take few seconds and a lot of server power (processor/memory/io).

1. In the meantime, when first process is creating the resource and consuming server resources, other precesses are trying to read cache, fails, and doing the same work what process nr 1 is doing.

1. Performance downspike happens, everything is slowed down, and it continues to the moment when last of the processes will put the resource in the cache.

This is called cache slamming and it's wrong!

There should be only one process creating the resource while other should wait and sleep until process nr 1 will finish and put resource in cache, after that rest of the waiting processes should be woken up and extract resource from cache.

- Share nothing
- Multi process

# [Redis Functions](https://redis.io/docs/interact/programmability/functions-intro/)
Redis Functions is an API for managing code to be executed on the server. (Stored Procedure)
- supersedes the use of [EVAL](https://redis.io/docs/manual/programmability/eval-intro) in prior versions of Redis.
- available in Redis 7
- The core use case is executing part of your application logic inside Redis, efficiently and atomically.


## Limit
- 在单台机器上运行集群，只是为了能够使用超过1个core。

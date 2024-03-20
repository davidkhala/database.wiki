- Share nothing
- Multi process

# [Redis Functions](https://redis.io/docs/interact/programmability/functions-intro/)
Redis Functions is an API for managing code to be executed on the server. (Stored Procedure)
- supersedes the use of [EVAL](https://redis.io/docs/manual/programmability/eval-intro) in prior versions of Redis.
- available in Redis 7
- The core use case is executing part of your application logic inside Redis, efficiently and atomically.
- Every function belongs to a single library. The library's contents are immutable, and selective updates of its functions aren't allowed. Instead, libraries are updated as a whole with all of their functions together in one operation. This allows calling functions from other functions within the same library, or sharing code between functions by using a common code in library-intermnal methods, that can also take language native arguments.

## Limit
- 在单台机器上运行集群，只是为了能够使用超过1个core。
### what's wrong with Eval Scripts?
- Using [EVAL](https://redis.io/commands/eval) requires that the application sends the entire script for execution every time
- The underlying assumption is that scripts are a part of the application and not maintained by the Redis server.

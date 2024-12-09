When each log appears?
* `beginning MaxStartups throttling ...`: when first connection is throttled (i.e. first time `should_drop_connection` returns true.

* `exited MaxStartups throttling ...`: when in throttling mode (i.e. `last_drop != 0`) and a connection is not dropped. This doesn't mean number of startups fell below `options.max_startups_begin`, since when in the `max_startups_begin .. max_startups` range, the connections also drop randomly.

* Client receives `Exceeded MaxStartups\r\n`


- Uses `startup_pipes` array to track unauthenticated connections
- Integrates with source IP limiting (srclimit) functionality

We don't hit the following limit, but anyway:
```c
#define	MAX_LISTEN_SOCKS	16
if (num_listen_socks >= MAX_LISTEN_SOCKS)
	fatal("Too many listen sockets. "
		"Enlarge MAX_LISTEN_SOCKS");
```
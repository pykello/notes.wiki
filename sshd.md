### Versions
* Ubuntu 22.04: OpenSSH_8.9p1 Ubuntu-3ubuntu0.10, OpenSSL 3.0.2 15 Mar 2022
* Ubuntu 24.04: OpenSSH_9.6p1 Ubuntu-3ubuntu13.5, OpenSSL 3.0.13 30 Jan 2024

### When each log appears?
* `beginning MaxStartups throttling ...`: when first connection is throttled (i.e. first time `should_drop_connection` returns true.

* `exited MaxStartups throttling ...`: when in throttling mode (i.e. `last_drop != 0`) and a connection is not dropped. This doesn't mean number of startups fell below `options.max_startups_begin`, since when in the `max_startups_begin .. max_startups` range, the connections also drop randomly.

* Client receives `Exceeded MaxStartups\r\n`

### Other notes

- Uses `startup_pipes` array to track unauthenticated connections
- Integrates with source IP limiting (srclimit) functionality

We don't hit the following limit, but anyway:
```c
#define	MAX_LISTEN_SOCKS	16
if (num_listen_socks >= MAX_LISTEN_SOCKS)
	fatal("Too many listen sockets. "
		"Enlarge MAX_LISTEN_SOCKS");
```
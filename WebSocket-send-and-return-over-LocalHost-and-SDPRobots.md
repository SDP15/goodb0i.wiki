Times for sending 10,000 WebSocket Text frames to the server /ping socket, and back to test script. Tests were run over localhost as well as through SDPRobots.

| Message size (chars) | LocalHost (ms)| SDPRobots (ms)  |
| ------------- |:-------------:| -----:|
| 1 | 4664 | 4333 |
| 10 | 2557 | 2439 |
| 20 | 2001 | 2110 |
| 30 | 2182 | 2065  |
| 40 | 1891 | 1996 |
| 50 | 1875 | 1905 |
| 100 | 2043 | 2009 |
| 200 | 1972 | 2107 |
| 500 | 1972 | 1976  |
| 1000 | 2078 | 2301 |
| 5000 | 3854 | 3897 |
| 10000 | 4254 | 4305 |


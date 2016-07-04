A small benchmark on a local machine where it serves both as server and client.

### Machine:
```
➜  ~ cat /proc/cpuinfo | grep model
model		: 61
model name	: Intel(R) Core(TM) i7-5600U CPU @ 2.60GHz
model		: 61
model name	: Intel(R) Core(TM) i7-5600U CPU @ 2.60GHz
model		: 61
model name	: Intel(R) Core(TM) i7-5600U CPU @ 2.60GHz
model		: 61
model name	: Intel(R) Core(TM) i7-5600U CPU @ 2.60GHz
```

### Netty Raw (epoll):
```
➜  wrk git:(master) ✗ ./wrk -d5 -c256 -t4 --script scripts/pipeline.lua http://0.0.0.0:8080/
Running 5s test @ http://0.0.0.0:8080/
  4 threads and 256 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     3.36ms    4.16ms  60.26ms   87.70%
    Req/Sec   112.26k    21.03k  351.42k    90.00%
  2242608 requests in 5.09s, 213.87MB read
Requests/sec: 440826.36
Transfer/sec:     42.04MB
```

### Netty Raw (NIO):
```
➜  wrk git:(master) ✗ ./wrk -d5 -c256 -t4 --script scripts/pipeline.lua http://0.0.0.0:8080/
Running 5s test @ http://0.0.0.0:8080/
  4 threads and 256 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     4.07ms    4.82ms  59.54ms   86.65%
    Req/Sec   101.34k    14.66k  204.39k    72.50%
  2022885 requests in 5.05s, 192.92MB read
Requests/sec: 400487.86
Transfer/sec:     38.19MB
```

### Rapidoid:
```
➜  wrk git:(master) ✗ ./wrk -d5 -c256 -t4 --script scripts/pipeline.lua http://0.0.0.0:8888/
Running 5s test @ http://0.0.0.0:8888/hi
  4 threads and 256 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.22ms    2.26ms  40.87ms   91.99%
    Req/Sec    91.33k     7.18k  137.85k    85.50%
  1818615 requests in 5.01s, 97.12MB read
  Non-2xx or 3xx responses: 1818615
Requests/sec: 362691.29
Transfer/sec:     19.37MB
```

### APOLLO: https://spotify.github.io/apollo/
```
➜  wrk git:(master) ✗ ./wrk -d5 -c256 -t4 --script scripts/pipeline.lua http://0.0.0.0:8888/
Running 5s test @ http://0.0.0.0:8080/
  4 threads and 256 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     8.36ms    9.95ms 192.49ms   89.64%
    Req/Sec    34.29k    11.76k   75.26k    69.23%
  684196 requests in 5.09s, 77.65MB read
Requests/sec: 134313.25
Transfer/sec:     15.24MB
```

### Lucy:
```
➜  wrk git:(master) ✗ ./wrk -d5 -c256 -t4 --script scripts/pipeline.lua http://0.0.0.0:8080/
Running 5s test @ http://0.0.0.0:8080/
  4 threads and 256 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     4.93ms    5.78ms 206.46ms   89.05%
    Req/Sec    56.95k    15.03k   89.67k    79.50%
  1137309 requests in 5.03s, 107.38MB read
Requests/sec: 226321.41
Transfer/sec:     21.37MB
```

All test were a plain "Hello World" tests.
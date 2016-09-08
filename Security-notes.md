# Detect process generating ICMP traffic
    netstat -apnw 
  # ICMP traffic shows up as raw. Find out the pid of interest.

Then, use ps -ef to grep the full details of pid

# Find subdirectories - 
    [root@psj admin]# ls -F |grep -E "/.*"

# Count occurrences per minute in a log file
    grep <something> logfile | cut -c2-18 | uniq -c

you can use another command - pv 

Pipe Viewer(pv) prints stats about the data passing through it, and can run anywhere in your pipeline, since it pipes stdin directly over to stdout. For example:

    tail -f /var/log/nginx/access.log | pv --line-mode --rate > /dev/null

The pv command prints to stderr the current number of lines per second (the default is bytes per second), which, for this particular data source (Nginx's default log file), equates to incoming web requests per second. Since we are only interested in counts, stdout is piped into /dev/null. There are also options like:

    -b (total number of lines),
    --average-rate (average rate since starting), and
    --timer (tracks how long the pipe has been going).

If you don't say --line-mode, it'll count bytes, which is probably not what you want for server logs, but could be handy elsewhere.

Another example: 
    tail -f access.log | pv -l -i10 -r >/dev/null

    Realtime lines per second in a log file
    Displays the realtime line output rate of a logfile.
    -l tels pv to count lines
    -i to refresh every 10 seconds
Yet another option is to make use of package like logtop

# Linux performance analysis in 60s
Make use of the following linux tools: 
    * uptime
    * dmesg|tail
    * vmstat 1
    * mpstat -P ALL 1
    * pidstat 1
    * iostat -xz 1
    * free -m
    * sar -n DEV 1
    * sar -n TCP,ETCP 1

Basically, above commands check for:
    if the load appeared steady
    No unusual system errors (dmesg)
    Heavy user-mode CPU time, evenly distributed at over 90% on all CPUs, and still some idle
    Main memory availability looked fine
    Network throughput looked low, and unlikely to be near any limits
    TCP retransmits were zero
    There was a rate of active connections

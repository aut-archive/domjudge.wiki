During 16th Amirkabir ICPC Contest we had the worst OPS mistakes ever in `domjudge` history!
At this page i tried to list some experiences from Friday.
 
# Dockerized environment
Not a mistake by itself, we partially used docker in earlier contests without any problems. docker allowed us to quickly change hosts and renew instances without any time-costing server setups! But there are two mistakes:

## CGROUP [Fixed]
CGROUP Should be enabled and it was not available in any of our fresh ubuntu VMs. As time limit we forced to switch completely to cloud for our `judgehost` (this caused the main problem that will be discussed later)

## CPU Affinity [Will be fixed soon]
Current dockerized environment had one big mistake, docker won't handle cpu affinity as `judgehost` is directly managing cgroups from docker inside. so without explicitly running judgehost with appreciate flags, we simply lose multi-core powers and we did. 

# Worker API Architecture
> The way domjudge workers work is pulling method, which is judge host are configured to periodically request `domserver API` for new submissions, then they receive the bundle and claim them self as judgehost.(the problem is claimed will no anymore assigned by API to any other judgehost)

Here was our network architecture:

`[ Judge Hosts Powered By Fast Cloud ] <---> Internet <---> Amirkabir ISP <---> Proxy Endpoint <---> [ API Server ]`

## The bad part, requests one-by-one!

If you look at `judgedaemon` log, it seems something look like this:
```
judgedaemon[495]: Testcase 60 done, result: correct
judgedaemon[495]: API request GET testcases
judgedaemon[495]: Running testcase 61...
judgedaemon[495]: API request GET config
judgedaemon[495]: API request POST judging_runs
judgedaemon[495]: Testcase 61 done, result: correct
judgedaemon[495]: API request GET testcases
judgedaemon[495]: Running testcase 62...
```

Yes it is true! Daemon requests test cases one-by-one and then submits each result back to api then next test! This operation on such unreliable and slow network is more than dangerous.
What if network fails on any single `testcase` or worst on first claim request ? the scrip fails and as problem is already assigned to judgehost it will be never proceeded again and will kept in `queue` forever!   
The is by-design mistake of judge host and as a result *JUDGE HOSTS SHOULD BE ALWAYS STAY IN SAME NETWORK WITH DOMSERVER* and *NEVER RESTART OR STOPPED OR INTERRUPTED* .

## Auto re<sup>n</sup>judges
We tried to remove judgehosts and replace them with local one. but you NEVER DO THIS!   
If judge host removed, domjudge tries to keep db consistency (really??) and sets are judgings with external key to judgehost hostname to `NULL`, this is ok itself, but then every judging with NULL hostName will be added to queue again. **This was the point our contest actually broke**.   
*But why no one else didn't already reported that problem?*
The way docker allocates new containers (and this is how every cloud works) randomly assigning them new HostName.
This makes lots of inconsistency with domjudge as it assumes those hosts are configured by hand, always have fixed hostname and will be kept until end of contest.   
**Solution** Simply assigning (same?) hostnames to judgehost containers
 
# No printer!
This was not actually an issue, but a fully working built-in solution and configuration is really needed an (we was already solved this in [daavar](https://github.com/daavar/daavar-legacy) so we will be keep working on backporting this feature to original domjudge) 


 





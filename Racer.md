## Output
```
JavaPathfinder core system v8.0 (rev 57c4cae2e4f26d7a933b84060979e92f8d3fb30d) - (C) 2005-2014 United States Government. All rights reserved.


====================================================== system under test
Racer.main()

====================================================== search started: 6/21/21 3:18 AM
10
10

====================================================== error 1
gov.nasa.jpf.listener.PreciseRaceDetector
race for field Racer@15f.d
  main at Racer.main(Racer.java:35)
                "int c = 420 / racer.d;               // (4)"  READ:  getfield Racer.d
  Thread-1 at Racer.run(Racer.java:26)
                "d = 0;                               // (2)"  WRITE: putfield Racer.d


====================================================== snapshot #1
thread java.lang.Thread:{id:0,name:main,status:RUNNING,priority:5,isDaemon:false,lockCount:0,suspendCount:0}
  call stack:
        at Racer.main(Racer.java:35)

thread java.lang.Thread:{id:1,name:Thread-1,status:RUNNING,priority:5,isDaemon:false,lockCount:0,suspendCount:0}
  call stack:
        at Racer.run(Racer.java:26)


====================================================== results
error #1: gov.nasa.jpf.listener.PreciseRaceDetector "race for field Racer@15f.d   main at Racer.main(Ra..."

====================================================== statistics
elapsed time:       00:00:00
states:             new=9,visited=1,backtracked=4,end=2
search:             maxDepth=6,constraints=0
choice generators:  thread=8 (signal=0,lock=1,sharedRef=2,threadApi=3,reschedule=2), data=0
heap:               new=366,released=33,maxLive=361,gcCycles=7
instructions:       3435
max memory:         245MB
loaded code:        classes=63,methods=1483

====================================================== search finished: 6/21/21 3:18 AM

```
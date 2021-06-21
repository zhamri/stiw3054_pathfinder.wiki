## Output

```
JavaPathfinder core system v8.0 (rev 57c4cae2e4f26d7a933b84060979e92f8d3fb30d) - (C) 2005-2014 United States Government. All rights reserved.


====================================================== system under test
UncaughtException.main()

====================================================== search started: 6/21/21 11:23 AM

====================================================== error 1
gov.nasa.jpf.vm.NoUncaughtExceptionsProperty
java.lang.ArithmeticException: division by zero
        at UncaughtException.main(UncaughtException.java:3)


====================================================== snapshot #1
thread java.lang.Thread:{id:0,name:main,status:RUNNING,priority:5,isDaemon:false,lockCount:0,suspendCount:0}
  call stack:
        at UncaughtException.main(UncaughtException.java:3)


====================================================== results
error #1: gov.nasa.jpf.vm.NoUncaughtExceptionsProperty "java.lang.ArithmeticException: division by zero  a..."

====================================================== statistics
elapsed time:       00:00:00
states:             new=1,visited=0,backtracked=0,end=0
search:             maxDepth=1,constraints=0
choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
heap:               new=366,released=0,maxLive=0,gcCycles=0
instructions:       3171
max memory:         245MB
loaded code:        classes=65,methods=1360

====================================================== search finished: 6/21/21 11:23 AM
```
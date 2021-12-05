*Soon to be replaced by TaskScheduler.java*

# Synchronous & Asynchronous Task Building
---

`Synchronized w/ options`
---
```JAVA
Synchronous task = Schedule.sync(() -> {
    // your code here
});

task.cancelAfter(Player); // Cancel after a specified player leaves the server
task.cancelAfter(TaskCancellation -> {}); // Provide custom cancellation
task.cancelAfter(boolean); // Cancel after a boolean
task.cancelAfter(int); // Cancel after a specified amount of times ran.
task.cancelAbsence(Map<?, ?>, Object); // Cancel after the absence of an object from a map.
task.cancelEmpty(); // Cancel after an empty server.
task.debug(); // Print useful exception/console information for task cancellations/issues
task.applyAfter(() -> {
    // your code here
}); // Run some code directly after the initial code is ran from the task.
task.run(); // Run the task on the very next tick
task.wait(int); // Run the task after an allotted amount of time
task.waitReal(int); // Run the task after an allotted amount of time in REAL time 
task.repeat(int, int); // Repeat the task within an allotted time period.
task.reapeatReal(int, int); // Repeat the task within an allotted time period in REAL time.

```
---

`Asynchronized w/ options`
---
```JAVA
Asynchronous task = Schedule.async(() -> {
    // your code here
});

task.cancelAfter(Player); // Cancel after a specified player leaves the server
task.cancelAfter(TaskCancellation -> {}); // Provide custom cancellation
task.cancelAfter(boolean); // Cancel after a boolean
task.cancelAfter(int); // Cancel after a specified amount of times ran.
task.cancelAbsence(Map<?, ?>, Object); // Cancel after the absence of an object from a map.
task.cancelEmpty(); // Cancel after an empty server.
task.debug(); // Print useful exception/console information for task cancellations/issues
task.applyAfter(() -> {
    // your code here
}); // Run some code directly after the initial code is ran from the task.
task.run(); // Run the task on the very next tick
task.wait(int); // Run the task after an allotted amount of time
task.repeat(int, int); // Repeat the task within an allotted time period.

```
---
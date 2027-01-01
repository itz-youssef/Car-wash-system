# Car Wash | Java Concurrency Simulator

An operating-systems coursework simulation of cars arriving at a station with bounded waiting capacity and concurrent service pumps. It demonstrates coordination of independent threads.

## What it implements

- Producer–consumer model: car threads join a bounded queue, pump threads serve waiting cars.
- Custom semaphore synchronization with wait/notify; separate permits for empty/full slots and resource access.
- Display queue and service activity; configurable station inputs.
- Poison-pill shutdown to allow worker threads to finish.

## Source layout

- [`ServiceStation2.java`](ServiceStation2.java) — Semaphore, queue, car/pump threads, and simulation entry point.
- [`Car.java`](Car.java) — Separate earlier thread example; not needed for the main build.

## Getting started

With a JDK installed, run from the repository root:

```bash
javac ServiceStation2.java
java ServiceStation2
```

## Scope and limitations

A simulation of operating-system synchronization, not a real-world station controller. Concurrency behavior should be tested under different schedules and queue capacities. Reference: *Operating System Concepts*, 9th edition.

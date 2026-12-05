# Fleet Management and Multithreaded Highway Simulator

A Java fleet manager built over three assignments for the Advanced Programming course at IIIT Delhi, October to December 2025. It ends in a multithreaded simulator that shows a race condition and its fix.

![GUI](docs/screenshots/GUI.png)

## What it does

- **Fleet model:** an abstract `Vehicle` with land, air and water subclasses (`Car`, `Truck`, `Bus`, `Airplane`, `CargoShip`), and interfaces for fuel, cargo, passengers and maintenance. Custom exceptions cover overloading, low fuel and invalid operations. Class diagram: [`docs/uml.png`](docs/uml.png).
- **Fleet manager (CLI):** add and remove vehicles, run journeys, refuel, board passengers, load cargo, perform maintenance, search and sort the fleet, and save or load it as CSV (`fleetdata.csv`).
- **Highway simulator:** each vehicle runs on its own thread and adds to a shared highway distance counter. Vehicles can be paused, resumed and refuelled one at a time or all together, from the CLI or a Swing GUI.

## The race condition

Started unsynchronised, the threads update the shared counter without a lock and lose updates. Here three vehicles have each logged a mileage of 8, but the highway total is not 24:

![Unsynchronised](docs/screenshots/unsynced.png)

Started synchronised, the counter update runs inside a `synchronized` block and the total matches the sum:

![Synchronised](docs/screenshots/synced.png)

The simulator also keeps its tasks and threads in `CopyOnWriteArrayList`s and vehicle status in a `ConcurrentHashMap`, so the GUI can read them while the simulation runs. The GUI builds its table from a snapshot taken on the Swing event thread.

## Run it

Needs Java 24 and Maven.

```bash
mvn clean package
mvn exec:java -Dexec.mainClass="fleet.SimulationGUI"   # GUI
mvn exec:java -Dexec.mainClass="Main"                  # CLI
```

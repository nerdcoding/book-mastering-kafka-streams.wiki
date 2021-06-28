=== Processor Topology

Eine Kafka Streams Applikation besteht aus einer so genannten Processor Topology. Diese ist strukturiert in einen Direct Acyclic Graph (DAG) und besteht aus drei Komponenten:

images::images/04-topology.png[]

=== Task and Stream Threads

Die Topology ist ein Template welches beschreibt, wie der Datenfluss in der Applikation aussieht. Dieses Template kann mehrfach instantiiert werden → Task

Für jede Partition einer Topic gibt es einen Task. Zur Laufzeit werden die Tasks über mehrere Threads verteilt, wobei es weniger Threads als Tasks geben kann (→ `num.strem.threads=2`).
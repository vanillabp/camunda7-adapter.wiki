# Load measurement

Once a week, the Camunda 7 adapter runs a fixed amount of work against an embedded Camunda 7 engine:
once with the adapter of the current commit and once with the newest release. The graph below shows
the ratio between the two: the median of the current commit's rounds divided by the median of the
release's rounds. A line at 1.0 means the current commit costs what the release cost, on the same
machine and in the same hour. The band shows the fastest and the slowest round of the current
commit. The dashed line is the threshold: a time which stays above it in two weeks in a row opens an
issue. A changed count of database statements opens one at once.

The graph shows factors and nothing else. It does not say how fast your application will be. The
handlers of the run do nothing, and the engine runs on an in-memory database. Do not compare it with
the graphs of the platform or of another adapter: they run on another BPMS, and two BPMS are not
comparable.

## Spring Boot

![Spring Boot](load/spring-boot.svg)

## The numbers

[One file](load/spring-boot.csv) holds every week, one row each. A row names the commit, the release
it was compared with, the runner and its cores, the Camunda 7 engine of both sides and the database.
For every number it holds the median of both sides, the ratio, and the smallest and largest round of
the current commit. A new engine version is a step in the graph, and only the row tells it apart
from a change of the adapter. The weekly run writes the file. Do not edit a row by hand. A new row
is compared with the row before it.

[`load-test/README.md`](https://github.com/vanillabp/camunda7-adapter/blob/main/load-test/README.md)
says what each number means, how to run the same work on your own machine, and what to look at when
the run turns red.

Currently we will use the [PkgBenchmark](https://github.com/JuliaCI/PkgBenchmark.jl) package to do basic benchmarking for Mimi.  The goal is to provide a straightforward way to run small performance checks to support design decisions and ensure that changes made to Mimi do not negatively affect performance in a significant way.

#### Required Infrastructure

To use these tools, use **Julia 1.0**, 

````julia
benchmarkpkg("C:\\Users\\david\\.julia\\dev\\Mimi\\benchmark\\benchmarks.jl", resultfile="run2.json")
````

````julia
export_markdown("foo.md", judge(readresults("run1.json"), readresults("run2.json")))
````
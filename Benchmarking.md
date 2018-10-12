Currently we will use the [PkgBenchmark](https://github.com/JuliaCI/PkgBenchmark.jl)

````julia
benchmarkpkg("C:\\Users\\david\\.julia\\dev\\Mimi\\benchmark\\benchmarks.jl", resultfile="run2.json")
````

````julia
export_markdown("foo.md", judge(readresults("run1.json"), readresults("run2.json")))
````
During troubleshooting it is often useful to identify key logs messages to support in diagnostics and understanding.

By default log level is set to 6 meaning log levels >= 6 will be included in output

## Level 100



## Level 6

| Name | Source | Type | Description | 
| - | - | - | - |
`Queue Stats` | `pipeline` | `stats` | Informational output regarding the number of running pipelines, and queue processing running/waiting
`Task Registered` | `queue` | `register` | Cache/Build file added to queue for flushing
`Execution time` | `runtime` | `stats` | Time taken to complete pipeline flush process
`Memory Stats` | `runtime` | `memory` | Contains last total RSS memory of the pipeline flush process
`Event Exception Running Next Error` | `input` | `next_error` | Indicates exception during event processing, and an attempt to process the event via next_error id pipeline
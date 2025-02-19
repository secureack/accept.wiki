During troubleshooting it is often useful to identify key logs messages to support in diagnostics and understanding.

By default log level is set to 6 meaning log levels >= 6 will be included in output

# Core

## Level 6

| Name | Source | Type | Description | 
| - | - | - | - |
`Queue Stats` | `pipeline` | `stats` | Informational output regarding the number of running pipelines, and queue processing running/waiting
`Task Registered` | `queue` | `register` | Cache/Build file added to queue for flushing
`Execution time` | `runtime` | `stats` | Time taken to complete pipeline flush process
`Memory Stats` | `runtime` | `memory` | Contains last total RSS memory of the pipeline flush process
`Event Exception Running Next Error` | `input` | `next_error` | Indicates exception during event processing, and an attempt to process the event via next_error id pipeline

## Level 7

| Name | Source | Type | Description | 
| - | - | - | - |
`Starting input` | `pipeline` | `start` | Starting input thread
`Worker Started` | `queue` | `start` | Flush pipeline process started
`Worker Ended` | `queue` | `end` | Flush pipeline process ended
`Cache file processed` | `cache` | `stats` | Flush pipeline cache file processed successfully

## Level 10

| Name | Source | Type | Description | 
| - | - | - | - |
`Worker Killed` | `queue` | `killed` | Flush pipeline process overran max flush duration and has been killed

## Level 25

| Name | Source | Type | Description | 
| - | - | - | - |
`Exception` | `input` | `exception` | Exception occurred during cache file rotation 
`WARNING: Config error referenced item not found` | `pipeline` | `error` | A reference id within the config does not exist as a element within the config
`Function Exception` | `function` | `exception` | Function was executed but raised and exception
`Function not found` | `function` | `exception` | No function exists with that name

## Level 50

| Name | Source | Type | Description | 
| - | - | - | - |
`Cache file does not exist` | `cache` | `exception` | Cache file requested for processing but does not exist
`Unsafe logic eval` | `logic` | `unsafe` | Eval statement detected unexpected elements and therefore was not executed

## Level 100

| Name | Source | Type | Description | 
| - | - | - | - |
`Critical Uncaught Exception` | `exception` | `exception` | Unhandled exception occurred likely causing the process to crash
`Missing property` | `` | `` | Config element is missing required property
`Plugin Not Found` | `pipeline` | `error` | Pipeline config attempted to use a plugin that is not found
`Process Stats` | `process` | `stats` | Pipeline process stats if pipeline_time is enabled in the cli augments

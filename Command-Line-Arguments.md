Accept has two modes of operation, `accept` that is responsible for input to buffer and `process` that is responsible for flushing a complete buffer. `accept` will spawn `process` processes automatically so for normally operation you can ignore command line options for `process`.

## Examples

`python3 run.py accept --log_level INFO --config config.d/beats/filebeat.yaml --pipeline beats --flush_threads 2`

`python3 rune.py process --config config.d/beats/filebeat.yam --cache 3c0cf9a6-a41f-451e-8c24-acba47576a9c.filebeat.beats.cache`

`python3 rune.py processor --config config.d/beats/filebeat.yam --id remove.fields --event "{ \"@timestamp\" : \"2024-01-04 12:15:12\", \"message\" : \"Some test message\" }"`

## Main

Global options available

### Logging
Output log level

`--log_level <INFO|WARNING|ERROR|DEBUG>`

### Cache
Sets the disk buffer cache location, defaults to working directory `cache`

`--cache_dir <path>`

### Debug
Disables frozen modules to support python debugging

`--debug`

Enable memory usage output

`--debug_memory`

## Accept

Main process that creates input pipeline, commits events to the buffer and then executes the pipeline processing once the buffer is full

### Pipeline
Name of the pipeline being started

`--pipeline <name>`

### Config
Path to the pipeline config file to load

`--config <path>`

### Buffer Flushing
Length of time in seconds to keep the flush process running, defaults to `60`

`--flush_timeout <timeout>` 

Number of flush process threads to use, defaults to `5`

`--flush_threads <threads>`

Maximum permitted flush memory allocation per thread in bytes, defaults to `1073741824`

`--flush_thread_max_memory <bytes>`

## Process

Processes a pipelines completed buffer cache processing it to output, this is part of the secondary accept stage normally started by the accept main process

### Config
Path to the pipeline config file to load

`--config <path>`

### Cache
Path to the cache file to flush

`--cache <path>`

### Pipeline Time
Optional flag to enable detailed output of each pipeline step

`--pipeline_time`

## Processor

Processor testing, allowing you to simulate what the processor by id will do to a given event

### ID
ID of the processes within the config to pass the event into

`--id <id>`

### Config
Path to the pipeline config file to load

`--config <path>`

### Event
Event to use for testing

`--event <event>`

### Event as json
Flag to enable the event provided in --event to be parsed into json before be passed into the processor

`--event_json`
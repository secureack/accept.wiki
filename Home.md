# What is Accept
Accept is a python based data ingest pipeline alternative to solutions such as FluentD

## Getting Started

[Setup Documentation](https://github.com/secureack/accept/wiki/Setup)

## Design & Architecture

Pipeline processing is split into two parts both control by the main process. The first part is responsible for managing inputs each of which run in a separate python thread and commits received data to a disk based buffer. After X time or X size the open buffer is committed to disk and a python multi-process thread is launched to process the data received through the configured pipeline which includes the processors and outputs.

![image](https://github.com/user-attachments/assets/92159ad3-e9d6-420a-a0d2-6e9297ac9996)

Accept makes effective use of Python's single threaded architecture while still being capable of maximizing the machines performance allowing for both vertical scaling to handle pipeline performance and horizontal scaling for input performance.

Although many of the processors, and outputs, require the event to be in json format accept itself does not implement any such requirement, this supports the pipeline simplicity whereby an event can be treated as any type making it easier to manipulate as it passes through the pipeline.

## Inputs, Processors, and Outputs

At a high level inputs receive or collect events, commit to buffer and then flush the buffer which results in each event being sent onto the next processor or event which in turn does the same until it reaches the end or finds a processor without a next property. 

*id can be number or text*

### Inputs

Started by the main process `accept` inputs are the starting points for data ingestion, taking raw data feeds and committing them into disk buffers. Once a buffer is full the input spawns a new `process` process that executes the pipeline processing made up of processors and outputs.

Default input config options

| Name | Deception | Default |
| - | - | - |
| id | ID of the input | None |
| name | Input name used to identify the input that created the buffer file | None |
| log_level| Input log level | Global |
| flush_interval | Time interval before an open buffer is closed and flushed | 60 |
| flush_every | Number of events before an open buffer is closed and flushed | 1000000 |
| next_error | ID of next to run in the event of an expection | None |
| next | List of IDs to process the event | None |


*When 'next_error' property is not defined any exceptions during buffer flushing will crash the flush process causing it reattempt all events next time.*

### Processors

Simply process events that are passed in and outputs the modifications to the event to the next processor or outputs

Default process config options

| Name | Deception | Default |
| - | - | - |
| id | ID of the input | None |
| log_level| Input log level | Global |
| next | List of IDs to process the event | None |

### Outputs

Final pipeline action to commit the final event value to an external output i.e. OpenSearch, MongoDB, S3

Default output config options

| Name | Deception | Default |
| - | - | - |
| id | ID of the input | None |
| log_level| Input log level | Global |
| trace | Output CLI event path to this point | False |

## Functions

Where supported usually within field properties, functions can be used to manipulate fields prior to a processing

`lower(data[event][message])`

Functions should be used only when required as they increase processing overheads when compare to standard processors

## Config

Configuration is in YAML format made up of sections being of type `input:`, `processor:`, and `output:`. Each section takes properties related to the given type being executed. In addition there are several default properties as outlined above.

There is no requirement for the config file to be in order and it is possible to reference any defined section at any point in the config.

```
<input:|processor:|output:>
  id: <id>
  type: <type>
  ...
  next: []
```

### Includes

Additional files can be included in the config using `@include <path>`

`@include config.d/beats/agent.yaml`

Includes can be placed at any indentation level within the config to enable common properties to be included in addition to complete sections of the pipeline

### Comments

Lines can be commented using '#'

`# this is a comment`

### Example

Inputs using filebeat, processes the event to normalize, and then outputs to stdout

```
input:
  id: filebeat
  name: beats
  type: beats
  bindPort: 3001
  bindAddress: 0.0.0.0
  flush_interval: 10
  flush_every: 15000
  next: ["loadJson"]

processor:
  id: loadJson
  type: loadJson
  next: ["agent"]

processor:
  id: "agent"
  type: rename
  rename: { "host.os.type" : "os", "host.os.version" : "os_version", "host.os.name" : "os_name", "host.architecture" : "os_architecture", "agent.version" : "agent_version", "agent.id" : "agent_id", "agent.type" : "agent_type", "host.ip" : "ip_list", "host.mac" : "mac_list" , "host.hostname" : "host", "log.file.path" : "log_file"}
  next: ["agent.lower"]

processor:
  id: "agent.lower"
  type: lowercase
  fields: ["host"]
  next: ["blacklist"]

processor:
  id: blacklist
  type: blacklist
  blacklist: ["log","input.*","host.*","@metadata.*","winlog.*","event.*","agent.*","system.*","message"]
  next: ["stdout"]

output:
  id: stdout
  type: stdout
  name: stdout
```

## Pipeline Event Structure and Types

Although accept does not enforce structure or types all events start life as strings loaded from the buffer line by line. Most output sources given the unstructured nature of logs are likely to require events in json format. Furthermore, most of the included plugins were designed to work with json event data and fields. It is recommended to convert your event into json as the first part of your pipeline, then manipulate and normalize the event in json format before converting the json into its final required output type normally this will be json and therefore no converting will be required.


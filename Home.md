# What is Accept
Accept is a python based data ingest pipeline alternative to solutions such as FluentD

## Design & Architecture

Pipeline processing is split into two parts both control by the main process. The first part is responsible for managing inputs each of which run in a separate python thread and commits received data to a disk based buffer. After X time or X size the open buffer is committed to disk and a python multi-process thread is launched to process the data received through the configured pipeline which includes the processors and outputs.

![image](https://github.com/user-attachments/assets/9f015179-0f21-4916-ae4b-4f993f595d6d)

Accept makes effective use of Python's single threaded architecture while still being capable of maximizing the machines performance allowing for both vertical scaling to handle pipeline performance and horizontal scaling for input performance.

# Plugins

## System

### Inputs

#### Syslog

Creates a listening socket for which to receive TCP messages

| Name | Deception | Default |
| - | - | - |
| bindAddress | Listening address | 127.0.0.1 |
| bindPort | Listening port | 3000 |
| maxActiveConnections | Maximum number of active connections | 1024 |

### Processors

### Outputs



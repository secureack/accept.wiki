# What is Accept
Accept is a python based data ingest pipeline alternative to solutions such as FluentD

## Design & Architecture

Pipeline processing is split into two parts both control by the main process. The first part is responsible for managing inputs each of which run in a separate python thread and commits received data to a disk based buffer. After X time or X size the open buffer is committed to disk and a python multi-process thread is launched to process the data received through the configured pipeline which includes the processors and outputs.

![image](https://github.com/user-attachments/assets/92159ad3-e9d6-420a-a0d2-6e9297ac9996)

Accept makes effective use of Python's single threaded architecture while still being capable of maximizing the machines performance allowing for both vertical scaling to handle pipeline performance and horizontal scaling for input performance.


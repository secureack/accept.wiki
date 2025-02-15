# Core

## Inputs

## Processors

## Functions

## Outputs

### Drop

Drop event

```
output:
  id: <id>
  plugin: drop
```

# System

## Inputs

### Syslog

Creates a listening socket for which to receive TCP messages

```
input:
  id: <id>
  plugin: syslog
  bindPort: 3000
  bindAddress: 0.0.0.0
```

| Name | Deception | Default |
| - | - | - |
| bindAddress | Listening address | 127.0.0.1 |
| bindPort | Listening port | 3000 |
| maxActiveConnections | Maximum number of active connections | 1024 |

## Processors

### Copy

Copies an event to prevent event contamination that occurs if you have processors that split into multiple next but you dont want each path to affect the event in the other. 

```
processor:
  id: <id>
  plugin: copy
  next: []
```

### Rule

Rule allows you to chain together multiple logic statements to reduce complexity within the config file, each rule is checked in order and if it matches that next statement is ran.

```
processor:
  id: <id>
  plugin: rule
  rule1: if data[event][time] != None
  next1: "next_id_1"
  rule2: if getType(data[event][@timestamp]) == "float"
  next2: "next_id_2"
```

| Name | Deception | Default |
| - | - | - |
| rule[x] | If logic string rule | None |
| next[x] | Next statement to run if logic passes | None |

### Logic

Checks if the event passes a logic statement, if it does then the event continues to the next processors

```
processor:
  id: <id>
  plugin: logic
  logicString: if data[event][test] == 1
  next: []
```

| Name | Deception | Default |
| - | - | - |
| logicString | If logic string to evaluate | None |

### Set Time

Modify the existing time value, by converting an input datetime into a given output format

```
processor:
  id: <id>
  plugin: setTime
  field: time
  inputFormat: "iso"
  next: []
```

| Name | Deception | Default |
| - | - | - |
| field | Event field to use for extracting the datetime | None |
| outputField | The field to output the converted datetime into | @timestamp |
| inputFormat | Datatime strp i.e. %Y-%m-%d or supports iso | epoch values for preset input formats | None |
| outputFormat | Datetime strf i.e %Y-%m-%d, if None then defaults to iso | None |
| regex | Extract using regex the datetime from the field | None |
| regexGroup | When using regex this defines the group to pull the datetime string from | time |
| suppressErrors | Enables/Disables error output when datetime fails to convert | True |

### Whitelist

Apply a whitelist to the event removing any fields that are not specified 

```
processor:
  id: <id>
  plugin: whitelist
  whitelist: ["message.*","test.field"]
```

| Name | Deception | Default |
| - | - | - |
| whitelist | List of keys to keep, supports .* | None |

## Functions

## Outputs

### STDOUT

Prints the event to the processes stdout

```
output:
  id: <id>
  plugin: stdout
```

# Beats

## Input

Support for accepting input data filebeat, winlogbeat, metricbeat, and anyother beat agent that supports the lumberjack v2 protocol. Beats input includes options for enabling TLS, and mTLS.

```
input:
  id: <id>
  plugin: beats
  bindPort: 3333
  bindAddress: 0.0.0.0
```

| Name | Deception | Default |
| - | - | - |
| bindAddress | Listening address | 127.0.0.1 |
| bindPort | Listening port | 3002 |
| maxActiveConnections | Maximum number of active client connections | 1024 |
| sslCertificate | Path to server certificate public key file | None |
| sslPrivateKey | Path to server certificate private key file | None |
| sslPrivateKeyPassword | Password to read encrypted private key if needed | None |
| sslClientCertificate | Path to client certificate, when provided mTLS will be enabled  | None |
| sslClientCertificateSubject | If provided enables an additional client certificate enforcement check of subject name matching the value given | None |
| sslVersionMin | Minimum TLS version enabled | 1.2 |
| sslVersionMax | Maximum TLS version enabled | 1.3 |
| sslCiphers | Comma separated list of supported ciphers  | Default |

### TLS 

Enabled when both sslCertificate and sslPrivateKey properties are provided

### mTLS

Enabled when sslCertificate, sslPrivateKey, and sslClientCertificate properties are provided. Optional sslClientCertificateSubject can be used to enforce subject name checking on the certificate presented by the client to the server.

# Investigate

## Output

Commits completed pipeline events to an external OpenSearch instance that is using A-Ops investigate. A-Ops investigate in conjunction with accept investigate automatically handles common issues associated with log management and OpenSearch strict typing.  

```
output:
  id: <id>
  plugin: investigate
  url: https://localhost:9200
  username: user
  password: pass
```

| Name | Deception | Default |
| - | - | - |
| url | OpenSearch URL including port if required i.e `https://localhost:9200` | None |
| index | Target OpenSearch index | None |
| username | OpenSearch authentication username | None |
| password | OpenSearch authentication password | None |
| verify | Enable/Disable TLS verification | True |
| timeout | Timeout in seconds for the bulk request | 30 |
| maxEvents | Maximum number of events to bulk insert, 0 for unlimited | 0 |
| maxFlustSize | Maximum size in bytes of the events to bulk insert | 50000000 |
| autoFlatten | When True will flatten nested json, if False nest json will be dropped | True |

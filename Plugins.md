 _Dot notation is only supported when nested JSON structured has been flatten_

# Core

## Processors

### Blacklist

Apply a blacklist to the event removing any listed fields.

```
processor:
  id: <id>
  type: blacklist
  blacklist: ["message.*","test.field"]
  next: []
```

| Name | Deception | Default |
| - | - | - |
| blacklist| List of keys to remove, supports .* | None |

*Examples*
```
{ "@timestamp" : "2025-01-01 12:00:00", "user" : "guest", "ip.address" : "127.0.0.1", "ip.port" : 80, "test" : 123 }

processor:
  ...
  type: blacklist
  blacklist: ["ip.*","test"]
  ...

{ "@timestamp" : "2025-01-01 12:00:00", "user" : "guest" }
```

### Decode

Encodes and then decodes a string into a given decode format, this is usually used to strip escaping from what was nested JSON.

```
processor:
  id: <id>
  type: decode
  decode: unicode_escape
  next: []
```

| Name | Deception | Default |
| - | - | - |
| decode | Decodes a string into this format | unicode_escape |

*Examples*
```
{ "@timestamp" : "2025-01-01 12:00:00", "message" : "{ \\\"key\\\" : \\\"value\\\" }" }

processor:
  ...
  type: decode
  ...

{ "@timestamp" : "2025-01-01 12:00:00", "message" : "{ \"key\" : \"value\" }" }
```

### Extract

Extracts using regex values from an event field

```
processor:
  id: <id>
  type: extract
  field: message
  regex: .*
  next: []
```

| Name | Deception | Default |
| - | - | - |
| field | Field to extract from | None |
| outputField | Field to output the extracted groups into, when None will replace the event | None |
| regex | Regex | None |
| regexExtractGroup | Optional group that when selected will be the only value extracted | None |
| merge | If enabled and no outputField then the extracted groups will be merged into the existing event | False |

*Examples*
```
{ "@timestamp" : "2025-01-01 12:00:00", "message" : "2022-02-05 13:13:13 this is a test message" }

processor:
  ...
  type: extract
  field: message
  regex "^(?P<time>\d+-\d+\d+ \d+:\d+:\d+) (?P<message>.*)
  merge True
  next: []
  ...

{ "@timestamp" : "2025-01-01 12:00:00", "time" : "2022-02-05 13:13:13" "message" : "this is a test message" }
```

### Flatten

Flatten a JSON event into dot notation fields

```
processor:
  id: <id>
  type: flatten
  next: []
```

### Inject

Inject fields into the event

```
processor:
  id: <id>
  type: inject
  inject: { "field" : "value" }
  next: []
```

| Name | Deception | Default |
| - | - | - |
| inject | Key value pairs of field and values to inject into the event | None |

Advanced logic functionally is also supported for conditional injection:

`inject: { "field" : { "if 1 == 2" : "false", "if 1 == 1" : "true", "default" : "default value" } }`

### Load Json

Loads a Json string and automatically flattens it to dot notation field names

```
processor:
  id: <id>
  type: loadJson
  field: message
  next: []
```

| Name | Deception | Default |
| - | - | - |
| field | Field to load json from | None |
| outputField | Field to output the json into | None |
| singleQuoteSupport | Support loading json that has ' instead of " | False |
| strict | Enable to disable strict mode i.e. if your json has \n then set this to False | True |
| merge | If no outputField is provided merge the result fields into the current event | True |

### Lowercase

Lowercases a string

```
processor:
  id: <id>
  type: lowercase
  fields: ["message","test"]
  next: []
```

| Name | Deception | Default |
| - | - | - |
| fields | List of fields | None |
| suppressErrors | Suppresses any lowercase errors | True |

### Match

Matches a path based on regex rules, rules are matched in order

```
processor:
  id: <id>
  type: match
  match1: .*
  next1: <next_id>
  default: <next_id>
```

| Name | Deception | Default |
| - | - | - |
| match[x] | Regex match | None |
| next[x] | Next section to go to if there is a match | None |
| default | A default next if no matches are found | None |

### Match and Extract

Combined match and extract allowing you to match rules and extract the values in one processor, extractions are done based on named regex groups. As regex group do not support ., you can use __ to insert a . in the field name after extraction.

```
processor:
  id: <id>
  type: match
  match1: (?P<test>.*)
  next1: <next_id>
  default: <next_id>
```

| Name | Deception | Default |
| - | - | - |
| match[x] | Regex match | None |
| next[x] | Next section to go to if there is a match | None |
| default | A default next if no matches are found | None |
| typecast | Enable/Disable typecasting of extracted fields | False |

### Merge

Merges a given field containing nested json into the main event

```
processor:
  id: <id>
  type: merge
  field: message
  next: []
```

| Name | Deception | Default |
| - | - | - |
| field | Field containing json to merge | None |

### Rename

Rename fields

```
processor:
  id: <id>
  type: rename
  rename: { "test" : "newName", "test2" : "new Name 2" }
  next: []
```

| Name | Deception | Default |
| - | - | - |
| rename | Key/Value pairs of field and new field name | None |
| preserve | If True will keep the original field as well as the renamed one | False |

Advanced logic functionally is also supported for conditional injection:

`rename: { "field" : { "if 1 == 2" : "newName", "if 1 == 1" : "newName2", "default" : "newName3" } }`

### Replace

Replaces content of a string

```
processor:
  id: <id>
  type: replace
  field: message
  find: abc
  value: cba
  next: []
```

| Name | Deception | Default |
| - | - | - |
| field | Field value to replace contents on | None |
| find | Value to find | None |
| value | Replacement value | None |

### String Event

Converts the event back into a string injecting a new @timestamp of now, or replaces a field that contains nested json with a string version of the json value.

This functionality to useful if for example you have an event you dont know how to normalise but dont want to parse it as is, instead convert it to a string which will make the event contain @timestamp, and message, message will contain the current event value but as as string. You can then look at the event in the output system i.e. OpenSearch and then create a pipeline to normalize all while not losing events. 

```
processor:
  id: <id>
  type: stringEvent
```

| Name | Deception | Default |
| - | - | - |
| field | If provided will replace that field into a string | None |

### To Json

Loads a string as json, but does not flatten it

```
processor:
  id: <id>
  type: toJson
  next: []
```

| Name | Deception | Default |
| - | - | - |
| field | Field to load json from | None |
| outputField | Field to output the json into | None |
| singleQuoteSupport | Support loading json that has ' instead of " | False |
| strict | Enable to disable strict mode i.e. if your json has \n then set this to False | True |
| merge | If no outputField is provided merge the result fields into the current event | True |

### UnFlatten

UnFlatten a JSON event with dot notation fields back into nested json structure

```
processor:
  id: <id>
  type: unflatten
  next: []
```

## Outputs

### Drop

Drop event

```
output:
  id: <id>
  type: drop
```

# HTTP

## Inputs

### WebHook

Accept incoming events over HTTP/S


```
input:
  id: <id>
  type: httpWebHook
  bind_address: 0.0.0.0
  bind_port: 8080
```

| Name | Deception | Default |
| - | - | - |
| bind_address | Address to bind the web server socket to | 127.0.0.1 |
| bind_port | TCP port to bind the web server socket to | 5656 |
| ssl | Enable to enable SSL mode, when enabled certificate and private key MUST be provided | False |
| ssl_certificate | Path to certificate | None |
| ssl_private_key | Path to certificate private key | None |
| ssl_private_key_password | Password for private key if required | None |
| content_type | When 'json' payload body will be parsed as json supporting list of events; otherwise body will be split by new line per event | json |
| authentication_parameter | Key/Value URL parameters that must match the request otherwise 403 is returned | None |
| authentication_header | Header/Value that must be included and match in the request otherwise a 403 is retuned | None |


## Ouputs


### Request

Send event output to an API

```
output:
  id: <id>
  type: httpRequest
  url: http://127.0.0.1/events
  method: POST
```

| Name | Deception | Default |
| - | - | - |
| url | API endpoint to send the events | None |
| verify | when using HTTPS enable verify of SSL certificates | True |
| method | GET,POST,PUT |GET |
| timeout | Request timeout in seconds | 60 |
| bulk | When True events will be sent as a list of events | False |
| bulk_max_events | Number of events to include in the list when using bulk, 0 for unlimited | 0 |
| use_session | Enable to keep connections, cookies, and other session state between requests | False |
| headers | Optional headers to include in the request | {} |
| status_code | Expected status code, otherwise an error is logged | 200 |

# KV

## Processors

### kv

Converts events in key/value format i.e. `key=value key2=value2` to json

```
processor:
  id: <id>
  type: kv
  separator: =
  spaced: " "
  support_quotes: false
  typecast: true
  next: []
```

*Examples*

```
key=value key2=value2

processor:
  ...
  type: kv
  separator: =
  spaced: " "
  typecast: true
  ...

{ "key" : "value", "key" : "value" }
```

| Name | Deception | Default |
| - | - | - |
| separator | key/value separator | = |
| spaced | Spacing between key/value | " " |
| support_quotes | Enables key and values including the spaced, when enabled limits spaced to single charterers | False |
| typecast | Typecasts values | True |

# System

## Processors

### Copy

Copies an event to prevent event contamination that occurs if you have processors that split into multiple next but you dont want each path to affect the event in the other. 

```
processor:
  id: <id>
  type: copy
  next: []
```

### Rule

Rule allows you to chain together multiple logic statements to reduce complexity within the config file, each rule is checked in order and if it matches that next statement is ran.

```
processor:
  id: <id>
  type: rule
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
  type: logic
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
  type: setTime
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
  type: whitelist
  whitelist: ["message.*","test.field"]
```

| Name | Deception | Default |
| - | - | - |
| whitelist | List of keys to keep, supports .* | None |

## Functions

Functions can normally be used in logic statements or field selectors.

```
index(array,*args)
listMatch(array, key, value, regex=False)
base64encode(string,encoding="auto")
base64decode(base64String,encoding="auto")
getType(x)
toInt(x)
toFloat(x)
toBool(x)
toStr(x)
strToInt(string)
strToFloat(string)
strToBool(string)
strToBytes(string)
bytesToStr(bytes)
intToStr(integer)
lower(string)
upper(string)
toJson(string,**kwargs)
fromJson(j,indent=False,**kwargs)
encode(obj,*args)
decode(obj,*args)
typeCast(value)
now(milliseconds=False)
day()
isWeekDay()
isWeekend()
year()
month()
dt(format="%d-%m-%Y",epoch=None)
isLastDay(workingDays=False)
dateBetween(startDateStr, endDateStr, dateStr=None)
timeBetween(startTimeStr, endTimeStr, timeStr=None)
datetimeToEpoch(datetimeStr,format="%Y%m%dT%H%M%S.%fZ")
timezoneOffset(tz)
secondsToDays(seconds)
adjustTime(timestamp=None,value=1,period="seconds")
dictKeys(dictionary)
dictValues(dictionary)
md5(string)
sha1(string)
sha256(string)
sha512(string)
sum(*args)
minus(initialValue,*args)
multiply(initialValue,*args)
divide(initialValue,*args)
powerof(initialValue,*args)
length(var)
roundNum(var)
ceil(var)
floor(var)
increment(var,by)
decrement(var,by)
rnd(min,max)
modulus(value,by)
cidrAddresses(cidr)
cidr(address, addressRange)
split(string,splitOn,position=None)
splitLines(string,r=False)
strCount(string,searchString)
join(stringList,by=None)
concat(*args)
strLower(string)
replace(string,match,replacement)
strip(string,stripOn="")
startsWith(string, startswithString)
endsWith(string, endswithString):
```

## Outputs

### Stdout

Prints the event to the processes stdout

```
output:
  id: <id>
  type: stdout
```

# Beats

## Inputs

Support for accepting input data filebeat, winlogbeat, metricbeat, and anyother beat agent that supports the lumberjack v2 protocol. Beats input includes options for enabling TLS, and mTLS.

```
input:
  id: <id>
  type: beats
  bindPort: 3333
  bindAddress: 0.0.0.0
  next: []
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

## Outputs

Commits completed pipeline events to an external OpenSearch instance that is using A-Ops investigate. A-Ops investigate in conjunction with accept investigate automatically handles common issues associated with log management and OpenSearch strict typing.  

```
output:
  id: <id>
  type: investigate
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
| maxFlushSize | Maximum size in bytes of the events to bulk insert | 50000000 |
| autoFlatten | When True will flatten nested json, if False nest json will be dropped | True |

# OpenSearch

## Outputs

Commits completed pipeline events to an external OpenSearch instance. 

```
output:
  id: <id>
  type: opensearch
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
| maxFlushSize | Maximum size in bytes of the events to bulk insert | 50000000 |

# Mongodb

## Outputs

Outputs events to mongodb

```
output:
  id: <id>
  type: mongodb
  connectionString: mongodb://127.0.0.1
  database: test
  collection: test
```

| Name | Deception | Default |
| - | - | - |
| connectionString | Mongodb connection string | None |
| database | Database to insert into | None |
| collection | Collection to insert into | None |
| autoUnflatten | Reverse any dot notation keys back into nested JSON | True |
| maxEvents | Maximum number of events per insert, 0 for unlimited | 0 |
| maxFlushSize | Maximum size in byes to insert | 50000000 |

# TCP

## Inputs

Support for accepting input data via a TCP socket i.e. syslog includes options for enabling TLS, and mTLS.

```
input:
  id: <id>
  type: tcp
  bindPort: 514
  bindAddress: 0.0.0.0
  next: []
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

# Test

## Inputs

Loads events from a text file for testing pipelines

```
input:
  id: <id>
  type: test
  path: /tmp/test.log
```

| Name | Deception | Default |
| - | - | - |
| path | File path to the event log file | None |
| loop | Enables looping over the input event file instead of being a one off | False |
| loop_delay | When loop mode is enabled is the number of seconds to wait between loops | 5 |

# UDP

## Inputs

Support for accepting input data via UDP

```
input:
  id: <id>
  type: udp
  bindPort: 514
  bindAddress: 0.0.0.0
  next: []
```

| Name | Deception | Default |
| - | - | - |
| bindAddress | Listening address | 127.0.0.1 |
| bindPort | Listening port | 3002 |
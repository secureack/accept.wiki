# Core

## Inputs

## Processors

## Outputs

# System

## Inputs

### Syslog

Creates a listening socket for which to receive TCP messages

| Name | Deception | Default |
| - | - | - |
| bindAddress | Listening address | 127.0.0.1 |
| bindPort | Listening port | 3000 |
| maxActiveConnections | Maximum number of active connections | 1024 |

## Processors

## Outputs

# Beats

## Input

Support for accepting input data filebeat, winlogbeat, metricbeat, and anyother beat agent that supports the lumberjack v2 protocol. Beats input includes options for enabling TLS, and mTLS.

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

| Name | Deception | Default |
| - | - | - |
| url | OpenSearch URL including port if required i.e `https://localhost:9200` | None |
| index | Target OpenSearch index | None |
| index |  | None |
| index |  | None |
| index |  | None |
| index |  | None |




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
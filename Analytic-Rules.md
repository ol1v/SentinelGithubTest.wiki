# Writing the query

## KQL Best practices

Here's how to do it properly.

`Syslog
| take 100
| project SyslogMessage`

## Rule Configuration

1. NRT or Schedueled?
2. ATT&CK Tagging
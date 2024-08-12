# High Level (YAML) Configuration

The high level YAML configuration is where you'll do most of your configuration.


# Low Level Configuration

Certain low level behaviors within ATC can be configured by passing properties to the JVM through `-D` flags.

| Name                                 | Description                                                               | Allowed Values | Required |
|--------------------------------------|---------------------------------------------------------------------------|----------------|----------|
| `atc.http.stackTraceInErrorResponse` | Allow the central request handler to send stack traces in error responses | `true` `false`  | No       |
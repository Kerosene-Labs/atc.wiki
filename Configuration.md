# Low Level Configuration

Certain low level behaviors within ATC can be configured by passing flags to the JVM.


## `atc.http.allowExceptionsInErrorResponse`
This flag tells the Central Request Handler to send stack traces in responses when an error occurs, which is useful for debugging purposes.
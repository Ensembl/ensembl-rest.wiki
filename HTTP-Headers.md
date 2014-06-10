## Introduction

Ensembl REST uses a number of HTTP headers in REST to flag various parts of metadata to the user or to allow the user to influence what the REST API does. Understanding these headers is vital to proper usage of the REST API.

## Request Headers
Header|Type|Description|Example
------|----|-----------|-------
`Accept`|MIME Type|The required encoding of the response body. Supported in both GET and POST|`text/x-fasta`
`Accept-Encoding`|MIME Type|Flag that you can handle a gzipped response body and will decompress it before using it. Very useful to speed up your transfers|`gzip`
`Content-Type`|MIME Type|When used in a POST it flags the encoding of the request body **only**. In GET it flags the required encoding of the response.|`application/json`

## Response Headers

Header|Type|Description|Example
------|----|-----------|-------
`Content-Length`|Integer|Show how long the content is in bytes|14
`Content-Type`|MIME Type|The encoding of the response body|`text/x-fasta`
`Retry-After`|Float|Sent back when we hit a 429 error and exceed the rate limit. Client should wait for this period before sending another request|1.0232
`X-Runtime`|Float|How long the request took to execute on our server|0.0032
`X-RateLimit-Limit`|Integer|How many requests you are allowed to execute within a rate limited time period|55000
`X-RateLimit-Reset`|Seconds|How long before your limit is reset|700
`X-RateLimit-Period`|Seconds|The total length of the rate limited period in|3600
`X-RateLimit-Remaining`|Integer|The number of requests you can still make|54999


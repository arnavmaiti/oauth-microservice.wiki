# Endpoint List
## /authorize endpoint
### Request
The RFC 6749 format specifies the following request parameters based on [Section 4.1.1](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1)
| Request Parameter | Required | Remarks |
| --- | --- | --- |
| response_type | Required | Value MUST be set to "code" |
| client_id | Required | The client identifier as described in [Section 2.2](https://datatracker.ietf.org/doc/html/rfc6749#section-2.2) |
| redirect_uri | Optional | As described in [Section 3.1.2](https://datatracker.ietf.org/doc/html/rfc6749#section-3.1.2) |
| scope | Optional | The scope of the access request as described by [Section 3.3](https://datatracker.ietf.org/doc/html/rfc6749#section-3.3) |
| state | Recommended | An opaque value used by the client to maintain state between the request and callback.  The authorization server includes this value when redirecting the user-agent back to the client.  The parameter SHOULD be used for preventing cross-site request forgery as described in [Section 10.12](https://datatracker.ietf.org/doc/html/rfc6749#section-10.12). |
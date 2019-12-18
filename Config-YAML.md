```
version: "" #Version is ignored for now
api: #Start of route related api's
  GET:  #Api Method type could be anything like GET, POST, PATCH, etc.
  - description: "" # Not used by mock server just for human understanding
    endpoint: /ContainerSensor/ # Endpoint of the server
    scenarios:      # Contains array of request and response scenario for above endpoint.
    - request:      # Request body to match with
        header:     # Header keys and values with which the request should match. Do not add headers you do not want to compare those will be ignored
          User-Agent:   # Header key (Could be anything but "not regex" this is unique key)
          - QPA     # This is value of key
        query: {}   # Same like header but this time for query
        payload:
          type: ""  # Values could be set as text, json, base64 or file (Not regex) this is the resquest type you are planning to receive (File and base64 are in experiment mode and for now consider blank values instead if possible for file and base64)
          data: ""  # This could be file path if the above type is set as file or actual string/json/regex expression
      response: #  This marks the start of response things if the above parameters match all values should not be regex because they are sent as is to the client
        header:
          Content-Length:
          - "43"
          Content-Type:
          - application/json
          Date:
          - Mon, 16 Dec 2019 06:54:28 GMT
        payload:
          type: json   # Values could be set as text, json, base64 or file (Not regex) this is the resquest type you are planning to receive (File and base64 are in experiment mode and for now consider blank values instead if possible for file and base64)
          data: '{"code":404,"message":"HTTP 404 Not Found"}'  # This could be file path if the above type is set as file or actual string/json/regex expression
        statuscode: 404 # This is status code to be returned
        delay: 0   # Delay marks the seconds to wait before sending the response to the client. This can be used to test latency
```
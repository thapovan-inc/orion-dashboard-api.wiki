# Data needed

* Trace ID
* Span ID
* Origin Service Name (Service name of the first Span)
* Duration
* Request start time
* User details - Passed as meta data
   - IP
   - Country of IP
   - User email
* HTTP req/response details

# List of kafka topics

* Trace ID stream - with span IDs and service
* Footprint/Tree object as a stream
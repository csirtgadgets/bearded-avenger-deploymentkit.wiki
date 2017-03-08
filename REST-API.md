# TODO
# Overview

This describes the resources that make up the CIFv3 REST API. If you have any problems or requests please [log an issue](https://github.com/csirtgadgets/bearded-avenger/issues/new)

- [Current Version](#current-version)
- [Authorization](#authorization)
- [Schema](#schema)
- [Root Endpoint](#root-endpoint)
- [Parameters](#parameters)

## Current Version
By default, all requests receive the **v3** of the API. We encourage you to explicitly request this version via the `Accept` header.

    Accept: application/vnd.cif.v3+json


## Authorization

```bash
$ curl -H "Accept: application/vnd.cif.v3+json" -H "Authorization: Token token=8b66f1594f40fc81d907860f2e89b76aeaab6f78941f7a2001f092135421366a" https://localhost
```

## Schema
All data is sent and received as JSON.

Blank fields are can be included as 'null' or omitted.

### Basic
```bash
$ curl -H ... -i https://localhost/indicators -H "Authorization: Token token=8b66f1594f40fc81d907860f2e89b76aeaab6f78941f7a2001f092135421366a"

HTTP/1.0 200 OK
Date: Mon, 01 Dec 2014 13:09:43 GMT
Date: Mon, 01 Dec 2014 13:09:43 GMT
Content-Type: application/json

[]
```

### Query
```bash
$ curl -i -k -H "Accept: application/vnd.cif.v3+json" -H "Authorization: Token token=0b0bc0da9d596462ab4fbeaf1243318d164cd4371d59e96688570b0f65f45162" 'https://localhost/indicators?itype=ipv4&limit=1'

HTTP/1.1 200 OK
Date: Thu, 04 Dec 2014 17:46:54 GMT
Content-Length: 1734
Content-Type: application/json

[]
```
_an expanded version of this can be found [here](APIQueryExpanded)_

## Root Endpoint
The root endpoint for the API is `/`.

## Parameters
Many API methods take optional parameters. For GET requests, any parameters not specified as a segment in the path can be passed as an HTTP query string parameter:

```bash
$ curl -H ... -i "https://localhost/indicators?{itype,indicator,limit,nolog,...}"
```

Current supported parameters include:

Name|Type|Description
----|----|-----------
q   |string|The observable to query for
itype|string| (ipv4, ipv6, fqdn, url, email, md5, sha1, sha256)
nolog |int| Do NOT log the query
indicator|string|The observable to query for
cc|string|The country code to filter on
asn|int|The ASN to filter on
confidence|int|The confidence (or greater) to filter on
group|string|The group(s) to filter on (CSV accepted as OR)
tags|string|The tag(s) to filter on (CSV accepted as OR)
provider|string|The provider(s) to filter on (CSV accepted as AND)
description|string|Text description of the observable
rdata|string|Related data: used mainly by cif-worker when re-injecting intelligence
reporttime|string| Reported timestamp, (YYYY-MM-DDTHH:MM:SSZ) - Greater than or equal to
firsttime|string| First seen machine generated timestamp, (YYYY-MM-DDTHH:MM:SSZ) - Greater than or equal to
lasttime|string| Last seen machine generated timestamp, (YYYY-MM-DDTHH:MM:SSZ) - Less than or equal to
limit|int|limit the results returned

Examples include:

```bash
$ curl -H ... -i "https://localhost/indicators?cc=us"
$ curl -H ... -i "https://localhost/indicators?q=example.com"
$ curl -H ... -i "https://localhost/indicators?indicators=1.2.3.4&provider=csirtg.io"
$ curl -H ... -i "https://localhost/indicators?tags=botnet,zeus&confidence=65&cc=us"
```
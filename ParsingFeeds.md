## Introduction

CIF ships with many [Open-source Intelligence (OSINT) feeds preconfigured](with many Open-source Intelligence (OSINT) feeds preconfigured.). It is expected that additional feeds will be added to the pre-configured OSINT feeds. Additionally, read [the tutorial](https://github.com/csirtgadgets/massive-octo-spice/wiki/Parsing-Feeds-Tutorial) on how to create a new feed config file.

### Csirtg-smrt

CIF ships with a utility named csirtg-smrt. csirtg-smrt has two primary capabilities; fetching and parsing. csirtg-smrt has the ability to fetch files using http(s) and from the local file system. csirtg-smrt has the ability to parse files using the following built-in parsers: regex, json, xml, rss, html, text, cif. 

csirtg-smrt is a service that processes any configuration files found in _/etc/cif/rules/default/_ with a file extension .yml. csirtg-smrt is configured to run hourly with a random 5 minute offset. 

### File Syntax

[YAML](http://en.wikipedia.org/wiki/YAML) is the [syntax](http://www.yaml.org/refcard.html) used to generate CIF feed configuration files for csirtg-smrt.

### File Format

All parameters can be a Global parameter or a Feed parameter. If the parameter is specified twice, the Feed parameter will supersede the Global parameter. 

```yaml
# this is a template csirtg-smrt configuration file. the purpose of this file
# is to copy it to a newly named file and edit it as needed
#
# cp /etc/cif/rules/example/regex_example.yml /etc/cif/rules/default/filename.yml

# parser: instruct csirtg-smrt to use which type of parser
#   values: csv, pipe, regex, json, delim, rss, xml, html, text
parser: regex

# values within default apply to all feeds
defaults:

  # provider: short name of the source, normally the fqdn of the source URL
  provider: feeds.example.com

  # altid_tlp: traffic light protocol (TLP) of the alternet id
  #   (red, amber, green, white)
  altid_tlp: amber

  # tlp: traffic light protocol (TLP) of the indicator
  #   (red, amber, green, white)
  tlp: amber

  # confidence: confidence in the indicator (65,75,85,95)
  confidence: 7

# values within the friendly name apply only to that feed
feeds:
  # friendly name for feed
  regex_example:

    # remote: URL or filepath on host to feed source
    remote: https://feeds.example.com/scanners.csv

    # pattern: regex pattern to parse and capture the feed data
    pattern: '^(\S+),(\S+)$'

    # values: captured groups in the regex
    values:
      - indicator
      - lasttime

    # tags: tag(s) describing the data (https://goo.gl/OCK8yc)
    tags:
      - scanner
      - suspicious

    # application: application associated with the identified port 
    #  (ssh, smtp, http, imap, ftp, sip, vnc, irc)
    application: ssh

    # portlist: Port or a hyphen seperated range of ports
    #  (22, 25, 6667-7000)
    portlist: 22

    # protocol: (tcp, udp)
    protocol: tcp

    # description: text description of the indicator
    description: 'hosts seen scanning ssh servers'
```
### Common Parameters

| Parameter Name | Values | Description | Required |
|---|---|---|---|---|
| parser | \<string\> | regex, csv, html, pipe, rss, delim, json, rss, text | no [default: regex] |
| pattern | \<string\> | Perl regex with capturing | no |
| values | \<string\> | Used with pattern, map; <words here> | no |
| provider | \<string\> | Friendly name of entity providing the feed |yes |
| remote | \<string\> | http(s) URL of feed | yes |
| confidence | \<int\> | See [Confidence](https://github.com/csirtgadgets/massive-octo-spice/wiki/Confidence) | yes |
| tags | \<string\> | See [Tags](https://github.com/csirtgadgets/massive-octo-spice/wiki/Tags) | yes |
| description | \<string\>| Text description | no |
| group | \<string\> | everyone,staff,admin | yes |
| tlp | \<string\> | white, green, amber, red | no |
| altid | \<string\> | usually a url pointing to the original data point (as a reference id) | no |
| altid_tlp | \<string\> | white, green, amber, red | no |

### Text Files
```
parser: regex
defaults:
  tlp: amber
  provider: 'dshield.org'
  tags: scanner

feeds:
  scanners:
    remote: http://feeds.dshield.org/block.txt
    confidence: 7
    pattern: ^(\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b)\t\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b\t(\d+)
    values:
      - indicator
      - mask
```

| Parameter Name | Values | Description |
|---|---|---|
| pattern | \<string\> | a regex string that splits up a line feed |
| values | ```- <value>``` | nested series entry indicator that maps to the regex extracted values|

### Delimited Text Files
```
parser: delim
defaults:
  confidence: 8
  tlp: amber
  provider: malwaredomains.com

feeds:
  domains:
    remote: http://mirror3.malwaredomains.com/files/domains.zip
    pattern: '[\t|\f]'
    values:
      - null
      - null
      - indicator
      - description
      - provider
      - null
    tags:
      - exploit
      - malware
```

| Parameter Name | Values | Description |
|---|---|---|
| delimiter | \<string\> | a sudo-regex that splits up the feed |
| values | ```- <value>``` | nested series entry indicator that maps to the parsed columns |

### XML Files

```
parser: xml
defaults:
  confidence: 5
  tlp: amber
  provider: gist.githubusercontent.com-giovino

feeds:
  domains:
    remote: https://gist.githubusercontent.com/giovino/3584e069cfe0c04cb5ab/raw/481bf543dfbd6cc523778312a03b6f5d3f99ba21/gistfile1.xml
    node: root
    map:
      - assessment
      - address
    values:
      - tags
      - indicator
```

| Parameter Name | Values | Description |
|---|---|---|
| map | ```- <value>``` | nested series entry indicator of xml elements |
| values | ```- <value>``` | nested series entry indicator of xml element contents|

### JSON Files

```
parser: json
defaults:
  provider: phishtank.com
  tlp: amber
  application:
    - http
    - https
  confidence: 8
  tags: phishing
  protocol: tcp
  remote: http://data.phishtank.com/data/online-valid.json.gz
  altid_tlp: green

feeds:
  urls:
    itype: url
    map:
      - submission_time
      - url
      - target
      - phish_detail_url
      - details
    values:
      - lasttime
      - indicator
      - description
      - altid
      - additional_data
```

| Parameter Name | Values | Description |
|---|---|---|
| map | ```- <value>``` | nested series entry indicator of json keys |
| values | ```- <value>``` | nested series entry indicator of json values |

### More examples

Additional example feed configuration files can be found [here](https://github.com/csirtgadgets/bearded-avenger/tree/master/rules/default).
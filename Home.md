## Using Hub-Detect

Requirements:
- Access to the Internet (certain package managers need libraries)
- 8GB in memory

**NOTE:  As of 0.0.6 the property names have changed, please see below for new names.**

### Run: 

`bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh)`

### Help

`bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) -h`


_Note:_ On Jenkins, if using shell script add: #!/bin/bash

_Note_: To use snapshot, set environment: DETECT_USE_SNAPSHOT=1

_Note_: To provide properties with spaces in their values, use:  
`--detect.property.name=\"property value\"`

_Note_: As an alternative to the above, you can download [hub-detect-run.sh](files/hub-detect-run.sh "hub detect run script") and run that script as you would the above bash command.

**Requirements:**
- Java.
- Black Duck Hub. Detect must know how to connect to the Hub, there are two possible ways to provide that information.
- Build.  Source of project must be buildable.

### Providing Hub Credentials:  
Three ways to potentially provide information:  Command line arguments OR Environment Variables OR Configuration file

**Command line arguments:**

`bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --blackduck.hub.url=http://myhub.url --blackduck.hub.username=myuser --blackduck.hub.password=mypass`


**Environment Variable: **

Providing an environment variable on Windows/Jenkins:  
`SPRING_APPLICATION_JSON={"blackduck.hub.url":"your hub url","blackduck.hub.username":"your username","blackduck.hub.password":"your password"}`

Providing an environment variable on Mac/Linux:  
`SPRING_APPLICATION_JSON='{"blackduck.hub.url":"your hub url","blackduck.hub.username":"your username","blackduck.hub.password":"your password"}'`

**Config file:**

`bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --spring.config.location=[location of file]`

## Supported Package Managers
* Maven
* Gradle
* PIP
* Cocoapods
* Rubygems
* GoLang (GoDeps, Deps, Vendor)
* Packagist / PEAR
* NPM
* CPAN (Requires cpanm/MAKE)

For extra details about Spring's configuration:
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html
## Using Hub-Detect

### Run: 

`bash <(curl -s https://blackducksoftware.github.io/hub-packman/hub-packman.sh)`

_Note:_ On Jenkins, if using shell script add: #!/bin/bash

_Note_: To use snapshot, set environment: PACKMAN_USE_SNAPSHOT=1

**Requirements:**
- Java.
- Black Duck Hub. PackMan must know how to connect to the Hub, there are two possible ways to provide that information.
- Build.  Source of project must be buildable.

### Providing Hub Credentials:  

Config file:

`bash <(curl -s https://blackducksoftware.github.io/hub-packman/hub-packman.sh) --spring.config.location=[location of file]`

OR 

Providing an environment variable on Windows/Jenkins:  
`SPRING_APPLICATION_JSON={"packman.hub.url":"your hub url","packman.hub.username":"your username","packman.hub.password":"your password"}`

Providing an environment variable on Mac/Linux:  
`SPRING_APPLICATION_JSON='{"packman.hub.url":"your hub url","packman.hub.username":"your username","packman.hub.password":"your password"}'`

## Supported Package Managers
* Maven
* Gradle
* PIP
* Cocoapods
* Rubygems

For extra details about Spring's configuration:
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html
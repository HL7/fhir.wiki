## What is https://github.com/hl7-fhir/fhir-svn ?

This is an SVN mirror of the HL7 FHIR GForge SVN repository. It's an entry point for such integrations as:

 * auto commit notifications on https://chat.fhir
 * auto CI builds through https://travis-ci.org

## How does it work?

On a cloud VM, a cron job runs every minute:

```
fhir@fhir:~$ crontab -l
* * * * * /home/fhir/fhir-ci-bridge.sh > /dev/null
```

The relevant script is:

```
fhir@fhir:~$ cat fhir-ci-bridge.sh 
#!/bin/bash

cd /home/fhir/fhir-ci-bridge
git svn rebase
git push

cd /home/fhir/fhir-ci-bridge-dstu1
git svn rebase
git push
```

And the original repositories are created via:

```
git svn clone http://gforge.hl7.org/svn/fhir/trunk/build fhir-ci-bridge
git svn clone  http://gforge.hl7.org/svn/fhir/dstu1/build fhir-ci-bridge-dstu1
```
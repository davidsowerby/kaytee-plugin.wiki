
# Change Log for simplycd-lifecycle


# [0.9.0.42](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.9.0.42) (2017-05-22)

## Summary

- PrepareBintray task added


## Issues closed
   None

## Detail

PrepareBintray task added


---
---

# [0.8.0.41](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.8.0.41) (2017-05-20)

## Summary

- Added mergeToMaster task
- Updated uk.q3c.build:changelog:0.4.10.30
- Updated changelog to 0.4.9.29
- Updated changelog to 0.4.8.28


## Issues closed
   None

## Detail

Added mergeToMaster task


---

Updated uk.q3c.build:changelog:0.4.10.30


---

Updated changelog to 0.4.9.29


---

Updated changelog to 0.4.8.28


---
---

# [0.7.16.32](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.16.32) (2017-05-17)

## Summary

- Configuration handling improved, missing closures added
- Improved debugging info for ChangeLogTaskDelegate
- Corrected use of 'baseVersion'
- Configuration handling extended to include changelog and gitPlus


## Issues closed
   None

## Detail

Configuration handling improved, missing closures added

Confirmation of configuration moved from plugin to AfterEvaluateAction
Configuration objects are read only properties within their 'owners' - using copyFrom method
ConfigWriter added to make export to JSON reusable - handy for debugging
Debug logging improved


---

Improved debugging info for ChangeLogTaskDelegate


---

Corrected use of 'baseVersion'


---

Configuration handling extended to include changelog and gitPlus

BaseVersion property moved from 'ext' to SimplyCDProjectExtension


---
---

# [0.7.10.26](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.10.26) (2017-05-11)

## Summary

- CreateBuildInfo does not fail if tag already exists
- Updated GitPlus
- Tag was not being called
- Versioning uses short Git SHA in place of external build number
- Fix [10](https://github.com/davidsowerby/simplycd-lifecycle/issues/10) publishToMavenLocal dependsOn generateChangeLog, which dependsOn createBuildInfo


## Issues closed
   None

## Detail

CreateBuildInfo does not fail if tag already exists


---

Updated GitPlus


---

Tag was not being called


---

Versioning uses short Git SHA in place of external build number


---

Fix [10](https://github.com/davidsowerby/simplycd-lifecycle/issues/10) publishToMavenLocal dependsOn generateChangeLog, which dependsOn createBuildInfo


---
---

# [0.7.5.21](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.5.21) (2017-04-26)

## Summary

- Fix [15](https://github.com/davidsowerby/simplycd-lifecycle/issues/15) Corrected config export, container copy was incomplete


## Issues closed

### Fixes
- [15](https://github.com/davidsowerby/simplycd-lifecycle/issues/15) Config not exporting correctly
 


## Detail

Fix [15](https://github.com/davidsowerby/simplycd-lifecycle/issues/15) Corrected config export, container copy was incomplete


---
---

# [0.7.3.19](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.3.19) (2017-01-27)

## Summary

- Fix [12](https://github.com/davidsowerby/simplycd-lifecycle/issues/12) publishToMavenLocal added to TaskNames


## Issues closed
   None

## Detail

Fix [12](https://github.com/davidsowerby/simplycd-lifecycle/issues/12) publishToMavenLocal added to TaskNames


---
---

# [0.7.2.18](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.2.18) (2017-01-27)

## Summary

- 'Smoke test' renamed 'production test'


## Issues closed
   None

## Detail

'Smoke test' renamed 'production test'
Fix [6](https://github.com/davidsowerby/simplycd-lifecycle/issues/6) TaskNames (constants) added
Fix [11](https://github.com/davidsowerby/simplycd-lifecycle/issues/11) disable does not inhibit running of quality gate tasks, when running from command line


---
---

# [0.7.1.17](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.1.17) (2017-01-24)

## Summary

- Amended configuration for better fit to SimplyCD


## Issues closed
   None

## Detail

Amended configuration for better fit to SimplyCD


---
---

# [0.7.0.16](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.7.0.16) (2017-01-19)

## Summary

- Fix [8](https://github.com/davidsowerby/simplycd-lifecycle/issues/8) Extract config to JSON file in build dir
- Constants for Task names made public


## Issues closed
   None

## Detail

Fix [8](https://github.com/davidsowerby/simplycd-lifecycle/issues/8) Extract config to JSON file in build dir

Config is split between 'thresholds.json',  for test metric threshold settings, and general SimplyCD project config in 'simplycd.json'


---

Constants for Task names made public


---
---

# [0.6.1.14](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.6.1.14) (2016-12-30)

## Summary

- Uses itself for build.  Some improvements to testing, mostly through use of task delegates


## Issues closed
   None

## Detail

Uses itself for build.  Some improvements to testing, mostly through use of task delegates


---
---

# [0.5.0.12](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.5.0.12) (2016-12-27)

## Summary

- config defaults changed - only 'test' enabled, all others disabled


## Issues closed
   None

## Detail

config defaults changed - only 'test' enabled, all others disabled


---
---

# [0.4.0.11](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.4.0.11) (2016-12-27)

## Summary

- Configuration set up, each test set with its own coverage thresholds


## Issues closed
   None

## Detail

Configuration set up, each test set with its own coverage thresholds
Java classes migrated to Groovy for consistency


---
---

# [0.3.1.10](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.3.1.10) (2016-12-26)

## Summary

- Defaults for ext.baseVersion and sourceCompatibility added


## Issues closed
   None

## Detail

Defaults for ext.baseVersion and sourceCompatibility added


---
---

# [0.3.0.9](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.3.0.9) (2016-12-26)

## Summary

- Repositories added


## Issues closed
   None

## Detail

Repositories added


---
---

# [0.2.1.8](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.2.1.8) (2016-12-25)

## Summary

- Quality gate task added for default 'test' set


## Issues closed
   None

## Detail

Quality gate task added for default 'test' set


---
---

# [0.2.0.7](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.2.0.7) (2016-12-25)

## Summary

- Resources directory created in build directory, if not already there
- Standard publishing configuration moved into plugin


## Issues closed
   None

## Detail

Resources directory created in build directory, if not already there


---

Standard publishing configuration moved into plugin


---
---

# [0.1.5.5](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.1.5.5) (2016-12-24)

## Summary

- Most tasks working, but very limited and mostly manual testing.  These appear to work:
- Corrected gitignore
- Unit tests green
- Code cleaned up


## Issues closed
   None

## Detail

Most tasks working, but very limited and mostly manual testing.  These appear to work:

* createBuildInfo
* generateChangeLog
* xxxxTestQualityGate

Quality gate tasks are added for each of the test sets
Default test sets cannot be removed, but adding othere would probably work


---

Corrected gitignore


---

Unit tests green


---

Code cleaned up

No functional changes


---
---

# [0.1.1](https://github.com/davidsowerby/simplycd-lifecycle/tree/0.1.1) (2016-08-23)

## Summary

- Initial commit


## Issues closed
   None

## Detail

Initial commit

Basic functionality for Quality Gate seems to be work (manual check only)


---
---

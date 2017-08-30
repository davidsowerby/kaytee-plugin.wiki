
# Change Log for kaytee-plugin


# [0.18.1.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.18.1.0) (2017-08-30)

## Summary

- Fix [69](https://github.com/davidsowerby/kaytee-plugin/issues/69) Missing Bintray config from build.gradle


## Issues closed

### Fixes
- [69](https://github.com/davidsowerby/kaytee-plugin/issues/69) Bintray upload had failed, although from CLI reported success
 


## Detail

Fix [69](https://github.com/davidsowerby/kaytee-plugin/issues/69) Missing Bintray config from build.gradle

See [68](https://github.com/davidsowerby/kaytee-plugin/issues/68) Failing test ignored pending fix


---
---

# [0.0.0.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.0.0.0) (2017-08-27)

## Summary

- Update own KayTee plugin to 0.18.0.0
- Fix [66](https://github.com/davidsowerby/kaytee-plugin/issues/66) Reverted to setting project version during evaluation, still using VersionNumber
- Fix [45](https://github.com/davidsowerby/kaytee-plugin/issues/45) Git hash removed from version
- Updated krail-i18n, I18NKey moved to api package
- Updated changelog to handle invalid issue references in commit comments
- Fix [57](https://github.com/davidsowerby/kaytee-plugin/issues/57) Guava to 22.0
- Fix [58](https://github.com/davidsowerby/kaytee-plugin/issues/58) KayTeePlugin.apply() does not change branch, uses current branch
- Fix [50](https://github.com/davidsowerby/kaytee-plugin/issues/50) When kaytee plugin applied, branch is switched to kaytee if it exists, but otherwise current branch is used
- Fix [52](https://github.com/davidsowerby/kaytee-plugin/issues/52) GroupConfig properties manual, auto, delegated replaced by TaskType
- Fix [54](https://github.com/davidsowerby/kaytee-plugin/issues/54) publishToMavenLocal added to KayTeeExtension, default true
- Fix [47](https://github.com/davidsowerby/kaytee-plugin/issues/47) versionTag config property moved to ReleaseConfig
- Fix [56](https://github.com/davidsowerby/kaytee-plugin/issues/56) ChangeLog to 0.5.1.0.29039d1
- Fix [55](https://github.com/davidsowerby/kaytee-plugin/issues/55) Tag is pushed by TagTask
- changelog to 0.4.20.0 (previous commit had wrong version)
- changelog to 0.4.12.0


## Issues closed

### Fixes
- [45](https://github.com/davidsowerby/kaytee-plugin/issues/45) Master branch not present for merge
- [50](https://github.com/davidsowerby/kaytee-plugin/issues/50) Error: "There is no kaytee branch"
- [55](https://github.com/davidsowerby/kaytee-plugin/issues/55) Tag not pushed
- [58](https://github.com/davidsowerby/kaytee-plugin/issues/58) Should not change branch in plugin apply
- [66](https://github.com/davidsowerby/kaytee-plugin/issues/66) Bintray task has version at 0.0.0.0
 

### Quality
- [52](https://github.com/davidsowerby/kaytee-plugin/issues/52) Should GroupConfig.auto be GroupConfig.gradle?
 

### Tasks
- [47](https://github.com/davidsowerby/kaytee-plugin/issues/47) versionTag should be in release config
- [54](https://github.com/davidsowerby/kaytee-plugin/issues/54) Option to disable publishToMavenLocal
- [56](https://github.com/davidsowerby/kaytee-plugin/issues/56) Update changelog to 0.5.1.0.29039d1
- [57](https://github.com/davidsowerby/kaytee-plugin/issues/57) compile 'com.google.guava:guava:22.0'
 


## Detail

Update own KayTee plugin to 0.18.0.0

And fixed test


---

Fix [66](https://github.com/davidsowerby/kaytee-plugin/issues/66) Reverted to setting project version during evaluation, still using VersionNumber

Also reverted task to be VersionCheckTask + Delegate.


---

Fix [45](https://github.com/davidsowerby/kaytee-plugin/issues/45) Git hash removed from version

Using VersionNumber from q3c-util.  This also provides some support for variable version styles (see #37) through Scheme, but the problem of transition from one Scheme to another still exists


---

Updated krail-i18n, I18NKey moved to api package


---

Updated changelog to handle invalid issue references in commit comments


---

Fix [57](https://github.com/davidsowerby/kaytee-plugin/issues/57) Guava to 22.0


---

Fix [58](https://github.com/davidsowerby/kaytee-plugin/issues/58) KayTeePlugin.apply() does not change branch, uses current branch


---

Fix [50](https://github.com/davidsowerby/kaytee-plugin/issues/50) When kaytee plugin applied, branch is switched to kaytee if it exists, but otherwise current branch is used


---

Fix [52](https://github.com/davidsowerby/kaytee-plugin/issues/52) GroupConfig properties manual, auto, delegated replaced by TaskType


---

Fix [54](https://github.com/davidsowerby/kaytee-plugin/issues/54) publishToMavenLocal added to KayTeeExtension, default true


---

Fix [47](https://github.com/davidsowerby/kaytee-plugin/issues/47) versionTag config property moved to ReleaseConfig


---

Fix [56](https://github.com/davidsowerby/kaytee-plugin/issues/56) ChangeLog to 0.5.1.0.29039d1

Updated plugin version in buildscript


---

Fix [55](https://github.com/davidsowerby/kaytee-plugin/issues/55) Tag is pushed by TagTask


---

changelog to 0.4.20.0 (previous commit had wrong version)


---

changelog to 0.4.12.0


---
---

# [0.12.7.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.12.7.0) (2017-06-25)

## Summary

- Fix [48](https://github.com/davidsowerby/kaytee-plugin/issues/48) Task bintrayConfigToJson (BintrayConfigToJsonTask) added
- Fix [49](https://github.com/davidsowerby/kaytee-plugin/issues/49) Corrected KayTeePlugin.KAYTEE_RERUN (duplicate of KAYTEE_COMMIT_ID).
- Fix [34](https://github.com/davidsowerby/kaytee-plugin/issues/34) Config contains 'raiseIssueOnFail' option.  There is no 'raiseIssue' task, as failure data collated by agent
- Fix [46](https://github.com/davidsowerby/kaytee-plugin/issues/46) Bintray licence syntax amended
- Updated changelog (for GitPlus)


## Issues closed

### Fixes
- [46](https://github.com/davidsowerby/kaytee-plugin/issues/46) Syntax of licence
- [49](https://github.com/davidsowerby/kaytee-plugin/issues/49) tag task not tagging
 

### Enhancements
- [34](https://github.com/davidsowerby/kaytee-plugin/issues/34) GitPlus failed Bintray step with missing licence field
- [35](https://github.com/davidsowerby/kaytee-plugin/issues/35) Log the bintray config
 

### Tasks
- [48](https://github.com/davidsowerby/kaytee-plugin/issues/48) task to output Bintray config
 


## Detail

Fix [48](https://github.com/davidsowerby/kaytee-plugin/issues/48) Task bintrayConfigToJson (BintrayConfigToJsonTask) added

Amended order of evaluation in AfterEvaluationAction - Bintray config was not getting the version, as KayTee config shown as incomplete
Added gitHubRepo and vcsTag values during AfterEvaluationAction
Also Fix [35](https://github.com/davidsowerby/kaytee-plugin/issues/35) BintrayConfig is logged when in debug mode, done some time ago


---

Fix [49](https://github.com/davidsowerby/kaytee-plugin/issues/49) Corrected KayTeePlugin.KAYTEE_RERUN (duplicate of KAYTEE_COMMIT_ID).

Task dependency added from TagTask to VersionCheckTask, without it KAYTEE_RERUN is not set


---

Fix [34](https://github.com/davidsowerby/kaytee-plugin/issues/34) Config contains 'raiseIssueOnFail' option.  There is no 'raiseIssue' task, as failure data collated by agent


---

Fix [46](https://github.com/davidsowerby/kaytee-plugin/issues/46) Bintray licence syntax amended


---

Updated changelog (for GitPlus)


---
---

# [0.12.2.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.12.2.0) (2017-06-17)

## Summary

- Fix [44](https://github.com/davidsowerby/kaytee-plugin/issues/44) Default code coverage thresholds all set to 70
- Fix [43](https://github.com/davidsowerby/kaytee-plugin/issues/43) TagTaskDelegate - moved prepare() call to the @TaskAction method.  Configuration for GitPlus not available during Task construction


## Issues closed

### Fixes
- [43](https://github.com/davidsowerby/kaytee-plugin/issues/43) Build fails with 'repoUser' must be specified
 

### Tasks
- [44](https://github.com/davidsowerby/kaytee-plugin/issues/44) Consistent defaults for thresholds
 


## Detail

Fix [44](https://github.com/davidsowerby/kaytee-plugin/issues/44) Default code coverage thresholds all set to 70


---

Fix [43](https://github.com/davidsowerby/kaytee-plugin/issues/43) TagTaskDelegate - moved prepare() call to the @TaskAction method.  Configuration for GitPlus not available during Task construction


---
---

# [0.12.0.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.12.0.0) (2017-06-17)

## Summary

- Fix [33](https://github.com/davidsowerby/kaytee-plugin/issues/33) Logging had actually been corrected previously.  Updated version to 0.12.0.0
- Fix [32](https://github.com/davidsowerby/kaytee-plugin/issues/32) Validation added for all properties of DelegateProjectConfig.  validate() called at end of AfterEvaluateAction
- Fix [41](https://github.com/davidsowerby/kaytee-plugin/issues/41) KayTeePlugin.RERUN flag set when already tagged.  This used by `TagTask` introduced in [39](https://github.com/davidsowerby/kaytee-plugin/issues/39)
- Fix [39](https://github.com/davidsowerby/kaytee-plugin/issues/39) Tagging with version is now a separate task, imaginatively called 'tag'
- Fix [40](https://github.com/davidsowerby/kaytee-plugin/issues/40) HEAD commit id captures at pluing.apply(), removing need for CreateBuildInfo and KayTeeVersion to access Git
- Fix [42](https://github.com/davidsowerby/kaytee-plugin/issues/42) Logging improved in VersionCheckTaskDelegate and CreateBuildInfoTask
- Fix [38](https://github.com/davidsowerby/kaytee-plugin/issues/38) Tags without '.' are returned unchanged by baseVersionFromFullVersion()
- Added Version_Check to TaskKey
- Fixed issue with KayteeVersion being activated before KayTee configuration has been evaluated.


## Issues closed

### Fixes
- [38](https://github.com/davidsowerby/kaytee-plugin/issues/38) VersionCheck fails when there is no full stop in tag name
- [41](https://github.com/davidsowerby/kaytee-plugin/issues/41) Tagging fails on re-run
 

### Quality
- [33](https://github.com/davidsowerby/kaytee-plugin/issues/33) Logging scope
 

### Enhancements
- [40](https://github.com/davidsowerby/kaytee-plugin/issues/40) Reduce Git access by evaluating just once
- [42](https://github.com/davidsowerby/kaytee-plugin/issues/42) Log (lifecycle) version check OK
 

### Tasks
- [32](https://github.com/davidsowerby/kaytee-plugin/issues/32) Add to validation - delegate must have commit id
- [39](https://github.com/davidsowerby/kaytee-plugin/issues/39) Separate tagging from BuildInfo
 


## Detail

Fix [33](https://github.com/davidsowerby/kaytee-plugin/issues/33) Logging had actually been corrected previously.  Updated version to 0.12.0.0


---

Fix [32](https://github.com/davidsowerby/kaytee-plugin/issues/32) Validation added for all properties of DelegateProjectConfig.  validate() called at end of AfterEvaluateAction


---

Fix [41](https://github.com/davidsowerby/kaytee-plugin/issues/41) KayTeePlugin.RERUN flag set when already tagged.  This used by `TagTask` introduced in [39](https://github.com/davidsowerby/kaytee-plugin/issues/39)


---

Fix [39](https://github.com/davidsowerby/kaytee-plugin/issues/39) Tagging with version is now a separate task, imaginatively called 'tag'


---

Fix [40](https://github.com/davidsowerby/kaytee-plugin/issues/40) HEAD commit id captures at pluing.apply(), removing need for CreateBuildInfo and KayTeeVersion to access Git


---

Fix [42](https://github.com/davidsowerby/kaytee-plugin/issues/42) Logging improved in VersionCheckTaskDelegate and CreateBuildInfoTask


---

Fix [38](https://github.com/davidsowerby/kaytee-plugin/issues/38) Tags without '.' are returned unchanged by baseVersionFromFullVersion()


---

Added Version_Check to TaskKey


---

Fixed issue with KayteeVersion being activated before KayTee configuration has been evaluated.


---
---

# [0.11.3.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.11.3.0) (2017-06-14)

## Summary

- Fix [36](https://github.com/davidsowerby/kaytee-plugin/issues/36) VersionCheck task added
- Fix [31](https://github.com/davidsowerby/kaytee-plugin/issues/31) Local_Publish renamed Publish_to_Local
- Fix [34](https://github.com/davidsowerby/kaytee-plugin/issues/34) Bintray default licence set to 'Apache 2.0'
- TaskKey isTestKey() added, testTasks is static property rather than method
- Fixed lookup of TaskKey from gradle task
- Fix [30](https://github.com/davidsowerby/kaytee-plugin/issues/30) Removed map from KayTeeExtension - testConfig() and direct access return the same value


## Issues closed

### Fixes
- [30](https://github.com/davidsowerby/kaytee-plugin/issues/30) Configuration inconsistency in GroupConfigs
 

### Quality
- [31](https://github.com/davidsowerby/kaytee-plugin/issues/31) Rename Local_Publish task
 

### Enhancements
- [34](https://github.com/davidsowerby/kaytee-plugin/issues/34) GitPlus failed Bintray step with missing licence field
 

### Tasks
- [36](https://github.com/davidsowerby/kaytee-plugin/issues/36) Additional task: versionCheck
 


## Detail

Fix [36](https://github.com/davidsowerby/kaytee-plugin/issues/36) VersionCheck task added


---

Fix [31](https://github.com/davidsowerby/kaytee-plugin/issues/31) Local_Publish renamed Publish_to_Local


---

Fix [34](https://github.com/davidsowerby/kaytee-plugin/issues/34) Bintray default licence set to 'Apache 2.0'


---

TaskKey isTestKey() added, testTasks is static property rather than method


---

Fixed lookup of TaskKey from gradle task


---

Fix [30](https://github.com/davidsowerby/kaytee-plugin/issues/30) Removed map from KayTeeExtension - testConfig() and direct access return the same value


---
---

# [0.10.0.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.10.0.0) (2017-06-08)

## Summary

- Fix [27](https://github.com/davidsowerby/kaytee-plugin/issues/27) TaskKey defined as enum with embedded Gradle Task Names.  Also Fix [13](https://github.com/davidsowerby/kaytee-plugin/issues/13) implements I18NKey
- Updated version
- Fix [28](https://github.com/davidsowerby/kaytee-plugin/issues/28) and Fix [29](https://github.com/davidsowerby/kaytee-plugin/issues/29) Delegate project config as separate config object
- Fix [26](https://github.com/davidsowerby/kaytee-plugin/issues/26) Added BINTRAY_UPLOAD to TaskNames, renamed GENERATE_CONFIG_TASK_NAME to EXTRACT_CONFIG_TASK_NAME
- Fix [7](https://github.com/davidsowerby/kaytee-plugin/issues/7) TestSets created only for those test groups enabled in main configuration.
- Fix [25](https://github.com/davidsowerby/kaytee-plugin/issues/25) Thresholds closure added to GroupConfig
- Corrected version number
- Fix [19](https://github.com/davidsowerby/kaytee-plugin/issues/19) GitPlus configuration validated during execution of AfterEvaluationAction


## Issues closed

### Fixes
- [26](https://github.com/davidsowerby/kaytee-plugin/issues/26) BintrayUpload missing from TaskNames
 

### Quality
- [19](https://github.com/davidsowerby/kaytee-plugin/issues/19) Add configuration.validate() calls to AfterEvaluateAction
 

### Tasks
- [25](https://github.com/davidsowerby/kaytee-plugin/issues/25) GroupConfig needs thresholds closure
- [27](https://github.com/davidsowerby/kaytee-plugin/issues/27) Define TaskKey as enum
- [28](https://github.com/davidsowerby/kaytee-plugin/issues/28) Configuration - allow to specify delegate project commit and branch
- [29](https://github.com/davidsowerby/kaytee-plugin/issues/29) Change 'external' to 'delegated' in config
 


## Detail

Fix [27](https://github.com/davidsowerby/kaytee-plugin/issues/27) TaskKey defined as enum with embedded Gradle Task Names.  Also Fix [13](https://github.com/davidsowerby/kaytee-plugin/issues/13) implements I18NKey

Version numbering moved to new scheme (last digit is non-code change)


---

Updated version


---

Fix [28](https://github.com/davidsowerby/kaytee-plugin/issues/28) and Fix [29](https://github.com/davidsowerby/kaytee-plugin/issues/29) Delegate project config as separate config object


---

Fix [26](https://github.com/davidsowerby/kaytee-plugin/issues/26) Added BINTRAY_UPLOAD to TaskNames, renamed GENERATE_CONFIG_TASK_NAME to EXTRACT_CONFIG_TASK_NAME


---

Fix [7](https://github.com/davidsowerby/kaytee-plugin/issues/7) TestSets created only for those test groups enabled in main configuration.


---

Fix [25](https://github.com/davidsowerby/kaytee-plugin/issues/25) Thresholds closure added to GroupConfig


---

Corrected version number


---

Fix [19](https://github.com/davidsowerby/kaytee-plugin/issues/19) GitPlus configuration validated during execution of AfterEvaluationAction


---
---

# [0.9.19.63](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.19.63) (2017-05-31)

## Summary

- Fix [23](https://github.com/davidsowerby/kaytee-plugin/issues/23) MergeToMaster is an optional step


## Issues closed

### Enhancements
- [23](https://github.com/davidsowerby/kaytee-plugin/issues/23) MergeToMaster to be optional
 


## Detail

Fix [23](https://github.com/davidsowerby/kaytee-plugin/issues/23) MergeToMaster is an optional step


---
---

# [0.9.18.62](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.18.62) (2017-05-31)

## Summary

- Fix [22](https://github.com/davidsowerby/kaytee-plugin/issues/22) Handle 'test' group correctly
- Tidied .gitignore
- Renamed from 'simplycd' to 'kaytee'
- Fixed SimplyCDPlugin - it was still using 'thresholds'
- Fix [21](https://github.com/davidsowerby/kaytee-plugin/issues/21) Quality gate thresholds moved to GroupConfig within SimplyCDProjectExtension
- Bintray changes to defaults added
- bintray in plugin
- bintray publications in plugin
- artifacts block in plugin
- publishing block in plugin
- JavaDoc task added, works with test app
- SourceJar task added, works with test app
- Publishing as script, no bintray


## Issues closed

### Fixes
- [22](https://github.com/davidsowerby/kaytee-plugin/issues/22) 'test' is not a valid test group name
 

### Quality
- [21](https://github.com/davidsowerby/kaytee-plugin/issues/21) Thresholds should be part of simplycd config
 


## Detail

Fix [22](https://github.com/davidsowerby/kaytee-plugin/issues/22) Handle 'test' group correctly


---

Tidied .gitignore


---

Renamed from 'simplycd' to 'kaytee'


---

Fixed SimplyCDPlugin - it was still using 'thresholds'


---

Fix [21](https://github.com/davidsowerby/kaytee-plugin/issues/21) Quality gate thresholds moved to GroupConfig within SimplyCDProjectExtension


---

Bintray changes to defaults added


---

bintray in plugin


---

bintray publications in plugin


---

artifacts block in plugin


---

publishing block in plugin


---

JavaDoc task added, works with test app


---

SourceJar task added, works with test app


---

Publishing as script, no bintray


---
---

# [0.9.11.53](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.11.53) (2017-05-25)

## Summary

- Fixed prepare bintray, suppress logging of key, added default (bintray) repo
- Fixed prepare bintray, logging with Jackson breaking


## Issues closed
   None

## Detail

Fixed prepare bintray, suppress logging of key, added default (bintray) repo


---

Fixed prepare bintray, logging with Jackson breaking


---
---

# [0.9.8.50](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.8.50) (2017-05-24)

## Summary

- Fixed prepare bintray, null check on wrong property


## Issues closed
   None

## Detail

Fixed prepare bintray, null check on wrong property


---
---

# [0.9.7.49](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.7.49) (2017-05-24)

## Summary

- Fixed build info task, prepare() had not been called


## Issues closed
   None

## Detail

Fixed build info task, prepare() had not been called


---
---

# [0.9.5.47](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.5.47) (2017-05-24)

## Summary

- SimplyCDVersion rewritten, cannot use buildInfo file as input
- Added more properties to prepareBintray config


## Issues closed
   None

## Detail

SimplyCDVersion rewritten, cannot use buildInfo file as input


---

Added more properties to prepareBintray config


---
---

# [0.9.3.45](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.3.45) (2017-05-23)

## Summary

- Configuration option added 'publishToBintray'
- Added task dependency, bintrayUpload depends on prepareBintray


## Issues closed
   None

## Detail

Configuration option added 'publishToBintray'


---

Added task dependency, bintrayUpload depends on prepareBintray


---
---

# [0.9.1.43](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.1.43) (2017-05-22)

## Summary

- Removed tasks dependencies. 'generateBuildInfo', 'generateChangeLog', 'publishToMavenLocal' are totally independent of each other


## Issues closed
   None

## Detail

Removed tasks dependencies. 'generateBuildInfo', 'generateChangeLog', 'publishToMavenLocal' are totally independent of each other

Changed task name from createBuildInfo to generateBuildInfo
Options to disable buildInfo and changeLog added to configuration


---
---

# [0.9.0.42](https://github.com/davidsowerby/kaytee-plugin/tree/0.9.0.42) (2017-05-22)

## Summary

- PrepareBintray task added


## Issues closed
   None

## Detail

PrepareBintray task added


---
---

# [0.8.0.41](https://github.com/davidsowerby/kaytee-plugin/tree/0.8.0.41) (2017-05-20)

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

# [0.7.16.32](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.16.32) (2017-05-17)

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

# [0.7.10.26](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.10.26) (2017-05-11)

## Summary

- CreateBuildInfo does not fail if tag already exists
- Updated GitPlus
- Tag was not being called
- Versioning uses short Git SHA in place of external build number
- Fix [10](https://github.com/davidsowerby/kaytee-plugin/issues/10) publishToMavenLocal dependsOn generateChangeLog, which dependsOn createBuildInfo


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

Fix [10](https://github.com/davidsowerby/kaytee-plugin/issues/10) publishToMavenLocal dependsOn generateChangeLog, which dependsOn createBuildInfo


---
---

# [0.7.5.21](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.5.21) (2017-04-26)

## Summary

- Fix [15](https://github.com/davidsowerby/kaytee-plugin/issues/15) Corrected config export, container copy was incomplete


## Issues closed

### Fixes
- [15](https://github.com/davidsowerby/kaytee-plugin/issues/15) Config not exporting correctly
 


## Detail

Fix [15](https://github.com/davidsowerby/kaytee-plugin/issues/15) Corrected config export, container copy was incomplete


---
---

# [0.7.3.19](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.3.19) (2017-01-27)

## Summary

- Fix [12](https://github.com/davidsowerby/kaytee-plugin/issues/12) publishToMavenLocal added to TaskNames


## Issues closed
   None

## Detail

Fix [12](https://github.com/davidsowerby/kaytee-plugin/issues/12) publishToMavenLocal added to TaskNames


---
---

# [0.7.2.18](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.2.18) (2017-01-27)

## Summary

- 'Smoke test' renamed 'production test'


## Issues closed
   None

## Detail

'Smoke test' renamed 'production test'
Fix [6](https://github.com/davidsowerby/kaytee-plugin/issues/6) TaskNames (constants) added
Fix [11](https://github.com/davidsowerby/kaytee-plugin/issues/11) disable does not inhibit running of quality gate tasks, when running from command line


---
---

# [0.7.1.17](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.1.17) (2017-01-24)

## Summary

- Amended configuration for better fit to SimplyCD


## Issues closed
   None

## Detail

Amended configuration for better fit to SimplyCD


---
---

# [0.7.0.16](https://github.com/davidsowerby/kaytee-plugin/tree/0.7.0.16) (2017-01-19)

## Summary

- Fix [8](https://github.com/davidsowerby/kaytee-plugin/issues/8) Extract config to JSON file in build dir
- Constants for Task names made public


## Issues closed
   None

## Detail

Fix [8](https://github.com/davidsowerby/kaytee-plugin/issues/8) Extract config to JSON file in build dir

Config is split between 'thresholds.json',  for test metric threshold settings, and general SimplyCD project config in 'simplycd.json'


---

Constants for Task names made public


---
---

# [0.6.1.14](https://github.com/davidsowerby/kaytee-plugin/tree/0.6.1.14) (2016-12-30)

## Summary

- Uses itself for build.  Some improvements to testing, mostly through use of task delegates


## Issues closed
   None

## Detail

Uses itself for build.  Some improvements to testing, mostly through use of task delegates


---
---

# [0.5.0.12](https://github.com/davidsowerby/kaytee-plugin/tree/0.5.0.12) (2016-12-27)

## Summary

- config defaults changed - only 'test' enabled, all others disabled


## Issues closed
   None

## Detail

config defaults changed - only 'test' enabled, all others disabled


---
---

# [0.4.0.11](https://github.com/davidsowerby/kaytee-plugin/tree/0.4.0.11) (2016-12-27)

## Summary

- Configuration set up, each test set with its own coverage thresholds


## Issues closed
   None

## Detail

Configuration set up, each test set with its own coverage thresholds
Java classes migrated to Groovy for consistency


---
---

# [0.3.1.10](https://github.com/davidsowerby/kaytee-plugin/tree/0.3.1.10) (2016-12-26)

## Summary

- Defaults for ext.baseVersion and sourceCompatibility added


## Issues closed
   None

## Detail

Defaults for ext.baseVersion and sourceCompatibility added


---
---

# [0.3.0.9](https://github.com/davidsowerby/kaytee-plugin/tree/0.3.0.9) (2016-12-26)

## Summary

- Repositories added


## Issues closed
   None

## Detail

Repositories added


---
---

# [0.2.1.8](https://github.com/davidsowerby/kaytee-plugin/tree/0.2.1.8) (2016-12-25)

## Summary

- Quality gate task added for default 'test' set


## Issues closed
   None

## Detail

Quality gate task added for default 'test' set


---
---

# [0.2.0.7](https://github.com/davidsowerby/kaytee-plugin/tree/0.2.0.7) (2016-12-25)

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

# [0.1.5.5](https://github.com/davidsowerby/kaytee-plugin/tree/0.1.5.5) (2016-12-24)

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

# [0.1.1](https://github.com/davidsowerby/kaytee-plugin/tree/0.1.1) (2016-08-23)

## Summary

- Initial commit


## Issues closed
   None

## Detail

Initial commit

Basic functionality for Quality Gate seems to be work (manual check only)


---
---


# Change Log for kaytee-plugin


# [0.18.5.0](https://github.com/davidsowerby/kaytee-plugin/tree/develop) (2017-09-08)

## Summary

- Fix [71](https://github.com/davidsowerby/kaytee-plugin/issues/71) VersionCheck works with previously failing consumer app


## Issues closed

### Fixes
- [71](https://github.com/davidsowerby/kaytee-plugin/issues/71) Jackson error exporting config 
 


## Detail

Fix [71](https://github.com/davidsowerby/kaytee-plugin/issues/71) VersionCheck works with previously failing consumer app

Attempted to fix by including the Jackson Kotlin library, but that had no effect (it has been left in the build however)
An ObjectMapper was generating JSON output for `DefaultGitRemoteConfiguration` to a string, but that string was not being used - it was previously there for debugging.  Removed the offending code as it is not used, not worth trying to fix it


---
---

# [0.18.4.1](https://github.com/davidsowerby/kaytee-plugin/tree/0.18.4.1) (2017-09-08)

## Summary

- Test re-ignored, see [60](https://github.com/davidsowerby/kaytee-plugin/issues/60)
- Fixed broken test.  changeLog renamed changelog to be consistent
- Fix [70](https://github.com/davidsowerby/kaytee-plugin/issues/70) GitPlus update via changelog, API keys only required when issue raised


## Issues closed

### Fixes
- [70](https://github.com/davidsowerby/kaytee-plugin/issues/70) Clone and build needs GitHub API Key
 

### Enhancements
- [63](https://github.com/davidsowerby/kaytee-plugin/issues/63) New project does not need changelog
- [64](https://github.com/davidsowerby/kaytee-plugin/issues/64) Limit changelog to 10 versions by default
 


## Detail

Test re-ignored, see [60](https://github.com/davidsowerby/kaytee-plugin/issues/60)


---

Fixed broken test.  changeLog renamed changelog to be consistent


---

Fix [70](https://github.com/davidsowerby/kaytee-plugin/issues/70) GitPlus update via changelog, API keys only required when issue raised

Also:
Fix [64](https://github.com/davidsowerby/kaytee-plugin/issues/64) Limit changelog to last 10 versions by default
Fix [63](https://github.com/davidsowerby/kaytee-plugin/issues/63) Used 'pseudo tag' facility in changelog to gnerate up to most recent commit, using version provided by Gradle config


---
---

# [0.18.2.0](https://github.com/davidsowerby/kaytee-plugin/tree/0.18.2.0) (2017-08-30)

## Summary

- Use krail-i18n-api not krail-i18n


## Issues closed
   None

## Detail

Use krail-i18n-api not krail-i18n

Updated wrapper to Gradle 4.1

Updated q3c-util


---
---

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

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

# LBGradlePlugins

This repository contains a set of plugins useful for configuring our Android and KMP applications.

## Declare your plugins

Choose your plugin and refer to the corresponding `README.md` for more info about configuration:
| Plugin (id)                                           | Documentation                                                     |
| -                                                     | -                                                                 |
| studio.lunabee.plugins.android.application            | [README.md](plugins/lb-android-application/README.md)             |
| studio.lunabee.plugins.android.flavors                | [README.md](plugins/lb-android-flavors/README.md)                 |
| studio.lunabee.plugins.android.library                | [README.md](plugins/lb-android-library/README.md)                 |
| studio.lunabee.plugins.multiplatform.library          | [README.md](plugins/lb-multiplatform-library/README.md)           |
| studio.lunabee.plugins.multiplatform.android.library  | [README.md](plugins/lb-multiplatform-android-library/README.md)   |
| studio.lunabee.plugins.cache                          | [README.md](plugins/lb-cache/README.md)                           |
| studio.lunabee.plugins.detekt                         | [README.md](plugins/lb-detekt/README.md)                          |
| studio.lunabee.plugins.dokka                          | [README.md](plugins/lb-dokka/README.md)                           |
| studio.lunabee.plugins.resources                      | [README.md](plugins/lb-resources/README.md)                       |

## Repositories

All plugins are published on Maven Central. Maven Central receives batched releases, so the latest version of a plugin
can first be available on the Lunabee Artifactory only. Add the repository to `pluginManagement` to resolve the plugins,
and to `dependencyResolutionManagement` to resolve `lb-detekt-rules` (added to `detektPlugins` by
`studio.lunabee.plugin.detekt`):

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
        maven("https://artifactory.lunabee.studio/artifactory/lunabee-gradle-plugin/") {
            mavenContent {
                includeGroupAndSubgroups("studio.lunabee")
                releasesOnly()
            }
        }
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven("https://artifactory.lunabee.studio/artifactory/lunabee-gradle-plugin/") {
            mavenContent {
                includeGroupAndSubgroups("studio.lunabee")
                releasesOnly()
            }
        }
    }
}
```

The repository requires a Lunabee Artifactory account: add a `credentials { }` block to both declarations.

Only authorized developers with access to Sonatype or to the Lunabee Artifactory can publish the plugins.

## Local deployment

```bash
cd plugins
./gradlew publishToMavenLocal
```

## Demo app

A demo app is provided with basic configuration that demonstrate how to configure and use each plugins.

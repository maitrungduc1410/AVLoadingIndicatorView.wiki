<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Central portal set up](#central-portal-set-up)
   * [Create and verify namespace on central portal](#create-and-verify-namespace-on-central-portal)
   * [Generate user token](#generate-user-token)
- [Setup library build.gradle](#setup-library-buildgradle)
- [Set up key signing](#set-up-key-signing)
- [Setup global gradle.properties](#setup-global-gradleproperties)
- [Publishing](#publishing)

<!-- TOC end -->

# Central portal set up
## Create and verify namespace on central portal
First you need to have a verified namespace on https://central.sonatype.com/

<img width="1820" alt="Screenshot 2025-05-23 at 2 15 41 PM" src="https://github.com/user-attachments/assets/6a7ef4a1-1df9-4694-943c-950d8461ec37" />

## Generate user token

Next you need to generate username/password used for publishing artifacts

<img width="1815" alt="Screenshot 2025-05-23 at 2 24 45 PM" src="https://github.com/user-attachments/assets/636a0c63-346d-43b9-a3cc-616821a596e4" />


# Setup library build.gradle

To make the release process easier, we'll use `com.vanniktech.maven.publish` which simplifies all the tedious parts when releasing.

Below we have a working `build.gradle` for our library:

```groovy
plugins {
    id 'com.android.library'
    id "com.vanniktech.maven.publish" version "0.32.0" apply true
}

import com.vanniktech.maven.publish.SonatypeHost

android {
    namespace 'com.wang.avi'
    compileSdk 33

    defaultConfig {
        minSdk 16
        targetSdk 33

        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
        consumerProguardFiles "consumer-rules.pro"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

}

mavenPublishing {
    publishToMavenCentral(SonatypeHost.CENTRAL_PORTAL)
    signAllPublications()
    coordinates("io.github.maitrungduc1410", "AVLoadingIndicatorView", "2.1.5")

    pom {
        name = "AVLoadingIndicatorView"
        description = "Loading indicators for Android"
        inceptionYear = "2023"
        url = "https://github.com/maitrungduc1410/AVLoadingIndicatorView"
        licenses {
            license {
                name = "The Apache License, Version 2.0"
                url = "http://www.apache.org/licenses/LICENSE-2.0.txt"
                distribution = "http://www.apache.org/licenses/LICENSE-2.0.txt"
            }
        }
        developers {
            developer {
                id = 'maitrungduc1410'
                name = 'Mai Trung Duc'
                url = "https://github.com/maitrungduc1410/"
            }
        }
        scm {
            connection = 'scm:git:git://git@github.com:maitrungduc1410/AVLoadingIndicatorView.git'
            developerConnection = 'scm:git:ssh://git@github.com:maitrungduc1410/AVLoadingIndicatorView.git'
            url = 'https://github.com/maitrungduc1410/AVLoadingIndicatorView'
        }
    }
}
```

# Set up key signing

First generate GPG key pair:
```
gpg --full-generate-key
```
Select RSA + length=4096. Then enter all details including `Pass Phrase`

After that list keys:
```
gpg --list-secret-keys --keyid-format=long
```

It should show something like:
```
sec   rsa4096/88C3F57858FE3FC4 2025-05-23 [SC]
      08DEE697B0F830632DEADA2488C3F57858FE3FC4
uid                 [ultimate] Duc Trung Mai <maitrungduc1410@gmail.com>
ssb   rsa4096/74DCE4D57D195B47 2025-05-23 [E]
```
above `08DEE697B0F830632DEADA2488C3F57858FE3FC4` is Key ID. You should have your own KeyID, use it for later steps

Next, we need to publish this public key so that later Maven Central can use it to verify our uploaded artifacts:
```
gpg --keyserver keyserver.ubuntu.com --send-keys 08DEE697B0F830632DEADA2488C3F57858FE3FC4
```

If successful, you should be able to search for the public key on https://keyserver.ubuntu.com:

<img width="1378" alt="Screenshot 2025-05-23 at 2 23 23 PM" src="https://github.com/user-attachments/assets/f9aa2a32-4b72-4660-b285-15218e8274a5" />

Lastly we need to export secret key:
```
gpg --export-secret-keys --output ~/.gnupg/android_secret.gpg <key_id>
```

# Setup global gradle.properties

Because our publish info (username/password, signing keys...) are secret, we should not commit it to source control, hence to make it safe we should store it in user local file, in this case we'll store it in global gradle.properties

```
nano ~/.gradle/gradle.properties
```

> use nano or any text editor you like

Then add the following content:

```
# Last 8 chars of your GPG key ID
signing.keyId=58FE3FC4
signing.password=MyPassPhrase
signing.secretKeyRingFile=absolute_path_to_android_secret.gpg

mavenCentralUsername=username
mavenCentralPassword=password
```

# Publishing

Once everything is ready, you can now start publishing your lib, run this command at root folder project:
```
./gradlew publishAllPublicationsToMavenCentralRepository
```

After publishing go to Central portal to view your `Deployments`: https://central.sonatype.com/publishing/deployments

If your artifacts pass Validation you can press `Publish`. And if everything goes well, it will finally show `Published` like below

<img width="1834" alt="Screenshot 2025-05-23 at 2 31 29 PM" src="https://github.com/user-attachments/assets/6acbe405-0963-4b16-8c25-d07a2a3dc6f0" />

> [!TIP]
> Status can be: Validated -> Publishing -> Published

> [!IMPORTANT]
> If you fail to validate, you'll need to fix you issue then run `./gradlew publishAllPublicationsToMavenCentralRepository` again
The following commands work in my macbook env.

```sh
# Come to project root dir
git clone git@github.com:turingvideo/couchbase-lite-java-ce-root.git
cd couchbase-lite-java-ce-root

# Checkout to turingvideo master branch
git checkout tv-master

# Make sure submodules are ready
git submodule update --init --recursive

# Make sure gradle necessary configs exist
## you should modify some properties for your situation
cat >ce/android/local.properties <<EOF
## This file must *NOT* be checked into Version Control Systems,
# as it contains information specific to your local configuration.
#
# Location of the SDK. This is only used by Gradle.
# For customization when using a Version Control System, please read the
# header note.
#Thu Oct 29 15:12:43 CST 2020
sdk.dir=/Users/ruqishang/Library/Android/sdk
#ndk.dir=/Users/ladygaga/Library/Android/sdk/ndk/21.3.6528147
#cmake.dir=/Users/ladygaga/Library/Android/sdk/cmake/3.10.2.4988404
EOF

# Make sure you have "javah"
# "javah" was removed from jdk since java11
# You could tackle it with jenv to switch to a jdk version earlier
javah -version

# Start building
cd ce/android
./gradlew assemble

# Copy the aar file built to android_robot project
copy \
  ./lib/build/outputs/aar/couchbase-lite-android-2.8.0-SNAPSHOT-release.aar \
  /path/to/project/android_robot/couchbase-lite-android-2.8.0-turingvideo/couchbase-lite-android-2.8.0-SNAPSHOT-release.aar
```

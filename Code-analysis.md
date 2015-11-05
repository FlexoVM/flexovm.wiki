## bin/
* ios-sim
 * Command-line application launcher for the iOS Simulator
 * Binary based on https://github.com/robovm/ios-sim
 * Fork of https://github.com/phonegap/ios-sim
 * License: looks like BSD
* ldid
 * ldid is a tool made by saurik for modifying a binary's entitlements easily.
 * Binary maybe based on http://iphonedevwiki.net/index.php/Ldid
 * see https://github.com/robovm/robovm/commit/95c8db22704b665bd1ef6f94782a036ba5ebd0b2
 * License: GNU Affero General Public License 3
* robovm
 * shell script to execute the robovm compiler
 * License: unknown

## cacerts/
* Looks like root certificates for correct SSL/HTTPS support
* Are java resources in binary format
* Could be based on https://android.googlesource.com/platform/libcore/+/android-4.4.3_r1.1.0.1/luni/src/main/files/cacerts/ but not sure
* License: unknown
* These most likely will be linked or included in the final binary

## cocoatouch/
* CocoaTouch bindings (Java classes) using Bro native bridge
* I think these are automatically generated from Apple's CocoaTouch header files with the tool bro-gen https://github.com/robovm/robovm-bro-gen
* License: Apache v2
* This will be linked with the final binary

## compiler/
* RoboVM compiler that compiles Java byte code into binaries using LLVM technology
* License: GPL v2
* Used only for compilation of the final binary

## libimobiledevice/
* Java bindings for libimobiledevice generated using SWIG
* "A cross-platform software protocol library and tools to communicate with iOS® devices natively."
* See http://www.libimobiledevice.org
* License: GPL v2
* I think this is only used to communicate with iOS devices while testing/debugging them

## llvm/
* Java bindings for LLVM generated using SWIG
* "The LLVM Project is a collection of modular and reusable compiler and toolchain technologies."
* See http://llvm.org
* License: GPL v2
* Used by the compiler obviously.

## objc/
* "RoboVM Objective-C Bridge"
* Some Java classes to work with the Objective-C runtime stuff, annotations and block support
* License: Apache v2
* This will be linked with the final binary.

## rt/
* "RoboVM Runtime Library"
* In the end, nearly all of this is copied from the Android source code but includes some smaller RoboVM specific changes. Therefore it will not be possible to just copy newer versions of the sources onto this...
* License: Apache v2
* This will be linked with the final binary.
* external/apache-http/
 * Apache HTTP components
 * https://android.googlesource.com/platform/external/apache-http/
* external/apache-xml/
 * Apache XML stuff
 * https://android.googlesource.com/platform/external/apache-xml/
* external/bouncycastle/
 * Bouncy Castle Crypto APIs
 * https://android.googlesource.com/platform/external/bouncycastle/
* external/javasqlite/
 * Java SQLite bindings
 * https://android.googlesource.com/platform/external/javasqlite/
* external/okhttp/
 * OkHTTP client library
 * https://android.googlesource.com/platform/external/okhttp/
* libcore/
 * Mostly stuff from https://android.googlesource.com/platform/libcore/

## tests/
* Test scripts for compiler and runtime
* Some taken from Android, but some RoboVM specific
* License: Apache v2

## vm/
* "RoboVM VM Library"
* Native C code of a lot of stuff, mostly from Android
 * expat for xml...
 * icu4c for unicode support...
 * openssl...
 * sqlite...
 * zlib...
* But also some RoboVM specific native code in core/
 * sets everything up
 * initializes the gc
 * exception handling
 * memory stuff
 * threading
 * string handling
* The CMakeLists.txt also references the following external projects:
 * The garbage collector fork of RoboVM, a fork with some RoboVM specific changes of "The Boehm-Demers-Weiser conservative C/C++ Garbage Collector" https://github.com/robovm/bdwgc | License: similar to X11 / MIT
 * "The atomic_ops project (Atomic memory update operations portable implementation)" https://github.com/ivmai/libatomic_ops | License: MIT-like
* License: Apache v2
* This will be linked with the final binary.
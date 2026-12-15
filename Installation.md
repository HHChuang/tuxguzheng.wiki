# Installation

TuxGuzheng has no ready-made download yet, so you build it from the source code. These steps are for
**macOS**. For Linux, Windows and FreeBSD, follow TuxGuitar's
[INSTALL.md](https://github.com/HHChuang/tuxguzheng/blob/master/INSTALL.md): the guzheng features are part
of the common code and need no extra step.

## 1. Tools

Install [Homebrew](https://brew.sh), then:

```sh
brew install openjdk maven wget
```

On Apple silicon (M1, M2, ...) Maven must run on an **arm64** Java. Check with
`/usr/libexec/java_home -V`, then choose one, for example:

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 21 -a arm64)
```

With an Intel (x86_64) Java, the build fails with `xcrun: error: unable to load libxcrun`.

## 2. SWT (the user interface library, once)

```sh
TUX_ARCH=`uname -m | sed 's/arm64/aarch64/'`
wget https://download.eclipse.org/eclipse/downloads/drops4/R-4.37-202509050730/swt-4.37-cocoa-macosx-${TUX_ARCH}.zip
mkdir swt-4.37-cocoa-macosx-${TUX_ARCH} && cd swt-4.37-cocoa-macosx-${TUX_ARCH}
unzip ../swt-4.37-cocoa-macosx-${TUX_ARCH}.zip
mvn install:install-file -Dfile=swt.jar -DgroupId=org.eclipse.swt -DartifactId=org.eclipse.swt.cocoa.macosx -Dpackaging=jar -Dversion=4.37
cd ..

# must print "SWT-Arch: aarch64" on Apple silicon (x86_64 on Intel Macs)
unzip -p ~/.m2/repository/org/eclipse/swt/org.eclipse.swt.cocoa.macosx/4.37/org.eclipse.swt.cocoa.macosx-4.37.jar META-INF/MANIFEST.MF | grep SWT-Arch
```

If SWT and Java are built for different processors, the application starts but shows **no window and no
error**. Run the SWT step again with the right architecture.

## 3. Build and start

```sh
git clone https://github.com/HHChuang/tuxguzheng.git
cd tuxguzheng/desktop/build-scripts/tuxguitar-macosx-swt-cocoa
mvn -e clean verify -P native-modules
cd -
APP=desktop/build-scripts/tuxguitar-macosx-swt-cocoa/target/tuxguzheng-9.99-SNAPSHOT-macosx-swt-cocoa.app
ln -s "$JAVA_HOME" "$APP/Contents/MacOS/jre"     # the app does not include Java
open "$APP"
```

## 4. Install

Copy it to `/Applications`. It can sit next to an official TuxGuitar because it has its own name and bundle
ID (`app.tuxguzheng`).

```sh
cp -R "$APP" /Applications/TuxGuzheng.app
rm -f /Applications/TuxGuzheng.app/Contents/MacOS/jre
ln -s "$JAVA_HOME" /Applications/TuxGuzheng.app/Contents/MacOS/jre
```

Repeat this after each new build. TuxGuzheng uses the same settings folder as TuxGuitar, so your shortcuts and
custom tunings are shared.

## Optional: Audiveris

To turn photos or scans of staff scores into guzheng files, install [Audiveris](https://github.com/Audiveris/audiveris)
too: see [Score Recognition (OCR)](Score-Recognition).

## Tests

```sh
cd desktop/build-scripts/tuxguitar-macosx-swt-cocoa
mvn test -pl ../../../common/TuxGuitar-lib,../../../common/TuxGuitar-editor-utils -am
```

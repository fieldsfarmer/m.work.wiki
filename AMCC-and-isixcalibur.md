Clone isixcalibur

```
hg clone ssh://scm.interactivesys.com//opt/hg/main/core/isixcalibur isixcalibur
```

---
```
remember sure you have devtools cloned and built and your DEVTOOLS env pointing to it
build xcalibur with the command-line you send me.

Build AMCC like this:
ant -file build_server_linux.xml resolve itf BuildNumber.h linux-64-MTI-static-release-vi32 jar ReadSessionLogs-linux-64-MTI-static-release-vi32 
(you may not need itf and jar – sorry if I go overboard here but those are quick)
I got this from jenkins and removed the dynamic builds not needed for experiments with ‘ReadSessionLogs’

# on local pc, copy modified code from windows to linux
# in my case like below, in your case probably with an rsync
cp ~/scm/isixcalibur/xcalibur/src/recognition/RecognizerSync.cpp //netapp1/home/monika/scm/isixcalibur/xcalibur/src/recognition/RecognizerSync.cpp

# on vhost 5, compile XCalibur *static* linux libraries and copy to AMCC (assuming I'm done resolving there)
cd ~/scm/isixcalibur
ant -Dconf=linux-64-MTI-static-release-vi32  compile.linux
cp lib/linux/linux-64-MTI-static-release-vi32/icc/libXCalibur.a  ../AMCC/download/lib/linux64/libXCalibur.a
cd ../AMCC
# rm old ReadSessionLogs (as it will not notice it needs to be rebuilt when you copy the library), rebuild.
rm  Client/Capture/Test/ReadSessionLogs/bin/linux-64-MTI-static-release-vi32/icc/ReadSessionLogs
# equally important not to do resolve again, as it has a decent chance to modify the library you just changed
ant -file build_server_linux.xml linux-64-MTI-static-release-vi32  ReadSessionLogs-linux-64-MTI-static-release-vi32

```

---
AMISCM

```
hg clone ssh://amiscm.interactivesys.com//opt/hg/main/core/isixcalibur 
```
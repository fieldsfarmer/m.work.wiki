Run read session log in decoding
```
export \
LD_LIBRARY_PATH=/home1/shahid.durrani/scm/Integration/AMCC/download/linux64:/home1/shahid.durrani/scm/Integration/AMCC/download/lib/linux64:$LD_LIBRARY_PATH

/home1/kevin.wang/scm/dev/AMCC/Client/Capture/Test/ReadSessionLogs/bin/linux-64-MTI-static-release-vi32/icc/ReadSessionLogs \
sessionLogs/2.16.840.1.113883.3.21.11160.28130.29114.23228447/ \
-storageManager $PWD/storageManager -mode Rec/Recognizer -author 2.16.840.1.113883.3.21.11160.28130.29114.23228447 \
-userSettings $PWD/storageManager/Settings/2.16.840.1.113883.3.21.11160.28130.29114.23228447_500.xc \
-server https://demo.mmodal.com -account demo -login dunderklumpen-doesnt-exist -password i-have-none \
-sva 1.0 -enroll 0 -testRecorder 0 -writeResultAudio 0 -restoreOriginalFeatureProps 0 -disableVadForTesting 0 \
-addWords none -resultType SegmentResult -fillerAdaptationEnabled 1 -asyncFillerAdaptationEnabled 0 -autoPunctLevel 1  \
-autoPunctInCtm 0 -cloudServers none -hybridMode 0 -addNoise none -noiseVolume 1 -noisePaddingInSecs 0 \
-checkAudioIds 0 -domain Radiology -extractSessionLogContent 0
```

---
Run some Hadoop commands
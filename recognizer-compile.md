clone the code: `hg clone ssh://scm//opt/hg/main/operations`

```
cd CdsRecoModes/
rm -r download
ant prepare
cd en-us
ant buildDicts
ant MtiRecognitionUS.Radiology_interactive_11_16kHz
## outputFile will go to ls ../compiledModes/MtiRecognitionUS/Radiology_Interactive_11_16khz_v7/Recognizer.xc

```
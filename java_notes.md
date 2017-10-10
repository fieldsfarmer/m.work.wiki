### Zip File

```
import java.util.zip.ZipInputStream;
import org.apache.commons.compress.archivers.zip.ZipArchiveInputStream;
```
The first one is not as good as the second one. One evidence is from [this ref](https://stackoverflow.com/questions/15521966/zipinputstream-getnextentry-returns-null-on-some-zip-files). Another one is from my own experience. 
However the second one is not pre-installed.



---
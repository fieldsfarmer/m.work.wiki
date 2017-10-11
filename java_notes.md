### Zip File
Tried many ways:
```
import org.apache.commons.compress.archivers.zip.ZipArchiveInputStream;
import java.util.zip.*;
FileInputStream fis = new FileInputStream(filename);

ZipArchiveInputStream zis = new ZipArchiveInputStream(new BufferedInputStream(fis));
ZipEntry entry = zis.getNextZipEntry();

ZipInputStream zis = new ZipInputStream(new BufferedInputStream(fis));
```
It turns out that only the following is working:
```
FileInputStream fis = new FileInputStream(path);
GZIPInputStream zis = new GZIPInputStream(fis);
```
---
### Run java with downloaded packages
You'd better put your code into the downloaded folder. For example, if in your code `import org.apache.commons.compress.archivers.zip.ZipArchiveInputStream;`, and the downloaded folder is: `commons-compress-1.14-src/src/main/java/org/...`. You need to put your code to the directory: `commons-compress-1.14-src/src/main/java/org/`
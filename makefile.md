googletest using gtest_filter

```
-cd ../test/run && ../../lib/linux/$(CONFIG)/test/$(CONF.CC)/UnitTest --gtest_filter=RejectionModelModelerFeature* --gtest_output=xml:../../lib/linux/$(CONFIG)/test/$(CONF.CC)/report/UnitTest.xml && touch ../../lib/linux/$(CONFIG)/test/$(CONF.CC)/UnitTest.success
```
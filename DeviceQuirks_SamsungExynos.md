# Samsung Exynos Quirks

[See labelled bugs.](https://github.com/google/oboe/issues?q=+is%3Aissue+label%3ASamsung+)

### Corrupt Input on S20 for AAudio MMAP [#892](https://github.com/google/oboe/issues/892)

* Android version(s): 10
* Android device(s): Samsung S20 Ultra 5G
* This was fixed One UI 2.5 update.  QuirksManager disables MMAP when earlier versions detected.
* This may be related to [#1229](https://github.com/google/oboe/issues/1229)
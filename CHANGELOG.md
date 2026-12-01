# Changelog

Fork of [kukIux/ServiceHiderZygisk](https://github.com/kukIux/ServiceHiderZygisk).

## v1.1

- Module description no longer mentions LSPosed. ZygoteLoader copies `module.prop`
  into every target app's heap, and Duck Detector's LSPosed heap scan matched the word
  there ("Heap residual" in `dalvik-main space` and `dalvik-zygote space`).
- Targets only the listed packages (Duck Detector, chunqiu native check, Disclosure).
  Upstream's install step that added every third-party app is dropped.
- Adds `updateJson` and tag-driven releases.

`os` is a required array field that specifies which operating systems the sample can be built and run. Supported array elements are:

* "linux"
* "windows"
* "darwin" (for macOS)

The os field in your sample.json file should have a format similar to the following:

```JSON
"os": ["linux", "windows", "darwin"]
```
### `"builder"`

The optional `"builder"` attribute indicates the preferred builder. The
default builder is `"cmake"` and applies if the the `"builder"` attribute is
not provided, the content of the "builder" array is not recognized or the
conditions needed to satisfy the specified builder(s) are not satisfied (e.g.,
"ide" specified but no IDE project files are found, etc.). More than one
"builder" can be specified in the "builder" array; the order of the array
elements is important, as the samples browsers will evaluate the list of
provided builders in the order presented by the array.

> **NOTE:** If a builder is specified in the "builder" array without the
  corresponding build files needed to build the sample, that builder will be
  ignored by the sample browser.

An `"ide"` builder value means the sample contains IDE-specific project files
that will be imported into the IDE and used to perform and manage the build
(e.g., a Visual Studio solution file or an Eclipse project file is included in
the root of the sample).

> **NOTE:** Only the Visual Studio sample browser checks for and imports
  project and solution files. Neither the Eclipse sample browser nor the VSCode
  sample browser support importing project files. They will, however, import 
  cmake and make projects.

Specifying `"make"` means the sample includes a `Makefile` or `makefile` in
the sample's root folder.

> **NOTE:** Makefile samples are not supported on Windows systems, at this
  time, due to the difficulty insuring that your makefile will work properly
  with `nmake` on Windows and with `make` on Linux and macOS systems.

Specifying `"cmake"` (the default builder) means this is a CMake-managed
project and there is a `CMakeLists.txt` file in the root of the sample. Naming
`"cmake"` as the default builder means that even if a CMakeLists.txt file is
not provided in the sample's root folder, the sample browser will still
attempt to create a CMake project, but it will likely not be buildable.

Specifying `"cli"` _anywhere_ in the "builder" array list makes the sample
visible only in the oneapi-cli tool (the CLI sample browser) and Visual Studio
Code; meaning the IDE sample browsers (Visual Studio and Eclipse) will ignore
the sample and will not display it in their list of available samples.

> **NOTE:** See the examples at the beginning of this page for typical usage.
  For a more detailed description, see the `"builder"` section of the [Sample
  Browser Behavior](./Sample-Browser#builder) wiki page.

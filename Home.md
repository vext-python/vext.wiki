List of packages that can't be installed with 'pip install xxx'

- note this doc needs some cleanup.

Audio
-----

| Library       | Notes                                |
|---------------|--------------------------------------|
| aubio         |                                      |
| pyaudio       | Recommend moving code to Pysoundcard |

Graphics
--------

| Library                          | Notes                               | 
|----------------------------------|-------------------------------------|
| [pyformex](http://pyformex.org/) | Error: "No module named commands"   |


GUI
---

Vext supported GUI Packages:

| Library  | vext package  | Description                       |
| -------- | ------------- |-----------------------------------|
| Gtk3     | vext.gi       | Gtk 3 and Associated libs         |
| PyGtk    | vext.pygtk    | Gtk 2 (PyGtk) and Associated libs |
| Qt4      | vext.pyqt4*   | Qt 4 - experimental               |
| Wx       | vext.wx*      | Wx - experimental                 |

To use these libraries, install relevant libraries to the system python,
then in the virtualenv use install the vext package, e.g.:

```pip install vext.gi```
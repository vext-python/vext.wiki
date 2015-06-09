Welcome to the vext wiki!

List of packages that can't be installed with 'pip install xxx'

- note this doc needs some cleanup.

Audio
-----

| Library       | Info
|---------------|--------------------------------------|
| aubio         |                                      |
| pyaudio       | Recommend moving code to Pysoundcard |

Graphics
--------

| Library                          | Error(s)                     |
|----------------------------------|------------------------------|
| [pyformex](http://pyformex.org/) | "No module named commands"   |


GUI
---

The following are supported:

| Library  | vext package  | Description                       | How to install          |
| -------- | ------------- |-----------------------------------|-------------------------|
| py.gi    | vext.gi       | Gtk 3 and Associated libs         | pip install vext.gi     |
| py.pygtk | vext.pygtk    | Gtk 2 (PyGtk) and Associated libs | pip install vext.pygtk  |
| py.pyqt4 | vext.pyqt4*   | Qt 4 - experimental               | from source             |
| py.wx    | vext.wx*      | Wx - experimental                 | from source             |


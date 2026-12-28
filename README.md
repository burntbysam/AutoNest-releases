# AutoNest

AutoNest nests sheet metal parts for one TRUMPF TruPunch 1000. It takes DXFs and quantities, and writes nested sheets (.TMT) that TruTops Boost opens with **Import and summarize**.

**It is made for one machine: its tools, its tool numbers and where its clamps sit. On any other machine its sheets can crash the head into a clamp.**

**Proven so far:** Boost has imported and posted one of its sheets, hit for hit as written. That was before the order of the scrap cuts was changed. None has been cut on the machine yet. So take every step below, the dry run and the single sheet too.

This page holds the program and how to use it. Nothing else is published here.

## Download

**[AutoNest.exe](https://github.com/burntbysam/AutoNest-releases/releases/download/windows-latest-build/AutoNest.exe)** (Windows, one file). The [release page](https://github.com/burntbysam/AutoNest-releases/releases/tag/windows-latest-build) lists its version, size and SHA-256.

There is nothing to install, and it needs no admin rights. Put the file in a folder of your own, for example on the desktop, and double-click it. It takes some seconds until its window opens.

The file is not signed, so the first time Windows warns twice. When Edge says that it is not commonly downloaded, point at the download and click **...**, **Keep**, **Show more**, **Keep anyway**. When Windows says "Windows protected your PC", click **More info**, then **Run anyway**.

## Using it

1. **Only once on every PC:** drop in any .LST that Boost posted for a job with part numbers on it. AutoNest reads from it where Boost keeps the template of its letters. At the bottom of the page you can see that place and change it.
2. Drop in the DXFs, one by one or a whole folder, and type the quantities: pieces for the whole job. Parts lists (.csv) fill them in. You can drop several. When a part is in more than one, the page asks what counts: all of them together, only the ones you check, or a number you type. Every number can still be changed by hand. A list has the name of the DXF without .dxf and a whole number on each line, nothing else, and may begin with the line `part,quantity`.
3. Type a job name, choose the thickness, and press **Nest**. It takes about a minute. Every sheet is read back and checked. When anything is wrong, nothing is written, and the page says why.
4. In Boost, use **Import and summarize** with the sheets it names and no others. Do not click BOOST or Optimize. Create the job, simulate it and post it.
5. Drop the posted .LST at the bottom of the page. AutoNest compares it with its sheets, hit for hit. Do not run a job that is different.
6. Do a dry run, punch one sheet, and measure it.

The sheets of each job lie in a folder of their own, in **AutoNest** under Documents.

Aluminium of 0.125 and 0.1875 in, on sheets of 120 x 60 in. Parts with shapes it has no proven cuts for are refused, with the reason.

## Updates

When AutoNest starts, it looks here for a newer version and offers **Update now**. A new version only takes the place of the old one when its checksum is right, it has passed its own self-test on that PC, and its window has opened. Otherwise the one you have stays. While it updates, which takes about a minute, nothing can be nested, and only one window of AutoNest may be open.

## When something goes wrong

- The page says what is wrong and what to do about it. When it does not, take a picture of it for whoever looks after AutoNest.
- AutoNest runs on the PC alone. It uses the network only to look for updates on this page.
- Its settings are in `%APPDATA%\AutoNest`.

## Third-party software

AutoNest.exe contains the open-source software below. The licences are in the folder [licenses](licenses).

- [GEOS](https://libgeos.org), inside [Shapely](https://shapely.readthedocs.io) 2.2.0, under the GNU Lesser General Public License 2.1. Its source: <https://github.com/libgeos/geos>
- [Python](https://www.python.org) 3.12, [NumPy](https://numpy.org) 2.5.5, [Shapely](https://github.com/shapely/shapely) 2.2.0, [ezdxf](https://ezdxf.mozman.at) 1.4.5, [Matplotlib](https://matplotlib.org) 3.11.2, [Pillow](https://python-pillow.org) 13.0.0, [fontTools](https://github.com/fonttools/fonttools) 4.69.1, [ContourPy](https://github.com/contourpy/contourpy) 1.4.0, [Kiwi](https://github.com/nucleic/kiwi) 1.5.1, [Cycler](https://github.com/matplotlib/cycler) 0.12.1, [pyparsing](https://github.com/pyparsing/pyparsing) 3.3.4, [python-dateutil](https://github.com/dateutil/dateutil) 4.0.0, [packaging](https://github.com/pypa/packaging) 26.4, [typing_extensions](https://github.com/python/typing_extensions) 4.16.0
- packed with [PyInstaller](https://pyinstaller.org) 6.22.3

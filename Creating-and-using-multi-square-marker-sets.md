# Introduction

In artoolkitX, pictorial or barcode markers can be combined in a multi-marker set. This is a grouping of markers which are able to move as a group, but individual markers in the group cannot move (e.g. the markers are grouped on a single printed surface, or on the sides of a cube). Multi-markers offer improved tracking robustness and accuracy.

## Requirements
* Each individual marker must conform to the normal tracking requirements.
* Markers can be different sizes, but the border (as a proportion of the marker size) must be the same for all markers.
* The markers must be fixed in position relative to each other. They may only move as a group.
* Markers need not lie in the same surface, but can occupy any position and orientation; e.g. on sides of a cube.
* For 2D barcode (matrix) markers, all markers must be from the same set (i.e. same matrix code size and error correction type).

## Recommendations
* Use 2D barcode (matrix) markers. This will offer best performance and robustness.
* If you have to use pictorial (template) markers, limit the total number of markers to a few.
* While it is possible to mix barcode and pictorial markers, this is not recommended, as it increases the marker identification error rate and reduces overall performance because of the two-pass detection.

## Robust estimation

Use of multi-marker mode enables _robust_ pose estimation with square markers -- a feature otherwise only available with NFT or 2D texture tracking.

# Creating a multi-marker set

The easiest and recommended way to create a multi-marker set is to use the genMarkerSet tool. This tool handles the case when all markers lie on the same flat surface. It takes a JPEG image of the entire surface, and allows point-and-click extraction of markers from the surface. While it treats all identified markers as pictorial markers (and saves pattern files for them), you can also use it for barcode markers by post-editing the generated multi-marker set, replacing the pattern file names with barcode numbers, and discarding the pattern files themselves.

```
./artoolkitx_genMarkerSet 
Usage: ./artoolkitx_genMarkerSet [options] <filename>

Where <filename> is path to a JPEG or iset file.

Options:
  --pattRatio f: Specify the proportion of the marker width/height, occupied
             by the marker pattern. Range (0.0 - 1.0) (not inclusive).
             (I.e. 1.0 - 2*borderSize). Default value is 0.5.
  --borderSize f: DEPRECATED specify the width of the pattern border, as a
             percentage of the marker width. Range (0.0 - 0.5) (not inclusive).
             (I.e. (1.0 - pattRatio)/2). Default value is 0.25.
  -border=f: Alternate syntax for --borderSize f.
  --pattSize n: Specify the number of rows and columns in the pattern space
             for template (pictorial) markers.
             Default value 16 (required for compatibility with ARToolKit prior
             to version 5.2). Range is [16, 64] (inclusive).
  --pattCountMax n: Specify the maximum number of template (pictorial) markers
             that may be loaded for use in a single matching pass.
             Default value 50. Must be > 0.
  --labelingMode AR_LABELING_BLACK_REGION|AR_LABELING_WHITE_REGION
  -dpi=f:    Override embedded JPEG DPI value.
  --version: Print artoolkitX version and exit.
  -loglevel=l: Set the log level to l, where l is one of DEBUG INFO WARN ERROR.
  -h -help --help: show this message
```

# Multimarker Configuration
Multimarkers are usually specified to the system by use of a multimarker configuration file. This is a plain text file with a structure which sets out the number of markers, their barcode IDs or pattern file names, and their relationship to a common shared coordinate system origin.

A multimarker configuration file is structured as follows:

-   Lines beginning with a \# character are treated as comments and ignored.
-   Blank lines are ignored. Blank lines do not play any part in the configuration structure.
-   The first non-blank/comment line in the file must be a single integer specifying the number of markers to be read from the multimarker configuration file. (This will usually be the actual number of markers in the set.)
-   Each five subsequent non-blank/comment lines specify a single marker in the set,
    -   The first line of each marker specification is either an integer greater than or equal to 0 (if using barcode markers) or the path to a pictorial (template) marker pattern file, expressed relative to this multimarker configuration.
    -   The next line specifies the size of this marker. Usually this will be the width of the outer border in millimeters. (Multiply inches by 25.4 to get millimeters).
    -   The last three lines of the marker specification are the first three rows of a standard 4x4 homogenous coordinate transform matrix (in row-major order). This transform is from the combined multimarker set's coordinate system origin to the origin of this marker. More information on this transform is set out below.

## Example

artoolkitX is supplied with a multimarker example, in the form of a cube.

![Cube multimarker example](images/example_multimarker_cube.jpg)

    PDF files you can print out for the marker set used in this example can be found in the files `Documentation/Square multi-marker set images/cube00-05-4x4_BCH_13_5_5-a4.pdf` or `Documentation/Square multi-marker set images/cube00-05-4x4_BCH_13_5_5-letter.pdf`. If you print on ISO A4 size, choose the PDF with "A4" in the name, or if you print on US Letter size paper, choose the PDF with "Letter" in the name.

If we examine the first marker definition in the example multimarker set, we see these lines:
<pre>
    \#marker 1
    00
    40.0
    1.0000  0.0000  0.0000    0.0000
    0.0000  1.0000  0.0000    0.0000
    0.0000  0.0000  1.0000    0.0000
</pre>

Following the above guide, we see that this uses barcode pattern 0 and the marker is 40 mm wide. The transformation matrix is the identity matrix, i.e. marker 0's origin is co-located with the origin of the multimarker set, and the axes are co-aligned.

## Transformation Matrices for Markers in a Set
If we consider the transformation matrix of individual markers, the first three columns are a rotation matrix which represent the rotation of the marker with respect to the origin of the multimarker set. This is the standard 3x3 rotation matrix familiar in computer graphics or linear algebra. The fourth column is the offset from the origin of the multimarker set to the origin (the centre) of this the individual marker.

So for example, if marker 0 in the example was rotated by angle theta about the X axis then the matrix would change to:
<pre>
    1.0000 0.0000 0.0000 0.0000
    0.0000 cos(theta) -sin(theta) 0.0000
    0.0000 sin(theta) cos(theta) 0.0000
</pre>

As a further example, consider marker 01 in the cube example. Its definition is:
<pre>
    \#marker 2
    01
    40.0
    1.0000  0.0000  0.0000    0.0000
    0.0000  0.0000  1.0000   30.0000
    0.0000 -1.0000  0.0000  -30.0000
</pre>

This tells us that the origin of marker 01 is offset +30 mm in the direction of the multimarker set's y axis, and -30 mm in the direction of the multimarker set's z axis. Finally, it is rotated by -90 degrees (in a right-hand sense) around the multimarker set's positive x axis.

### A Mathematical Explanation
Let `R[1-0]` be a 4x4 matrix where the first three rows are the values specified in configuration file, and the fourth row is the row vector `{0, 0, 0, 1}`. Then when `R[1-0]` is applied to a point vector in the marker coordinate system `p[1]`, it transforms it into a point vector expressed in the multimarker coordinate system `p[0]`, i.e. `p[0] = R[1-0] • p[1]` (where • is the normal matrix multiplication operator).

### A Visual Explanation
In the image below, the red arrows denote the x, y and z axes of the multimarker coordinate system, aligned with marker 0. The blue arrows denote unit vectors `n̂`, `ô` and `â`, aligned with the `x`, `y`, and `z` axes of the marker 1 coordinate system. The green arrow denotes `p`, a vector extending from the origin of the multimarker coordinate system to the origin of of the marker 1 coordinate system. The transform matrix for marker 1 can then be considered 4 column vectors expressing the projection of `n̂`, `ô`, `â` and `p` onto `x`, `y`, and `z`.

The matrix is thus:
<pre>
    n[x] o[x] a[x] p[x]
    n[y] o[y] a[y] p[y]
    n[z] o[z] a[z] p[z]
</pre>

Compare this to the example above, and it can be seen that for marker 01 on the cube, `n̂` is aligned with the `x` axis (no change), `ô` points completely in the direction of `-z`, and `â` points completely in the direction of `+y`.

![Cube marker axes](images/cube_marker_axes.png)

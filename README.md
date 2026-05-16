# 3D Grid Graph Palette Coloring and Verification Tool

An interactive web-based tool for constructing, coloring, visualizing, and verifying edge colorings of three-dimensional grid graphs of the form

\[
G(l,m,n)=P_l \square P_m \square P_n.
\]

This program was developed as a supporting computational and visualization tool for the bachelor's thesis:

**“On the Palette Index of a Graph”**

The main goal of the tool is to apply the coloring construction described in the thesis, visualize the resulting edge coloring, check whether the coloring is proper, and compute the distinct vertex palettes appearing in the graph.

---

## Overview

The program works with grid graphs

\[
G(l,m,n)=P_l \square P_m \square P_n,
\]

where each vertex is represented by a coordinate triple

\[
(i,j,k),
\qquad
0\le i\le l-1,\quad
0\le j\le m-1,\quad
0\le k\le n-1.
\]

The program constructs the graph, colors its edges according to predefined coloring rules, visualizes the coloring, and verifies the palette-related properties of the coloring.

It is especially designed for studying the palette index of three-dimensional grid graphs.

---

## Main Purpose

The tool is intended to support the theoretical construction used in the thesis.

It can be used to:

- construct the graph \(G(l,m,n)\);
- color the edges of the graph;
- visualize the resulting coloring;
- inspect the graph layer by layer;
- display edges between neighboring layers;
- compute the palette of each vertex;
- compute all distinct vertex palettes;
- verify whether the coloring is a proper edge coloring;
- check whether the number of distinct palettes is at most \(8\) in the considered cases.

The program is not meant to replace the theoretical proof.  
Instead, it supports the proof by performing finite computational verification and by making the coloring visually understandable.

---

## Mathematical Background

Let \(G=(V,E)\) be a finite simple graph.

A proper edge coloring of \(G\) is a mapping

\[
\varphi:E(G)\to C,
\]

where \(C\) is a set of colors, such that any two adjacent edges receive different colors.

For a vertex \(v\in V(G)\), the palette of \(v\) with respect to \(\varphi\) is defined as

\[
P_\varphi(v)=\{\varphi(e): e \text{ is incident to } v\}.
\]

The palette index of \(G\) is the minimum possible number of distinct vertex palettes over all proper edge colorings of \(G\).

In the thesis, the main object of study is the family of three-dimensional grid graphs

\[
G(l,m,n)=P_l \square P_m \square P_n.
\]

The program implements and visualizes the coloring construction used for this family.

---

## Coordinate System

The program uses zero-based indexing.

A vertex of \(G(l,m,n)\) is represented as

\[
(i,j,k),
\]

where

\[
0\le i\le l-1,\qquad
0\le j\le m-1,\qquad
0\le k\le n-1.
\]

Two vertices are adjacent if they differ in exactly one coordinate and that difference is equal to \(1\).

Therefore, the edges of the graph naturally split into three directions:

- \(x\)-direction edges;
- \(y\)-direction edges;
- \(z\)-direction edges.

---

## Coloring Rules

The edge coloring depends on the direction of the edge.

### \(x\)-direction edges

An \(x\)-direction edge has the form

\[
(i,j,k)(i+1,j,k).
\]

Its color is determined using the \(X\) table.

### \(y\)-direction edges

A \(y\)-direction edge has the form

\[
(i,j,k)(i,j+1,k).
\]

Its color is determined using the \(Y\) table.

### \(z\)-direction edges

A \(z\)-direction edge has the form

\[
(i,j,k)(i,j,k+1).
\]

Its color is determined using the \(Z\) tables.

For \(z\)-direction edges, the program also distinguishes whether the edge is:

- a lower edge;
- an upper edge;
- an internal edge.

This is done using the value \(ktag(k,n)\).

---

## Positional Classes

The coloring depends on the positional class of a coordinate.

For a coordinate \(t\) on an axis of length \(d\), the positional class is denoted by

\[
cls(t,d).
\]

The function \(cls(t,d)\) classifies the coordinate \(t\) as follows:

- \(L\), if \(t=0\);
- \(R\), if \(t=d-1\);
- \(A\), if \(t\) is an internal odd coordinate;
- \(B\), if \(t\) is an internal even coordinate.

Thus, \(cls(t,d)\) records whether a coordinate is located at the left boundary, the right boundary, or in one of the two alternating internal classes.

---

## Visualization Features

The program provides several visualization modes that help understand the coloring construction.

The user can:

- view the whole graph;
- view a selected layer;
- view a layer together with the edges connecting it to the next layer;
- inspect edge colors;
- inspect vertex palettes;
- compare palettes of different vertices;
- observe how the coloring changes from one layer to another.

These visualization options are useful because three-dimensional grid graphs can be difficult to understand from formulas and tables alone.

---

## Layer-by-Layer View

The graph \(G(l,m,n)\) can be viewed as a sequence of two-dimensional layers.

The program allows the user to inspect such layers separately.

This is useful for understanding:

- how the coloring behaves inside a fixed layer;
- how adjacent layers are connected;
- how \(z\)-direction edges are colored;
- how lower, upper, and internal \(z\)-edges differ;
- how the palette structure appears locally.

Layer visualization is especially helpful when studying large grid graphs, where displaying the whole graph at once may be difficult to interpret.

---

## Vertex Palette Inspection

For every vertex \(v\), the program computes the palette

\[
P_\varphi(v).
\]

This allows the user to inspect exactly which colors appear around a selected vertex.

This feature is important because the palette index problem is concerned not only with edge colors, but with the number of distinct palettes that appear at the vertices.

The program also computes the full set of distinct palettes appearing in the graph.

---

## Proper Edge Coloring Verification

The program checks whether the coloring is proper.

For each vertex, it collects the colors of all incident edges and verifies that no color is repeated.

If no repeated color appears at any vertex, then the coloring is a proper edge coloring.

This check directly corresponds to the definition of a proper edge coloring.

---

## Distinct Palette Verification

After computing all vertex palettes, the program determines the number of distinct palettes.

For the coloring construction considered in the thesis, the expected result in the main cases is that the number of distinct palettes does not exceed

\[
8.
\]

The program verifies this property for the finite test cases used in the thesis.

---

## Low-Dimensional Visualization

Although the main theoretical result concerns three-dimensional grid graphs, the program can also visualize lower-dimensional cases.

If one of the dimensions is equal to \(1\), then the graph becomes a two-dimensional grid graph.

For example,

\[
G(l,m,1)\cong P_l \square P_m.
\]

If two of the dimensions are equal to \(1\), then the graph becomes a path graph.

For example,

\[
G(l,1,1)\cong P_l.
\]

These cases are included as additional visualization options.

They are useful for understanding how the coloring behaves in simpler structures.

However, the main theorem of the thesis concerns three-dimensional grid graphs with odd dimensions at least \(3\).

---

## Cases With a Dimension Equal to 3

If one of the dimensions is equal to \(3\), but the graph is not \(G(3,3,3)\), then at least one of the remaining dimensions is at least \(5\).

In that case, the axes can be reordered so that a dimension of length at least \(5\) becomes the \(z\)-direction.

After this reordering, the same \(X,Y,Z\) coloring tables are used.

No additional coloring tables are introduced.

For example,

\[
G(3,5,3)
\]

can be viewed as a graph isomorphic to

\[
G(3,3,5)
\]

using the coordinate transformation

\[
(a,b,c)\mapsto(a,c,b).
\]

After this transformation:

- the original first direction remains the \(x\)-direction;
- the original second direction becomes the \(z\)-direction;
- the original third direction becomes the \(y\)-direction.

Therefore, the same coloring rules can be applied in the reordered coordinate system.

---

## Special Case: \(G(3,3,3)\)

The graph

\[
G(3,3,3)
\]

is treated separately.

Since none of its dimensions is at least \(5\), it cannot be handled by the same axis-reordering argument.

For this reason, the program uses a separately defined coloring for \(G(3,3,3)\).

The program verifies that this coloring is proper and produces \(8\) distinct vertex palettes.

---

## How to Use

1. Open the main program file in a web browser.
2. Enter the values of \(l\), \(m\), and \(n\).
3. Construct the graph.
4. Apply the coloring.
5. Use the visualization tools to inspect:
   - the whole graph;
   - individual layers;
   - edges between layers;
   - edge colors;
   - vertex palettes.
6. Run the verification.
7. Check:
   - whether the coloring is proper;
   - how many distinct palettes appear;
   - which palettes appear in the graph.

---

## Example

For the graph

\[
G(5,5,5),
\]

the program constructs the three-dimensional grid graph, applies the coloring rules, and computes all vertex palettes.

The verification confirms that the coloring is proper and that the number of distinct vertex palettes does not exceed \(8\).

---

## Program Output

Depending on the interface, the program may display:

- the constructed graph;
- the colored edges;
- selected layers;
- edges between layers;
- the palette of a selected vertex;
- the list of all distinct palettes;
- the number of distinct palettes;
- whether the coloring is proper.

---

## Files

The repository contains the following main files:

```text
grid3d_palette_coloring_verifier.html
README.md

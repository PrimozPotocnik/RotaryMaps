# Census by genus: description of the GAP package

This is a short description of the GAP code that imports the database of all rotary maps (orientable regular, non-orientable regular and chiral) of genus between 2 and 1501 (for the orientable maps) and between 3 and 1502 (for the non-orientable maps). Regular maps are also called fully regular or reflexible; the latter word is used in the names of some of the files and functions.

The maps are the same as in the Magma package, and the package reads the same txt files. The functions have the same names as in the Magma package, and they return the same values. No other package of GAP is needed. The code was tested with GAP 4.12.

**Warning.** The txt files of the package are read line by line by the GAP code. They must not be changed, renamed, or opened and saved again by another program (such as a spreadsheet program or a text editor). To work with the data outside GAP, use the Excel spreadsheet from the web page, or a copy of these files.

## How to use the package

Unzip the package and keep all of its files in the same folder. Then read one or more of the three files ``Import...g`` in GAP, for example with

```
gap> Read("RotaryMapsByGenusGAP/ImportOrientableReflexibleMapsGenus1501.g");
```

if GAP was started in the folder that contains the folder RotaryMapsByGenusGAP (otherwise the full path of the file has to be given). The three files can be read independently of each other, and each of them takes less than a second. The file FPToPermMap.g is read automatically.

The group of a map is returned as a finitely presented group. For most computations with this group, one should first turn it into a permutation group by the following function, which is available after reading any of the three files:

* ``FPToPermMap(G)``

  For the group G of a map, returns a list whose first element is a permutation group P isomorphic to G, and whose other elements are the images of the generators of G in P (that is, the images of R, S and T for a regular map, and of R and S for a chiral map), which generate P. The group P acts regularly, and thus its degree is equal to the order of G. For most maps, this takes a fraction of a second, but for a small number of them it may take up to a few minutes.

Here is an example with the Klein quartic:

```
gap> NumberOfReflexibleOrientableMapsOfGenus(3);
20
gap> TypeOfReflexibleOrientableMap("R3.1");
[ 3, 7, 8 ]
gap> G := OrientableReflexibleMapOfName("R3.1");
<fp group on the generators [ R, S, T ]>
gap> RelatorsOfFpGroup(G);
[ T^2, R^-3, (R*S)^2, (R*T)^2, (S*T)^2, S^-7, (R*S^-2)^4 ]
gap> L := FPToPermMap(G);;
gap> P := L[1];; R := L[2];; S := L[3];; T := L[4];;
gap> Size(P); Order(R); Order(S); R^T = R^-1;
336
3
7
true
```

The packages of chiral maps by genus and by the number of edges contain functions with the same names (such as ``GenusOfChiralMap``), and so only one of these two packages should be used in the same GAP session.

## Regular orientable maps

* ``Read("ImportOrientableReflexibleMapsGenus1501.g");``

  Requires also: OrientableReflexibleGenus1501-rels.txt, OrientableReflexibleGenus1501-data.txt, FPToPermMap.g

  Loads the regular maps on orientable surfaces of genus $g, 2\le g \le 1501$.
  The following commands become available after loading:

  * ``OrientableReflexibleMapOfName(ID)``

     For ID being one of the names of an orientable regular map (such as "R14.12"),
     constructs a finitely presented group on 3 generators R, S and T, with T inverting R and S.
     Here R is interpreted as a rotation around a face and S as a rotation around an incident vertex.
     If "\*" is added to the ID, then the dual is returned.

  * ``IDsOfReflexibleOrientableMapsOfGenus(g)``

     For an integer $g$ with $2 \le g \le 1501$, returns the IDs of all orientable regular maps of genus $g$,
     including the IDs that end with "\*". When these IDs are passed to OrientableReflexibleMapOfName(ID),
     all maps of that genus are returned (including the duals). The IDs have the form "R\<g>.\<k>" where
     g is the genus of the map and k is the index of that map within all maps of that genus (up to duals). The ID of the dual of the map "R\<g>.\<k>" is denoted by "R\<g>.\<k>\*".

  * ``NumberOfReflexibleOrientableMapsOfGenus(g)``

     Returns the number of orientable regular maps of genus $g$, for $2 \le g \le 1501$. A map and its dual are counted separately (unless they are isomorphic).

  * ``GenusOfReflexibleOrientableMap(ID)``

     For ID being one of the names of an orientable regular map (such as "R14.12"), returns the genus of that map.

  * ``TypeOfReflexibleOrientableMap(ID)``

     Returns the triple [p,q,r] where p is the face-length, q is the valency and r is the length
     of the Petrie walk.

  * ``NumberOfVerticesOfReflexibleOrientableMap(ID)``

     Returns the number of vertices of the map with the name ID.

  * ``NumberOfEdgesOfReflexibleOrientableMap(ID)``

     Returns the number of edges of the map with the name ID.

  * ``NumberOfFacesOfReflexibleOrientableMap(ID)``

     Returns the number of faces of the map with the name ID.

  * ``MultiplicityOfReflexibleOrientableMap(ID)``

     Returns the pair [mV,mF] where mV is the vertex-multiplicity (i.e. the number of edges
     between two adjacent vertices) and mF is mV in the dual (that is, the number of edges shared by
     two adjacent faces).

  * ``WilsonInvarianceOfReflexibleOrientableMap(ID)``

     Returns one of the strings "I", "I+D", "I+P", "I+DPD", "I+DP+PD", "All",
     meaning that the map with the name ID is invariant, respectively, under the identity only,
     the duality, the Petrie duality, the opposite operation, the compositions of the duality and the Petrie duality,
     or all of the Wilson operations on the maps.

  * ``SizeOfHoleClassOfReflexibleOrientableMap(ID)``

     Returns the number of maps that are a j-hole of the map with the name ID for some j coprime to the valency.

## Regular non-orientable maps

* ``Read("ImportNonOrientableMapsGenus1502.g");``

   Requires also: NonorientableGenus1502-rels.txt, NonorientableGenus1502-data.txt, FPToPermMap.g

   Loads the regular maps on non-orientable surfaces of genus $g, 3\le g \le 1502$.
   The following commands become available after loading:

  * ``NonOrientableMapOfName(ID)``

     For ID being one of the names of a non-orientable regular map (such as "N64.4"),
     constructs a finitely presented group on 3 generators R, S and T, with T inverting R and S,
     R rotating around a face and S rotating around a vertex.
     If "\*" is added to the ID, then the dual is returned.

  * ``IDsOfNonOrientableMapsOfGenus(g)``

     For a positive integer g > 2, returns the IDs of all non-orientable regular maps of genus g,
     including the IDs that end with "\*". When these IDs are passed to NonOrientableMapOfName(ID),
     all maps of that genus are returned (including the duals).

  * ``NumberOfNonOrientableMapsOfGenus(g)``

     Returns the number of non-orientable regular maps of genus g. A map and its dual are counted separately (unless they are isomorphic).

  * ``GenusOfNonOrientableMap(ID)``

     Returns the genus of the non-orientable regular map with the name ID.

  * ``TypeOfNonOrientableMap(ID)``

     Returns the triple [p,q,r] where p is the face-length, q is the valency and r is the length
     of the Petrie walk.

  * ``NumberOfVerticesOfNonOrientableMap(ID)``

     Returns the number of vertices of the non-orientable regular map with the name ID.

  * ``NumberOfEdgesOfNonOrientableMap(ID)``

     Returns the number of edges of the non-orientable regular map with the name ID.

  * ``NumberOfFacesOfNonOrientableMap(ID)``

     Returns the number of faces of the non-orientable regular map with the name ID.

  * ``MultiplicityOfNonOrientableMap(ID)``

     Returns the pair [mV,mF] where mV is the vertex-multiplicity (i.e. the number of edges
     between two adjacent vertices) and mF is mV in the dual.

  * ``WilsonInvarianceOfNonOrientableMap(ID)``

     Returns one of the strings "I", "I+D", "I+P", "I+DPD", "I+DP+PD", "All",
     meaning that the map with the name ID is invariant, respectively, under the identity only,
     the duality, the Petrie duality, the opposite operation, the compositions of the duality and the Petrie duality,
     or all of the Wilson operations on the maps.

  * ``SizeOfHoleClassOfNonOrientableMap(ID)``

     Returns the number of maps that are a j-hole of the map with the name ID for some j coprime to the valency.

## Chiral maps

* ``Read("ImportChiralMapsGenus1501.g");``

   Requires also: ChiralGenus1501-rels.txt, ChiralGenus1501-data.txt, FPToPermMap.g

   Loads chiral rotary maps on orientable surfaces of genus $g, 2\le g \le 1501$.
   The following commands become available after loading:

  * ``ChiralMapOfName(ID)``

     Given the ID of a chiral map (such as "C10.2" or "C10.2\*"), returns a finitely presented group G
     generated by R:=G.1 and S:=G.2, where R is
     a rotation around a face and S is a rotation around an incident vertex.
     The symbol "\*" in the ID indicates that the map is the dual of the one
     whose ID has no "\*", and the letter "M" at the end of the ID indicates the mirror image of the map
     whose ID has no "M" (for example, "C10.2M" and "C10.2\*M").

  * ``IDsOfChiralMapsOfGenus(g)``

     For a given genus g, returns the IDs of all chiral maps of genus g, including the IDs of the duals and of the mirror images.

  * ``NumberOfChiralMapsOfGenus(g)``

     Returns the number of chiral maps of genus g. A map, its dual and their mirror images are counted separately (unless they are isomorphic).

  * ``GenusOfChiralMap(ID)``

     Returns the genus of the map with the name ID.

  * ``TypeOfChiralMap(ID)``

     Returns [p,q,r] of the map with the name ID.

  * ``NumberOfVerticesOfChiralMap(ID)``

     Returns the number of vertices of the map with the name ID.

  * ``NumberOfEdgesOfChiralMap(ID)``

     Returns the number of edges of the map with the name ID.

  * ``NumberOfFacesOfChiralMap(ID)``

     Returns the number of faces of the map with the name ID.

  * ``MultiplicityOfChiralMap(ID)``

     Returns the pair [mV,mF] where mV is the vertex-multiplicity (i.e. the number of edges
     between two adjacent vertices) and mF is mV in the dual.

  * ``WilsonInvarianceOfChiralMap(ID)``

     Returns one of the strings "I" (invariant only under the identity), "I+D" (isomorphic to the dual) and "I+MD" (isomorphic to the mirror image of the dual).

  * ``SizeOfHoleClassOfChiralMap(ID)``

     Returns the number of maps that are a j-hole of the map with the name ID for some j coprime to the valency.

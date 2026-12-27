# Census by genus: description of the columns

This is a description of the columns of the spreadsheet ByGenus\_2-1501.xlsx, which contains all orientable regular maps and all chiral maps of genus 2 to 1501, and all regular maps on non-orientable surfaces of genus 3 to 1502. A map, its dual and (chiral maps) their mirror images have only one row, that of the map with p &lt;= q. For the dual, exchange p and q, |V| and |F|, mV and mF, Pe and Tr, Op and iT; the columns with \* in their names are about the dual; all other columns are the same for the dual, or follow from it: every map in the columns Quot, Cover, ReflQuot, SmQuot and SmCov has to be replaced by its dual. "Y" means yes and "N" means no. The maps with one edge, which have genus 0 or 1, are in the sheet OneEdge.

A regular map is given by its automorphism group A = &lt;a,b,c&gt;, where a, b, c are involutions, ac = ca and a is not equal to c. Its vertices, edges and faces are the right cosets of &lt;b,c&gt;, &lt;a,c&gt; and &lt;a,b&gt;, two of them being incident if they intersect; R = ab is the rotation of a face and S = bc the rotation about a vertex, p = |R|, q = |S| and r = |abc|. A chiral map is given by its rotation group G = &lt;R,S&gt;. The dual map is (c,b,a), or (S,R) for a chiral map; the Petrie dual is (ac,b,c); the mirror image of a chiral map is (R^-1,S^-1). The operators in the column self are Du (dual), Pe (Petrie dual), Op = Du Pe Du = Pe Du Pe, Tr(M) = Pe(Du(M)) and iT(M) = Du(Pe(M)).

## Sheets Orientable and Nonorientable: regular maps

**``ID``**: The name of the map: Rg.k (orientable) or Ng.k (non-orientable), where g is the genus. A map and its dual have the same number k, and the dual is called Rg.k\* or Ng.k\*. They have only one row, that of the map with p &lt;= q, which has no mark; if p = q, one of the two was chosen. If the map is isomorphic to its dual (see the column self), there is no name with \*. Up to orientable genus 301 and non-orientable genus 602 these are the names in the lists by M. Conder. Within a genus the maps are ordered by (p,q). In a filter or search of Excel, type ~\* for the star, because \* alone stands for any text.

**``genus``**: The genus of the surface: 1 - chi/2 for an orientable map and 2 - chi for a non-orientable one.

**``chi``**: The Euler characteristic |V| - |E| + |F|.

**``p``**: The length of the faces (the valency of the dual). Always p &lt;= q.

**``q``**: The valency (the length of the faces of the dual).

**``r``**: The length of the Petrie walks. The maps with r &lt;= 2 are called degenerate.

**``|V|``**: The number of vertices (the number of faces of the dual).

**``|E|``**: The number of edges.

**``|F|``**: The number of faces (the number of vertices of the dual).

**``|A|``**: The order of the automorphism group A of the map: 4|E|. For an orientable map, the rotation group &lt;R,S&gt; has order 2|E|.

**``mV``**: The number of edges joining two adjacent vertices. For a map with one vertex, mV = q (every loop is counted twice).

**``mF``**: The number of edges shared by two adjacent faces, that is, mV of the dual map.

**``self``**: The Wilson operators, other than the identity, that map the map to an isomorphic one, joined by "+": none, Du, Pe, Op, Tr+iT or Du+Pe+Op+Tr+iT. For the dual, exchange Pe and Op.

**``|DuMi-class|``**: The number of maps in this row: 1 if the map is isomorphic to its dual, otherwise 2 (the map and its dual). The sum of this column is the number of maps in the sheet.

**``Pe``**: The Petrie dual (faces and Petrie walks exchanged; same vertices and edges). If the map is outside the range of the census, only its orientability and genus are given, for example R1537 or N1; the same holds for the next three columns.

**``Op``**: The opposite map: the dual of the Petrie dual of the dual (vertices and Petrie walks exchanged).

**``Tr``**: The triality Tr(M) = Pe(Du(M)): the Petrie dual of the dual. It is also the dual of the map in the column Op. For the dual of the map M in the column ID, the four columns Pe, Op, Tr, iT are the columns Tr, iT, Pe, Op of this row.

**``iT``**: The triality iT(M) = Du(Pe(M)), the inverse of Tr: the dual of the Petrie dual, that is, of the map in the column Pe.

**``Quot``** (only in the sheet Orientable): The non-orientable regular maps whose orientable double cover is this map (often none), separated by single spaces. If the map is isomorphic to its dual, only one of two dual maps is listed. For the dual map, replace every map in this column by its dual.

**``Cover``** (only in the sheet Nonorientable): The orientable double cover. It has 2|E| edges. For the dual map it is the dual of this map.

**``SmQuot``**: The direct smooth quotients: the quotients M/N by the minimal normal subgroups N of &lt;R,S&gt;, if M/N is a map of the same type {p,q} as M. Then M -&gt; M/N is an unbranched covering. Every map is listed once; the names are separated by single spaces. For a regular map only one of two mirror images is listed, since the other one is a quotient as well. If the map is isomorphic to its dual, only one of two dual maps is listed; if a chiral map is isomorphic to the mirror image of its dual, only one of a map and the mirror image of its dual. For the dual map, replace every map in this column by its dual.

**``SmCov``**: The direct smooth covers in the range of the census (orientable genus at most 1501, non-orientable genus at most 1502): the maps that have this map as a direct smooth quotient. An empty cell does not mean that there are no covers of larger genus. For a regular map only one of two mirror images is listed, since the other one is a cover as well. If the map is isomorphic to its dual, only one of two dual maps is listed; if a chiral map is isomorphic to the mirror image of its dual, only one of a map and the mirror image of its dual. For the dual map, replace every map in this column by its dual.

**``plt``**: "Y" if the map is polytopal: no vertex appears more than once on the boundary walk of a face. Equivalently, the intersection of &lt;a,b&gt; and &lt;b,c&gt; is &lt;b&gt;.

**``plh``**: "Y" if the map is polyhedral: the skeleton has no loops and no parallel edges, every face is bounded by a cycle, and any two distinct faces meet in the empty set, in a single vertex, or in a single edge with its two end-vertices.

**``CayA``**: "Y" if the automorphism group A has a subgroup acting regularly on the vertices of the map.

**``CayA*``**: CayA for the dual map: "Y" if A has a subgroup acting regularly on the faces of the map.

**``CayA+``** (only in the sheet Orientable): "Y" if the rotation group &lt;R,S&gt; has a subgroup acting regularly on the vertices of the map.

**``CayA+*``** (only in the sheet Orientable): CayA+ for the dual map: "Y" if &lt;R,S&gt; has a subgroup acting regularly on the faces of the map.

**``Ind``**: The number of automorphisms of the skeleton (as a simple graph) divided by the number of those that are induced by automorphisms of the map, as a product of prime powers, for example 2^4\*3\*7.

**``Ind*``**: Ind for the dual map.

**``Sk``**: The skeleton Sk(n;i)^m: the simple graph Sk(n;i) with every edge replaced by m parallel edges, where ^1 is omitted. For a map with one vertex: Sk(1;1)^m, where m = |E| is the number of loops. Two maps have the same entry if and only if their skeletons are isomorphic. If Sk(n;i) is the simple graph of a skeleton with at most 3000 edges, it has the same name in the census of the skeletons; the other graphs have larger numbers i, and some numbers do not occur in this file.

**``SkName``**: One name of the skeleton: a name of the simple graph Sk(n;i), for example Petersen, K\_{4,4} or {4,4}\_{3,2}, followed by ^{m} if the multiplicity m is larger than 1: C\_4^{3} is the cycle C\_4 with every edge replaced by 3 parallel edges (not a power of the cycle), and K\_1^{4} is one vertex with 4 loops. A name with several parts is put in brackets first, as in (K\_{5,5}-5K\_2)^{2}. Empty if we have no name.

**``Sk*``**: The skeleton of the dual map, written as in the column Sk.

**``SkName*``**: One name of the skeleton of the dual map, as in the column SkName.

**``ByEdgesName``**: The name RM[E;k] in the census of rotary maps by edges. Empty if the map has more than 6000 edges (orientable) or more than 3000 edges (non-orientable).

**``ByEdgesName*``**: The same for the dual map.

**``CF``**: The non-abelian composition factors of the automorphism group (they are the same for the rotation group), for example A5 or L2(7), with exponents for multiplicities. L2(q) is PSL(2,q), L3(q) is PSL(3,q), U3(q) is PSU(3,q), U4(2) is PSU(4,2), Sz(8) is the Suzuki group, M11 the Mathieu group and J1 the first Janko group. Empty if and only if the group is soluble.

## Sheet Chiral: chiral maps

**``ID``**: The name Cg.k of the map, where g is the genus. A map, its dual, its mirror image and the mirror image of its dual have the same number k and are called Cg.k, Cg.k\*, Cg.kM and Cg.k\*M. They have only one row, that of Cg.k, which has p &lt;= q. If the dual is the map itself or its mirror image (see the column self), only the names Cg.k and Cg.kM are used. Up to genus 301 these are the names in the list by M. Conder, where the mirror images have no names. In a filter or search of Excel, type ~\* for the star, because \* alone stands for any text.

**``genus``**: The genus of the surface: 1 - chi/2 for an orientable map and 2 - chi for a non-orientable one.

**``chi``**: The Euler characteristic |V| - |E| + |F|.

**``p``**: The length of the faces (the valency of the dual). Always p &lt;= q.

**``q``**: The valency (the length of the faces of the dual).

**``r``**: The length of the Petrie walks, that is, twice the order of the commutator of R and S.

**``|V|``**: The number of vertices (the number of faces of the dual).

**``|E|``**: The number of edges.

**``|F|``**: The number of faces (the number of vertices of the dual).

**``|A|``**: The order of the automorphism group of the map, which is also its rotation group G = &lt;R,S&gt;: 2|E|.

**``mV``**: The number of edges joining two adjacent vertices. For a map with one vertex, mV = q (every loop is counted twice).

**``mF``**: The number of edges shared by two adjacent faces, that is, mV of the dual map.

**``self``**: "Du" if the map is isomorphic to its dual, "DuMir" if it is isomorphic to the mirror image of its dual, "none" otherwise.

**``|DuMi-class|``**: The number of maps in this row, that is, of non-isomorphic maps among the map, its dual, its mirror image and the mirror image of its dual: 2 if the dual is the map itself or its mirror image, otherwise 4. The sum of this column is the number of chiral maps in the sheet, where mirror images are counted as two maps.

**``ChirInd``**: The chirality index: the order of the smallest normal subgroup X of the rotation group G = &lt;R,S&gt; such that some automorphism of G/X inverts both XR and XS. It is the same for the dual.

**``ReflQuot``**: The largest reflexible quotient of the map: the regular map with rotation group G/X, which has |E|/ChirInd edges. "none" if RS lies in X; then G/X does not give a map. If it is outside the range of the census, only orientability and genus are given. For the dual map it is the dual of this map.

**``SmQuot``**: The direct smooth quotients: the quotients M/N by the minimal normal subgroups N of &lt;R,S&gt;, if M/N is a map of the same type {p,q} as M. Then M -&gt; M/N is an unbranched covering. Every map is listed once; the names are separated by single spaces. For a regular map only one of two mirror images is listed, since the other one is a quotient as well. If the map is isomorphic to its dual, only one of two dual maps is listed; if a chiral map is isomorphic to the mirror image of its dual, only one of a map and the mirror image of its dual. For the dual map, replace every map in this column by its dual.

**``SmCov``**: The direct smooth covers in the range of the census (orientable genus at most 1501, non-orientable genus at most 1502): the maps that have this map as a direct smooth quotient. An empty cell does not mean that there are no covers of larger genus. For a regular map only one of two mirror images is listed, since the other one is a cover as well. If the map is isomorphic to its dual, only one of two dual maps is listed; if a chiral map is isomorphic to the mirror image of its dual, only one of a map and the mirror image of its dual. For the dual map, replace every map in this column by its dual.

**``plt``**: "Y" if the map is polytopal: no vertex appears more than once on the boundary walk of a face. Equivalently, the intersection of &lt;R&gt; and &lt;S&gt; is trivial.

**``plh``**: "Y" if the map is polyhedral: the skeleton has no loops and no parallel edges, every face is bounded by a cycle, and any two distinct faces meet in the empty set, in a single vertex, or in a single edge with its two end-vertices.

**``Cay``**: "Y" if the automorphism group G = &lt;R,S&gt; has a subgroup acting regularly on the vertices of the map.

**``Cay*``**: Cay for the dual map: "Y" if G has a subgroup acting regularly on the faces of the map.

**``Ind``**: The number of automorphisms of the skeleton (as a simple graph) divided by the number of those that are induced by automorphisms of the map, as a product of prime powers, for example 2^4\*3\*7.

**``Ind*``**: Ind for the dual map.

**``Sk``**: The skeleton Sk(n;i)^m: the simple graph Sk(n;i) with every edge replaced by m parallel edges, where ^1 is omitted. For a map with one vertex: Sk(1;1)^m, where m = |E| is the number of loops. Two maps have the same entry if and only if their skeletons are isomorphic. If Sk(n;i) is the simple graph of a skeleton with at most 3000 edges, it has the same name in the census of the skeletons; the other graphs have larger numbers i, and some numbers do not occur in this file.

**``SkName``**: One name of the skeleton: a name of the simple graph Sk(n;i), for example Petersen, K\_{4,4} or {4,4}\_{3,2}, followed by ^{m} if the multiplicity m is larger than 1: C\_4^{3} is the cycle C\_4 with every edge replaced by 3 parallel edges (not a power of the cycle), and K\_1^{4} is one vertex with 4 loops. A name with several parts is put in brackets first, as in (K\_{5,5}-5K\_2)^{2}. Empty if we have no name.

**``Sk*``**: The skeleton of the dual map, written as in the column Sk.

**``SkName*``**: One name of the skeleton of the dual map, as in the column SkName.

**``ByEdgesName``**: The name CM[E;k] in the census of rotary maps by edges, of the map in the column ID (not of its mirror image). Empty if the map has more than 6000 edges.

**``ByEdgesName*``**: The same for the dual map.

**``CF``**: The non-abelian composition factors of the automorphism group (they are the same for the rotation group), for example A5 or L2(7), with exponents for multiplicities. L2(q) is PSL(2,q), L3(q) is PSL(3,q), U3(q) is PSU(3,q), U4(2) is PSU(4,2), Sz(8) is the Suzuki group, M11 the Mathieu group and J1 the first Janko group. Empty if and only if the group is soluble.

## Sheet PerGenus: numbers of maps

**``genus``**: The genus g. Every row gives the numbers of maps of this genus.

**``R``**: The number of orientable regular maps; a map and its dual are counted separately.

**``R up to D``**: The same number, with a map and its dual counted once: the number of rows of the sheet Orientable.

**``R with SmQuot``**: The number of orientable regular maps (as in R) that have a direct smooth quotient.

**``N``**: The number of non-orientable regular maps; a map and its dual are counted separately.

**``N up to D``**: The same number, with a map and its dual counted once: the number of rows of the sheet Nonorientable.

**``N with SmQuot``**: The number of non-orientable maps (as in N) that have a direct smooth quotient.

**``C pairs``**: The number of pairs of mirror images of chiral maps; a map and its dual are counted separately.

**``C up to D, M``**: The number of chiral maps with a map, its mirror image and their duals counted once: the number of rows of the sheet Chiral.

**``C with SmQuot``**: The number of pairs (as in C pairs) that have a direct smooth quotient.

## Sheet OneEdge: the maps with one edge

The columns that are not listed here are the same as in the sheets Orientable and Nonorientable.

**``ID``**: The name RM[1;k] of the map in the census of rotary maps by edges, where k is 1, 2 or 3. The maps with one edge are on the sphere (RM[1;1] and its dual RM[1;2]) and on the projective plane (RM[1;3]). They are not included in the numbers of maps in the other sheets.

**``ID*``**: The name of the dual map.

**``O/N``**: "O" if the map is orientable and "N" if it is non-orientable.

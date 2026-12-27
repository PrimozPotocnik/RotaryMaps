# Census by the number of edges: description of the columns

This is a description of the columns of the spreadsheets RegularMaps\_1-3000.xlsx, OrientableRegularMaps\_3001-6000.xlsx and ChiralMaps\_1-6000.xlsx. Every spreadsheet has the same descriptions in its last sheet.

## RegularMaps\_1-3000.xlsx

All regular maps, orientable and non-orientable, with at most 3000 edges. "Y" means yes and "N" means no.

A regular map is given by its automorphism group A = &lt;a,b,c&gt;, where a, b, c are involutions, ac = ca and a is not equal to c. Its vertices, edges and faces are the right cosets of &lt;b,c&gt;, &lt;a,c&gt; and &lt;a,b&gt;, two of them being incident if they intersect; R = ab is the rotation of a face and S = bc the rotation about a vertex, p = |R|, q = |S| and r = |abc|. The dual map is (c,b,a), and the Petrie dual is (ac,b,c). The operators in the column self are Du (dual), Pe (Petrie dual), Op = Du Pe Du = Pe Du Pe, Tr(M) = Pe(Du(M)) and iT(M) = Du(Pe(M)). For an integer j coprime to q, the hole operator H\_j maps the map to the map given by a, S^j c, c, with the rotations R S^(1-j) and S^j; the vertices and the edges stay the same, and H\_i(H\_j(M)) = H\_ij(M). The exponent group ExpGrp(M) is the subgroup of all j in the group U(q) of units modulo q such that H\_j(M) is isomorphic to M.

### Sheet RegularMaps

**``ID``**: The name RM[E;k] of the map, where E is the number of edges.

**``genus``**: The genus of the surface: 1 - chi/2 for an orientable map and 2 - chi for a non-orientable one.

**``O/N``**: "O" if the map is orientable, "N" if it is non-orientable.

**``chi``**: The Euler characteristic |V| - |E| + |F|.

**``p``**: The length of the faces.

**``q``**: The valency.

**``r``**: The length of the Petrie walks. The maps with p, q or r at most 2 are called degenerate.

**``|V|``**: The number of vertices.

**``|E|``**: The number of edges.

**``|F|``**: The number of faces.

**``|A|``**: The order of the automorphism group A of the map: 4|E|. For an orientable map, the rotation group &lt;R,S&gt; has order 2|E|.

**``mV``**: The number of edges joining two adjacent vertices. For a map with one vertex, mV = q (every loop is counted twice).

**``mF``**: The number of edges shared by two adjacent faces, that is, mV of the dual map.

**``self``**: The Wilson operators, other than the identity, that map the map to an isomorphic one, joined by "+": none, Du, Pe, Op, Tr+iT or Du+Pe+Op+Tr+iT.

**``Du``**: The dual map (vertices and faces exchanged).

**``Pe``**: The Petrie dual (faces and Petrie walks exchanged; same vertices and edges).

**``Op``**: The opposite map: the dual of the Petrie dual of the dual (vertices and Petrie walks exchanged).

**``Tr``**: The Petrie dual of the dual.

**``iT``**: The dual of the Petrie dual.

**``|U(q):ExpGrp|``**: The index of the exponent group ExpGrp(M) in U(q). It is the number of different maps among the maps H\_j(M), where j is coprime to q.

**``Hj``**: The images of the map under the hole operators H\_j, for the elements j of a set of generators of U(q). An entry j:k means that H\_j(M) = RM[E;k], where E is the number of edges of the map. The entries are in increasing order of j. The generators j with H\_j(M) = M are left out, so the entry is empty if ExpGrp(M) = U(q). All other images can be found with the rule H\_i(H\_j(M)) = H\_ij(M).

**``Cover``**: For a non-orientable map: its orientable double cover, which has 2|E| edges. The covers with more than 3000 edges are in the file OrientableRegularMaps\_3001-6000.xlsx. Empty for orientable maps.

**``Quot``**: For an orientable map: the non-orientable regular maps whose orientable double cover is this map, separated by single spaces (often none). Empty for non-orientable maps.

**``plt``**: "Y" if the map is polytopal: no vertex appears more than once on the boundary walk of a face. Equivalently, the intersection of &lt;a,b&gt; and &lt;b,c&gt; is &lt;b&gt;.

**``plh``**: "Y" if the map is polyhedral: the skeleton has no loops and no parallel edges, every face is bounded by a cycle, and any two distinct faces meet in the empty set, in a single vertex, or in a single edge with its two end-vertices.

**``CayA``**: "Y" if the automorphism group A has a subgroup acting regularly on the vertices of the map.

**``CayA+``**: "Y" if the rotation group &lt;ab,bc&gt; has a subgroup acting regularly on the vertices of the map. For a non-orientable map the two groups are equal, and so are the two columns.

**``Ind``**: The number of automorphisms of the skeleton (as a simple graph) divided by the number of those that are induced by automorphisms of the map, as a product of prime powers, for example 2^4\*3\*7.

**``Sk``**: The skeleton Sk(n;i)^m: the simple graph Sk(n;i) with every edge replaced by m parallel edges, where ^1 is omitted. For a map with one vertex: Sk(1;1)^m, where m = |E| is the number of loops. The graphs are described in the file Skeletons\_1-3000.xlsx.

**``SkName``**: One name of the skeleton: a name of the simple graph Sk(n;i), for example Petersen, K\_{4,4} or {4,4}\_{3,2}, followed by ^{m} if the multiplicity m is larger than 1: C\_4^{3} is the cycle C\_4 with every edge replaced by 3 parallel edges (not a power of the cycle), and K\_1^{4} is one vertex with 4 loops. A name with several parts is put in brackets first, as in (K\_{5,5}-5K\_2)^{2}. Empty if we have no name. The names are explained in the file Skeletons\_1-3000.xlsx.

**``PlhSk``**: If the map is polyhedral: the name PlhSk(n;i) of its skeleton in the list of the skeletons of polyhedral maps (sheet PolyhedralSkeletons of the file Skeletons\_1-3000.xlsx). Otherwise empty.

**``ByGenusName``**: The name in the census of rotary maps by genus: Rg.k (orientable) or Ng.k (non-orientable), followed by \* for the dual of the map with this name. Empty if the genus is outside the range of that census, which contains the orientable maps of genus 2 to 1501 and the non-orientable maps of genus 3 to 1502. In a filter or search of Excel, type ~\* for the star, because \* alone stands for any text.

**``CF``**: The non-abelian composition factors of the automorphism group (they are the same for the rotation group), for example A5 or L2(7), with exponents for multiplicities. L2(q) is PSL(2,q), L3(3) is PSL(3,3) and U3(3) is PSU(3,3). Empty if and only if the group is soluble.

### Sheet PerEdges

**``|E|``**: The number of edges. Every row gives the numbers of maps with this number of edges.

**``O``**: The number of orientable regular maps; a map and its dual are counted separately.

**``O up to Du``**: The same number, with a map and its dual counted once.

**``N``**: The number of non-orientable regular maps; a map and its dual are counted separately.

**``N up to Du``**: The same number, with a map and its dual counted once.

**``Wilson classes``**: The number of Wilson classes of regular maps. The class of a map consists of the map, Du, Pe, Op, Tr and iT (at most 6 maps, with the same automorphism group).

## OrientableRegularMaps\_3001-6000.xlsx

All orientable regular maps with 3001 to 6000 edges. The columns are the same, and in the same order, as in the file RegularMaps\_1-3000.xlsx. "Y" means yes and "N" means no.

A regular map is given by its automorphism group A = &lt;a,b,c&gt;, where a, b, c are involutions, ac = ca and a is not equal to c. Its vertices, edges and faces are the right cosets of &lt;b,c&gt;, &lt;a,c&gt; and &lt;a,b&gt;, two of them being incident if they intersect; R = ab is the rotation of a face and S = bc the rotation about a vertex, p = |R|, q = |S| and r = |abc|. The dual map is (c,b,a), and the Petrie dual is (ac,b,c). The operators in the column self are Du (dual), Pe (Petrie dual), Op = Du Pe Du = Pe Du Pe, Tr(M) = Pe(Du(M)) and iT(M) = Du(Pe(M)). For an integer j coprime to q, the hole operator H\_j maps the map to the map given by a, S^j c, c, with the rotations R S^(1-j) and S^j; the vertices and the edges stay the same, and H\_i(H\_j(M)) = H\_ij(M). The exponent group ExpGrp(M) is the subgroup of all j in the group U(q) of units modulo q such that H\_j(M) is isomorphic to M.

### Sheet OrientableRegularMaps

**``ID``**: The name RM[E;k] of the map, where E is the number of edges. For E &gt; 3000 only the orientable maps have names.

**``genus``**: The genus of the surface: 1 - chi/2.

**``O/N``**: Always "O" in this file: the map is orientable.

**``chi``**: The Euler characteristic |V| - |E| + |F|.

**``p``**: The length of the faces.

**``q``**: The valency.

**``r``**: The length of the Petrie walks. The maps with p, q or r at most 2 are called degenerate.

**``|V|``**: The number of vertices.

**``|E|``**: The number of edges.

**``|F|``**: The number of faces.

**``|A|``**: The order of the automorphism group A of the map: 4|E|. The rotation group &lt;R,S&gt; has order 2|E|.

**``mV``**: The number of edges joining two adjacent vertices. For a map with one vertex, mV = q (every loop is counted twice).

**``mF``**: The number of edges shared by two adjacent faces, that is, mV of the dual map.

**``self``**: The Wilson operators, other than the identity, that map the map to an isomorphic one, joined by "+": none, Du, Pe, Op, Tr+iT or Du+Pe+Op+Tr+iT.

**``Du``**: The dual map (vertices and faces exchanged).

**``Pe``**: The Petrie dual (faces and Petrie walks exchanged; same vertices and edges). If the map is non-orientable, it is outside the range of the census, and only its orientability and genus are given, for example N1502. The same holds for the columns Op, Tr and iT.

**``Op``**: The opposite map: the dual of the Petrie dual of the dual (vertices and Petrie walks exchanged).

**``Tr``**: The Petrie dual of the dual.

**``iT``**: The dual of the Petrie dual.

**``|U(q):ExpGrp|``**: The index of the exponent group ExpGrp(M) in U(q). It is the number of different maps among the maps H\_j(M), where j is coprime to q.

**``Hj``**: The images of the map under the hole operators H\_j, for the elements j of a set of generators of U(q). An entry j:k means that H\_j(M) = RM[E;k], where E is the number of edges of the map. The entries are in increasing order of j. The generators j with H\_j(M) = M are left out, so the entry is empty if ExpGrp(M) = U(q). All other images can be found with the rule H\_i(H\_j(M)) = H\_ij(M).

**``Cover``**: Always empty in this file. In the file RegularMaps\_1-3000.xlsx: the orientable double cover of a non-orientable map.

**``Quot``**: The non-orientable regular maps whose orientable double cover is this map, separated by single spaces (often none). They have |E|/2 edges and are in the file RegularMaps\_1-3000.xlsx.

**``plt``**: "Y" if the map is polytopal: no vertex appears more than once on the boundary walk of a face. Equivalently, the intersection of &lt;a,b&gt; and &lt;b,c&gt; is &lt;b&gt;.

**``plh``**: "Y" if the map is polyhedral: the skeleton has no loops and no parallel edges, every face is bounded by a cycle, and any two distinct faces meet in the empty set, in a single vertex, or in a single edge with its two end-vertices.

**``CayA``**: "Y" if the automorphism group A has a subgroup acting regularly on the vertices of the map.

**``CayA+``**: "Y" if the rotation group &lt;ab,bc&gt; has a subgroup acting regularly on the vertices of the map.

**``Ind``**: The number of automorphisms of the skeleton (as a simple graph) divided by the number of those that are induced by automorphisms of the map, as a product of prime powers, for example 2^4\*3\*7. Always empty in this file, because |E| &gt; 3000.

**``Sk``**: The skeleton Sk(n;i)^m: the simple graph Sk(n;i) with every edge replaced by m parallel edges, where ^1 is omitted. For a map with one vertex: Sk(1;1)^m, where m = |E| is the number of loops. The graphs are described in the file Skeletons\_1-3000.xlsx. Always empty in this file, because |E| &gt; 3000.

**``SkName``**: One name of the skeleton: a name of the simple graph Sk(n;i), for example Petersen, K\_{4,4} or {4,4}\_{3,2}, followed by ^{m} if the multiplicity m is larger than 1: C\_4^{3} is the cycle C\_4 with every edge replaced by 3 parallel edges (not a power of the cycle), and K\_1^{4} is one vertex with 4 loops. A name with several parts is put in brackets first, as in (K\_{5,5}-5K\_2)^{2}. Empty if we have no name. The names are explained in the file Skeletons\_1-3000.xlsx. Always empty in this file, because |E| &gt; 3000.

**``PlhSk``**: If the map is polyhedral: the name PlhSk(n;i) of its skeleton in the list of the skeletons of polyhedral maps (sheet PolyhedralSkeletons of the file Skeletons\_1-3000.xlsx). Otherwise empty. Always empty in this file, because |E| &gt; 3000.

**``ByGenusName``**: The name in the census of rotary maps by genus: Rg.k, followed by \* for the dual of the map with this name. Empty if the genus is outside the range of that census (2 to 1501). In a filter or search of Excel, type ~\* for the star, because \* alone stands for any text.

**``CF``**: The non-abelian composition factors of the automorphism group (they are the same for the rotation group), for example A5 or L2(7), with exponents for multiplicities. L2(q) is PSL(2,q), L3(3) is PSL(3,3) and U3(3) is PSU(3,3). Empty if and only if the group is soluble.

### Sheet PerEdges

**``|E|``**: The number of edges. Every row gives the numbers of maps with this number of edges.

**``O``**: The number of orientable regular maps; a map and its dual are counted separately.

**``O up to Du``**: The same number, with a map and its dual counted once.

## ChiralMaps\_1-6000.xlsx

All chiral maps with at most 6000 edges. A map and its mirror image have two names but only one row. "Y" means yes and "N" means no.

A chiral map is given by its rotation group G = &lt;R,S&gt;, which is also its automorphism group; RS is an involution, R is the rotation of a face and S the rotation about an incident vertex, p = |R| and q = |S|. The dual map is (S,R), and the mirror image is (R^-1,S^-1). For an integer j coprime to q, the hole operator H\_j maps the map to the map given by R S^(1-j) and S^j; the vertices and the edges stay the same, and H\_i(H\_j(M)) = H\_ij(M). The exponent group ExpGrp(M) is the subgroup of all j in the group U(q) of units modulo q such that H\_j(M) is isomorphic to M.

### Sheet ChiralMaps

**``ID``**: The name CM[E;k] of the map, where E is the number of edges.

**``Mir``**: The name of the mirror image. Its index k is larger than that in the column ID, but not always by one. All other data of the mirror image are the same, and the related maps of the mirror image (columns Du, DuMir and Hj) are the mirror images of those given here. To find a map by its name, search in the columns ID and Mir.

**``genus``**: The genus of the surface: 1 - chi/2.

**``chi``**: The Euler characteristic |V| - |E| + |F|.

**``p``**: The length of the faces.

**``q``**: The valency.

**``r``**: The length of the Petrie walks, that is, twice the order of the commutator of R and S.

**``|V|``**: The number of vertices.

**``|E|``**: The number of edges.

**``|F|``**: The number of faces.

**``|A|``**: The order of the automorphism group of the map, which is also its rotation group G = &lt;R,S&gt;: 2|E|.

**``mV``**: The number of edges joining two adjacent vertices. For a map with one vertex, mV = q (every loop is counted twice).

**``mF``**: The number of edges shared by two adjacent faces, that is, mV of the dual map.

**``self``**: "Du" if the map is isomorphic to its dual, "DuMir" if it is isomorphic to the mirror image of its dual, "none" otherwise.

**``Du``**: The dual map. It is the name in the column ID or in the column Mir of its row.

**``DuMir``**: The mirror image of the dual.

**``|U(q):ExpGrp|``**: The index of the exponent group ExpGrp(M) in U(q). It is the number of different maps among the maps H\_j(M), where j is coprime to q. Since H\_{-1}(M) is the mirror image of M, it is an even number.

**``Hj``**: The images of the map under the hole operators H\_j, for the elements j of a set of generators of U(q). An entry j:k means that H\_j(M) = CM[E;k], where E is the number of edges of the map. The entries are in increasing order of j. The generators j with H\_j(M) = M are left out, so the entry is empty if ExpGrp(M) = U(q). All other images can be found with the rule H\_i(H\_j(M)) = H\_ij(M).

**``ChirInd``**: The chirality index: the order of the smallest normal subgroup X of the rotation group G = &lt;R,S&gt; such that some automorphism of G/X inverts both XR and XS.

**``ReflQuot``**: The largest reflexible quotient of the map: the regular map with rotation group G/X, which has |E|/ChirInd edges. "none" if RS lies in X; then G/X does not give a map.

**``plt``**: "Y" if the map is polytopal: no vertex appears more than once on the boundary walk of a face. Equivalently, the intersection of &lt;R&gt; and &lt;S&gt; is trivial.

**``plh``**: "Y" if the map is polyhedral: the skeleton has no loops and no parallel edges, every face is bounded by a cycle, and any two distinct faces meet in the empty set, in a single vertex, or in a single edge with its two end-vertices.

**``Cay``**: "Y" if the automorphism group G = &lt;R,S&gt; has a subgroup acting regularly on the vertices of the map.

**``Ind``**: The number of automorphisms of the skeleton (as a simple graph) divided by the number of those that are induced by automorphisms of the map, as a product of prime powers, for example 2^4\*3\*7. Empty if |E| &gt; 3000.

**``Sk``**: The skeleton Sk(n;i)^m: the simple graph Sk(n;i) with every edge replaced by m parallel edges, where ^1 is omitted. For a map with one vertex: Sk(1;1)^m, where m = |E| is the number of loops. The graphs are described in the file Skeletons\_1-3000.xlsx. Empty if |E| &gt; 3000.

**``SkName``**: One name of the skeleton: a name of the simple graph Sk(n;i), for example Petersen, K\_{4,4} or {4,4}\_{3,2}, followed by ^{m} if the multiplicity m is larger than 1: C\_4^{3} is the cycle C\_4 with every edge replaced by 3 parallel edges (not a power of the cycle), and K\_1^{4} is one vertex with 4 loops. A name with several parts is put in brackets first, as in (K\_{5,5}-5K\_2)^{2}. Empty if we have no name or if |E| &gt; 3000. The names are explained in the file Skeletons\_1-3000.xlsx.

**``PlhSk``**: If the map is polyhedral and |E| &lt;= 3000: the name PlhSk(n;i) of its skeleton in the list of the skeletons of polyhedral maps (sheet PolyhedralSkeletons of the file Skeletons\_1-3000.xlsx). Otherwise empty.

**``ByGenusName``**: The name in the census of rotary maps by genus, of the map in the column ID (not of its mirror image): Cg.k, followed by \* for the dual, M for the mirror image and \*M for the mirror image of the dual of the map with this name. Empty if the genus is outside the range of that census (2 to 1501). In a filter or search of Excel, type ~\* for the star, because \* alone stands for any text.

**``CF``**: The non-abelian composition factors of the automorphism group (they are the same for the rotation group), for example A5 or L2(7), with exponents for multiplicities. L2(q) is PSL(2,q), L3(3) is PSL(3,3) and U3(3) is PSU(3,3). Empty if and only if the group is soluble.

### Sheet PerEdges

**``|E|``**: The number of edges. Every row gives the numbers of maps with this number of edges.

**``C pairs``**: The number of pairs of mirror images of chiral maps, that is, of rows of the sheet ChiralMaps; a map and its dual are counted separately.

**``C up to Du, Mir``**: The number of chiral maps with a map, its mirror image and their duals counted once.

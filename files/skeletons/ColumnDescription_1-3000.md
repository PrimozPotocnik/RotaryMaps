# Census of the skeletons: description of the columns

This is a description of the columns of the spreadsheet Skeletons\_1-3000.xlsx, which contains the skeletons (underlying graphs) of all rotary maps with at most 3000 edges, including the maps with one edge. The spreadsheet has the same descriptions in its last sheet.

The graphs themselves are in the [Magma package](../byEdges/MagmaPackageDescription.html) for skeletons: Sk(n;i) is Sk[n,i] and PlhSk(n;i) is PlhSk[n,i] there.

A rotary map is polyhedral if its skeleton has no loops and no parallel edges, every face is bounded by a cycle, and any two distinct faces meet in the empty set, in a single vertex, or in a single edge with its two end-vertices.

## Sheet Skeletons

**``Name``**: The name Sk(n;i)^m of the graph: the simple graph Sk(n;i), number i among the simple skeletons with n vertices, with every edge replaced by m parallel edges, where ^1 is omitted. Every multigraph that underlies a rotary map has one row; the rows of the same simple graph follow one another.

**``SkName``**: One name of the graph: a name of the simple graph Sk(n;i), followed by ^{m} if the multiplicity m is larger than 1: C\_4^{3} is the cycle C\_4 with every edge replaced by 3 parallel edges (not a power of the cycle). Empty if we have no name. An empty cell does not mean that the graph has no name in the literature.

**``AllNames``**: All names of the simple graph Sk(n;i) that we found, joined by " = ". Here a graph can also be described by another skeleton, as in Sk(731;2) x K\_2. If a graph has several names, SkName is the first one in this list, and among several of the same kind the shortest. (1) Names of well-known graphs: Petersen, Heawood, cube, Shrikhande, ...; the Klein graphs with 24 and 56 vertices are called "7-valent Klein graph" and "cubic Klein graph". (2) K\_n is the complete graph, K\_{n,n} the complete bipartite graph, K\_{txs} the complete multipartite graph with t parts of size s, K\_{n,n}-nK\_2 the graph K\_{n,n} without a perfect matching, and C\_n the cycle. (3) Q\_d is the d-dimensional cube, FQ\_d the folded cube (Q\_{d-1} with opposite vertices joined), H(d,q) the Hamming graph, J(m,j) and KG(m,j) the Johnson and the Kneser graph on the j-subsets of m points, P(q) the Paley graph, GP(n,k) the generalised Petersen graph, and Inc(PG(2,q)) the incidence graph of points and lines of the projective plane. (4) {4,4}\_{b,c}, {3,6}\_{b,c} and {6,3}\_{b,c} are the skeletons of the maps with these names on the torus, written with b &gt;= c &gt;= 0. (5) C\_m[sK\_1] is the cycle C\_m with every vertex replaced by s independent vertices, and PX(p,n,r) the Praeger-Xu graph with n\*p^r vertices and valency 2p. (6) L(X) is the line graph of X, X[sK\_1] is X with every vertex replaced by s independent vertices, and X x K\_2 is the canonical double cover of X. (7) C\_n(1,k) is the circulant with i joined to i-1, i+1, i-k, i+k modulo n; this name is given only for valency 4 and only in the column AllNames.

**``#V``**: The number n of vertices.

**``ID``**: The number i in the name Sk(n;i)^m.

**``v-mult``**: The multiplicity m: the number of edges joining two adjacent vertices, or the number of loops if n = 1.

**``#E``**: The number of edges (loops and parallel edges included).

**``val``**: The valency; a loop counts twice.

**``girth``**: The girth: 1 if there are loops, 2 if there are parallel edges, "inf" for the graph with two vertices and one edge.

**``diam``**: The diameter.

**``bip``**: "b" if the simple graph Sk(n;i) is bipartite, "nb" if it is not. The graph with one vertex has "b".

**``plhEmb``**: "Y" if the graph is the skeleton of a polyhedral map with at most 3000 edges.

**``PlhSk``**: If plhEmb is "Y": the name PlhSk(n;i) of the graph in the sheet PolyhedralSkeletons. Otherwise empty.

**``ETcubic``**: The name CAT[n;i] of the simple graph Sk(n;i) in the census of cubic arc-transitive graphs, if the graph is cubic.

**``O-genus``**: The genera of the orientable regular maps with this skeleton, separated by single spaces. Every genus is given only once.

**``N-genus``**: The genera of the non-orientable regular maps with this skeleton.

**``C-genus``**: The genera of the chiral maps with this skeleton.

**``OM``**: The names of the orientable regular maps with this skeleton, separated by single spaces.

**``NM``**: The names of the non-orientable regular maps with this skeleton.

**``CM``**: The names of the chiral maps with this skeleton. A map and its mirror image have the same skeleton and two names, and both names are given.

## Sheet PolyhedralSkeletons

**``PlhSk``**: The name PlhSk(n;i) of the graph, number i among the skeletons with n vertices of polyhedral rotary maps. Such a skeleton is a simple graph. This sheet has the graphs that are the skeletons of at least one polyhedral map with at most 3000 edges.

**``Name``**: The name Sk(n;i) of the same graph in the sheet Skeletons.

**``O-genus``**: The genera of the polyhedral orientable regular maps with this skeleton, separated by single spaces. The maps with this skeleton that are not polyhedral are not taken into account here and in the next five columns.

**``N-genus``**: The genera of the polyhedral non-orientable regular maps with this skeleton.

**``C-genus``**: The genera of the polyhedral chiral maps with this skeleton.

**``OM``**: The names of the polyhedral orientable regular maps with this skeleton.

**``NM``**: The names of the polyhedral non-orientable regular maps with this skeleton.

**``CM``**: The names of the polyhedral chiral maps with this skeleton.

The other columns are the same as in the sheet Skeletons.

## Sheet PerEdges

**``#E``**: The number of edges.

**``skeletons``**: The number of skeletons with this number of edges, that is, of rows of the sheet Skeletons.

**``simple``**: How many of them are simple graphs.

**``polyhedral``**: How many of them are skeletons of polyhedral maps.

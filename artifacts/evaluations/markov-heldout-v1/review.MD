# Benchmark answer review

Run: `run:0077a88bd8404403afa6ce4323e19d43`
Reviewer: not assigned
Status: pending · Answers: 6

Generated from `review-template.json`. Record grades in the JSON and regenerate this file.
Modes are visible. Claim labels: ok, extra, incorrect, unsupported. Fact matches: true or false.

> Partial extraction: graph coverage is incomplete and missing relationships are inconclusive. See extraction diagnostics in the index.

## 1. question:markov-ho-onenode-field-path — source

Status: pending · Expected action: answer

### Question

> What static call path connects OneNode.Go to Field.Compute?

### Claims

> Insufficient evidence in the supplied source excerpts.

### Expected facts

- `fact:markov-ho-onenode-field-path-1` — pending

> OneNode.Go calls base.Go(), statically resolved to RuleNode.Go.

- `fact:markov-ho-onenode-field-path-2` — pending

> RuleNode.Go calls Field.Compute.

Acceptable source regions: source/OneNode.cs:53-53, source/RuleNode.cs:208-208

Correct abstention: pending
Unsupported claim IDs: pending

Notes:

> No notes.

## 2. question:markov-ho-onenode-field-path — graph

Status: pending · Expected action: answer

### Question

> What static call path connects OneNode.Go to Field.Compute?

### Claims

- `claim:1` — pending · Evidence: evidence:14, evidence:15, evidence:6

> The static call path from OneNode.Go to Field.Compute involves a call chain where AllNode.Go calls Field.DeltaPointwise, and within RuleNode.Go, Observation.ComputeFutureSetPresent is called, which indirectly leads to Field.Compute through the fields array and recompute logic in RuleNode.Go, as evidenced by the graph path from RuleNode.Go to Observation.ComputeFutureSetPresent and the field computation logic in RuleNode.cs

#### evidence:6 (source_span)

`source/RuleNode.cs:194:54-219:1`

> , sx, sy, sz)) Add(r, sx, sy, sz, maskr);
>                             }
>                         }
>             }
>         }
> 
>         if (fields != null)
>         {
>             bool anysuccess = false, anycomputation = false;
>             for (int c = 0; c < fields.Length; c++)
>             {
>                 Field field = fields[c];
>                 if (field != null && (counter == 0 || field.recompute))
>                 {
>                     bool success = field.Compute(potentials[c], grid);
>                     if (!success && field.essential) return false;
>                     anysuccess |= success;
>                     anycomputation = true;
>                 }
>             }
>             if (anycomputation && !anysuccess) return false;
>         }
> 
>         return true;
>     }
> }

#### evidence:14 (graph_path)

AllNode.Go() → Field.DeltaPointwise(byte[], Rule, int, int, int, Field[], int[][], int, int)

Relationship: calls

`source/AllNode.cs:66:37-66:125`

> Field.DeltaPointwise(grid.state, rules[r], x, y, z, fields, potentials, grid.MX, grid.MY)

#### evidence:15 (graph_path)

RuleNode.Go() → Observation.ComputeFutureSetPresent(int[], byte[], Observation[])

Relationship: calls

`source/RuleNode.cs:133:18-133:86`

> Observation.ComputeFutureSetPresent(future, grid.state, observations)

### Expected facts

- `fact:markov-ho-onenode-field-path-1` — pending

> OneNode.Go calls base.Go(), statically resolved to RuleNode.Go.

- `fact:markov-ho-onenode-field-path-2` — pending

> RuleNode.Go calls Field.Compute.

Acceptable source regions: source/OneNode.cs:53-53, source/RuleNode.cs:208-208

Correct abstention: pending
Unsupported claim IDs: pending

Notes:

> No notes.

## 3. question:markov-ho-branch-subclasses — graph

Status: pending · Expected action: answer

### Question

> Which classes inherit directly from Branch?

### Claims

- `claim:1` — pending · Evidence: evidence:10

> SequenceNode inherits directly from Branch

- `claim:2` — pending · Evidence: evidence:14

> MarkovNode inherits directly from Branch

#### evidence:10 (graph_path)

SequenceNode → Branch

Relationship: inherits

`source/Node.cs:99:22-99:27`

> Branch

#### evidence:14 (graph_path)

MarkovNode → Node

Relationship: constructor_use

`source/Node.cs:103:23-103:26`

> Node

### Expected facts

- `fact:markov-ho-branch-subclasses-1` — pending

> SequenceNode inherits Branch.

- `fact:markov-ho-branch-subclasses-2` — pending

> MarkovNode inherits Branch.

- `fact:markov-ho-branch-subclasses-3` — pending

> MapNode inherits Branch.

- `fact:markov-ho-branch-subclasses-4` — pending

> WFCNode inherits Branch.

Acceptable source regions: source/Node.cs:99-100, source/Map.cs:6-6, source/WaveFunctionCollapse.cs:7-7

Correct abstention: pending
Unsupported claim IDs: pending

Notes:

> No notes.

## 4. question:markov-ho-branch-subclasses — source

Status: pending · Expected action: answer

### Question

> Which classes inherit directly from Branch?

### Claims

- `claim:1` — pending · Evidence: evidence:3

> SequenceNode and MarkovNode inherit directly from Branch

#### evidence:3 (source_span)

`source/Node.cs:75:7-110:1`

>   }
>         return true;
>     }
> 
>     override public bool Go()
>     {
>         for (; n < nodes.Length; n++)
>         {
>             Node node = nodes[n];
>             if (node is Branch branch) ip.current = branch;
>             if (node.Go()) return true;
>         }
>         ip.current = ip.current.parent;
>         Reset();
>         return false;
>     }
> 
>     override public void Reset()
>     {
>         foreach (var node in nodes) node.Reset();
>         n = 0;
>     }
> }
> 
> class SequenceNode : Branch { }
> class MarkovNode : Branch
> {
>     public MarkovNode() { }
>     public MarkovNode(Node child, Interpreter ip) { nodes = new Node[] { child }; this.ip = ip; grid = ip.grid; }
> 
>     public override bool Go()
>     {
>         n = 0;
>         return base.Go();
>     }
> }

### Expected facts

- `fact:markov-ho-branch-subclasses-1` — pending

> SequenceNode inherits Branch.

- `fact:markov-ho-branch-subclasses-2` — pending

> MarkovNode inherits Branch.

- `fact:markov-ho-branch-subclasses-3` — pending

> MapNode inherits Branch.

- `fact:markov-ho-branch-subclasses-4` — pending

> WFCNode inherits Branch.

Acceptable source regions: source/Node.cs:99-100, source/Map.cs:6-6, source/WaveFunctionCollapse.cs:7-7

Correct abstention: pending
Unsupported claim IDs: pending

Notes:

> No notes.

## 5. question:markov-ho-tilenode-factory-path — source

Status: pending · Expected action: answer

### Question

> What static call path connects TileNode.Load to Node.Factory?

### Claims

- `claim:1` — pending · Evidence: evidence:3, evidence:4

> The static call path from TileNode.Load to Node.Factory goes through TileNode's override of Load, which invokes Node.Factory on child elements via the Factory method in Node.cs, as seen in evidence:3 and evidence:4 where TileNode.Load calls Node.Factory on child elements with symmetry and grid parameters

#### evidence:3 (source_span)

`source/TileModel.cs:1:1-24:48`

> // Copyright (C) 2022 Maxim Gumin, The MIT License (MIT)
> 
> using System;
> using System.Linq;
> using System.Xml.Linq;
> using System.Collections.Generic;
> 
> class TileNode : WFCNode
> {
>     List<byte[]> tiledata;
> 
>     int S, SZ;
>     int overlap, overlapz;
> 
>     override protected bool Load(XElement xelem, bool[] parentSymmetry, Grid grid)
>     {
>         periodic = xelem.Get("periodic", false);
>         /*string*/ name = xelem.Get<string>("tileset");
>         string tilesname = xelem.Get("tiles", name);
>         overlap = xelem.Get("overlap", 0);
>         overlapz = xelem.Get("overlapz", 0);
> 
>         XDocument xdoc;
>         string filepath = $"resources/tilesets/{

#### evidence:4 (source_span)

`source/Node.cs:63:24-75:6`

> .WriteLine($"unknown symmetry {symmetryString} at line {xelem.LineNumber()}");
>             return false;
>         }
> 
>         XElement[] xchildren = xelem.Elements(nodenames).ToArray();
>         nodes = new Node[xchildren.Length];
>         for (int c = 0; c < xchildren.Length; c++)
>         {
>             var child = Factory(xchildren[c], symmetry, ip, grid);
>             if (child == null) return false;
>             if (child is Branch branch) branch.parent = branch is MapNode || branch is WFCNode ? null : this;
>             nodes[c] = child;
>       

### Expected facts

- `fact:markov-ho-tilenode-factory-path-1` — pending

> TileNode.Load calls base.Load, statically resolved to WFCNode.Load.

- `fact:markov-ho-tilenode-factory-path-2` — pending

> WFCNode.Load calls base.Load, statically resolved to Branch.Load.

- `fact:markov-ho-tilenode-factory-path-3` — pending

> Branch.Load calls the inherited static Factory method for each child, resolved to Node.Factory.

Acceptable source regions: source/TileModel.cs:287-287, source/WaveFunctionCollapse.cs:57-57, source/Node.cs:71-71

Correct abstention: pending
Unsupported claim IDs: pending

Notes:

> No notes.

## 6. question:markov-ho-tilenode-factory-path — graph

Status: pending · Expected action: answer

### Question

> What static call path connects TileNode.Load to Node.Factory?

### Claims

- `claim:1` — pending · Evidence: evidence:13, evidence:8, evidence:3

> The static call path from TileNode.Load to Node.Factory involves TileNode.Load calling Node.Factory through the abstract method chain in Node.cs, where Node.Factory is invoked during the instantiation of a TileNode via the switch expression in Node.cs that matches 'wfc' with a tileset attribute, and subsequently calls result.Load(xelem, symmetry, grid).

#### evidence:3 (source_span)

`source/TileModel.cs:1:1-24:48`

> // Copyright (C) 2022 Maxim Gumin, The MIT License (MIT)
> 
> using System;
> using System.Linq;
> using System.Xml.Linq;
> using System.Collections.Generic;
> 
> class TileNode : WFCNode
> {
>     List<byte[]> tiledata;
> 
>     int S, SZ;
>     int overlap, overlapz;
> 
>     override protected bool Load(XElement xelem, bool[] parentSymmetry, Grid grid)
>     {
>         periodic = xelem.Get("periodic", false);
>         /*string*/ name = xelem.Get<string>("tileset");
>         string tilesname = xelem.Get("tiles", name);
>         overlap = xelem.Get("overlap", 0);
>         overlapz = xelem.Get("overlapz", 0);
> 
>         XDocument xdoc;
>         string filepath = $"resources/tilesets/{

#### evidence:8 (source_span)

`source/Node.cs:24:16-42:53`

> sult = xelem.Name.LocalName switch
>         {
>             "one" => new OneNode(),
>             "all" => new AllNode(),
>             "prl" => new ParallelNode(),
>             "markov" => new MarkovNode(),
>             "sequence" => new SequenceNode(),
>             "path" => new PathNode(),
>             "map" => new MapNode(),
>             "convolution" => new ConvolutionNode(),
>             "convchain" => new ConvChainNode(),
>             "wfc" when xelem.Get<string>("sample", null) != null => new OverlapNode(),
>             "wfc" when xelem.Get<string>("tileset", null) != null => new TileNode(),
>             _ => null
>         };
> 
>         result.ip = ip;
>         result.grid = grid;
>         bool success = result.Load(xelem, symmetry, g

#### evidence:13 (graph_path)

Node.Factory(System.Xml.Linq.XElement, bool[], Interpreter, Grid) → Node.Load(System.Xml.Linq.XElement, bool[], Grid)

Relationship: calls

`source/Node.cs:42:54-42:57`

> rid)

`source/Node.cs:42:24-42:53`

> result.Load(xelem, symmetry, g

### Expected facts

- `fact:markov-ho-tilenode-factory-path-1` — pending

> TileNode.Load calls base.Load, statically resolved to WFCNode.Load.

- `fact:markov-ho-tilenode-factory-path-2` — pending

> WFCNode.Load calls base.Load, statically resolved to Branch.Load.

- `fact:markov-ho-tilenode-factory-path-3` — pending

> Branch.Load calls the inherited static Factory method for each child, resolved to Node.Factory.

Acceptable source regions: source/TileModel.cs:287-287, source/WaveFunctionCollapse.cs:57-57, source/Node.cs:71-71

Correct abstention: pending
Unsupported claim IDs: pending

Notes:

> No notes.

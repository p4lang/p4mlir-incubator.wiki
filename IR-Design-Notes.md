# Rationale
The present P4C IR is more like an AST, and not the IR itself. There are many reasons for this, but the most important are:
* The IR represents the source features, and therefore a single IR node could actually mean very different things, e.g. an `IR::Member` could identify a function, an enum member, a error code and multitude other things. This needs to be explicitly resolved every time we're processing this node
* There are lots of implicit things that need to be taken into account: the argument passing copy-in / copy-out semantics is implicit, validity bit handling is implicit, etc. ...
* Many things are resolved by names and this resolution should be made every time the reference is used / processed
* There are some magic names that should be special-cased. The typical example for this are parser's `start`, `accept` & `reject` states. So, the parser control flow is again implicit in the P4C IR (we start in the state named `start` by convention and end in states named `accept` and `reject`, plus there is implicit control flow due to `verify`).
* There is no distinction between l-values ("variables") and r-values ("values") in the IR, this is just side information. As a result, in many places lots of variables are created for values and variable reads and writes should be tracked. This creates a non-negligible overhead as we definitely know that values are immutable.
* IR itself is immutable, but we're changing it all the time. This requires the extensive cloning of the whole IR subtree and as a result, the node pointers are not stable at all. There is no way to track node changes.
* There are no parent links. As a result, one has to resort to name resolution all the time.
* There is no proper ownership model for the nodes themselves. This requires GC and encourages suboptimal programming practices with respect to memory handling

# Design considerations
Summarizing all written above we'd like to emphasize some design points for the future P4 MLIR-based representation:
* Ensure that everything is explicit. This would allow one to reuse the existing MLIR-provided transformation or analysis passes without additional pre- or post-transformations and fixups to represent P4 language semantics
* Eliminate redundancy if possible. E.g. we're having short-cut `||` and `&&` nodes that could be represented in terms of ternary mux operator. And the latter could be made redundant as well, if we'd allow `if` to optionally return a value
* Use SSA representation for the IR to simplify data-flow analysis
* Preserve high-level P4 semantics as much as possible without preliminary lowering / simplification
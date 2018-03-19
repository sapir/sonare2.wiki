# Backend Design

## Requirements

Ideally, the backend is responsible for giving the frontend answers all kinds
of queries about the analyzed file. For example, "what byte is at offset 6?"
and "what is the value of the 2nd operand of the disassembly line at offset
5?". And some results are dependent on one another. The previous example may
apply here, too.

Unfortunately, much analysis is hard to describe without state and side
effects. For example, operand query from the previous example obviously depends
on the relevant opcode being disassembled as code, not as data. The reason for
the decision to treat it as code may be due to the operands in a call opcode
elsewhere, which again may be disassembled as code for a similar reason, and
such logic may be circular.

So the backend is not just responsible for performing "pure" queries, it's also
responsible for performing various kinds of stateful analysis, and the queries
are performed over the analysis results.

In some cases, the results must be indexed so that we can, for example, search
for all references to a certain address, by looking up the answers to "what
addresses does this disassembly line reference?".

In addition, the user must be able (via the frontend) to change the inputs
(load additional files into memory, or modify file bytes) or manually override
certain results. Once this happens, all dependent results (and indices) must be
recalculated automatically. To facilitate this, we need some mechanism to
detect what analysis would be affected by an override.

The frontend needs to be able to subscribe to changes to given results, so that
they can be updated live. This is a bit similar to the dependency calculation
required for analysis.

The backend must be able to prioritize the analysis it will perform. For
example, analysis required for an index should be performed later than
disassembly for the currently displayed function.

Because the analysis is stateful, the state must be saved to a file. Anything
that we can regenerate deterministically doesn't have to be saved. Of course,
all user input must be saved, too, and it should be easily
importable/exportable.

A log should be kept of all user interaction; all user changes and all analysis
changes should be undoable. Timestamps should be kept so the changelog can be
reviewed by the user. Also, the user should be able to add arbitrary log
messages. This allows both documentation, and chat or other communication
between users.


## Query interface

TODO: do we want to require a direct [Python] interface to all frontend-backend
interaction? or should the interface be IPC/RPC only? in the first case, the
HTTP server is part of the frontend; in the second case, it's part of the
backend. Query results need to call one another so probably the first option is
correct.

Query results will be represented as JSON (or equivalent objects). This is
flexible (arch analysis can add extra arch-specific values) and easy to
transfer over HTTP to a Javascript frontend. Despite the flexibility, some
result attributes will be required to exist and/or be in a particular format.
TODO: Such a format should be documented here, for each query type.


## arch - Architecture Support

An "arch" is responsible for disassembly, and for performing arch-specific
analysis.

In the future, it should also convert the disassembly to a common IR so that we
can have generic analysis. Also, a common IR could be generically translated to
a user-readable representation (Python? :) to help the user with opcodes they
don't understand.

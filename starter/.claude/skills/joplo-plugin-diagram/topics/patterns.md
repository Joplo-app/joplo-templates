# diagram recipes and pitfalls

From check:
- TRACE_UNKNOWN: Empty trace, unknown id, ids from different diagrams, or a disconnected path. Use connected ids in one Diagram / StateMachine / Sequence.

From check:
- INVALID_DIAGRAM_PROP / INVALID_DIAGRAM_CHILD: layout, tone, pin, kind, or block kind is not a preset (layout accepts "tala" or "elk"), or a child is in the wrong container (messages in Sequence.Group, actors in Sequence.Block). See diagram.

From check:
- DIAGRAM_UNGROUPED (info): Many nodes and no domain groups. Group them with <Diagram.Group label icon> so viewers see what belongs where.
<!-- joplo-skill 0.8.1 sha256:29a5b0914f3221ec4b06152f234e5ca9949fe4ef806bea6f916e494da95ff901 -->

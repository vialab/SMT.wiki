- To avoid scaling a child Zone A of a parent Zone B, make it a sibling Zone instead (add it to Zone C, which is Zone B's parent Zone, instead), as long as ordering of the Zones is correct, the sibling Zone A should appear on top. Instead of this: C-B-A , do this : C-{B,A}

- If you get java.lang.OutOfMemoryError, Increase the maximum memory in the processing Preferences, also see [Processing Troubleshooting](http://wiki.processing.org/w/Troubleshooting#Out_Of_Memory_Errors_.28java.lang.OutOfMemoryError.29)

- To drastically improve performance, at the cost of improper rendering order of strokes (shape outlines), call hint(ENABLE_OPTIMIZED_STROKE) in setup() after the TouchClient initialization.
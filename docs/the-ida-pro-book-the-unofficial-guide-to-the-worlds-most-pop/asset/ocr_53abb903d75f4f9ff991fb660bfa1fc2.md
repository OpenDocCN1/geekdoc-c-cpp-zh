another and instead consider how functions relate to one another. In the next section, we show how IDA takes advantage of this by providing several types of graphs, all designed to assist you in interpreting a binary.

# ## IDA Graphing

Because cross-references relate one address to another, they are a natural place to begin if we want to make graphs of our binaries. By restricting ourselves to specific types of cross-references, we can derive a number of useful graphs for analyzing our binaries. For starters, cross-references serve as the edges (the lines that connect points) in our graphs. Depending on the type of graph we wish to generate, individual nodes (the points in the graph) can be individual instructions, groups of instructions called basic blocks, or entire functions. IDA has two distinct graphing capabilities: an external graphing capability utilizing a bundled graphing application and an integrated, interactive graphing capability. Both of these graphing capabilities are covered in the following sections.

# ### IDA External (Third-Party) Graphing

IDA’s external graphing capability utilizes third-party graphing applications to display IDA-generated graph files. For Windows versions prior to 6.1, IDA ships with a bundled graphing application named wingraph32.⁴ For IDA 6.0, non-Windows versions of IDA are configured to use the dotty⁵ graph viewer by default. Beginning with IDA 6.1, all versions of IDA ship with and are configured to use the xwingraph⁶ graph viewer, which is a cross-platform Qt port of wingraph32. While the dotty configuration options remain visible for Linux users, they are commented out by default. The graph viewer used by IDA may be configured by editing the GRAPH_VISUALIZER variable in <IDADIR>/cfg/ida.cfg.

Whenever an external-style graph is requested, the source for the graph is generated and saved to a temporary file; then the designated third-party graph viewer is launched to display the graph. IDA supports two graph specification languages, Graph Description Language⁷ (GDL) and the DOT⁸ language utilized by the graphviz⁹ project. The graph specification language used by IDA may be configured by editing the GRAPH_FORMAT variable in <IDADIR>/cfg/ida.cfg. Legal values for this variable are DOT and GDL. You must ensure that the language you specify here is compatible with the viewer you have specified in GRAPH_VISUALIZER.

+   4. Hex-Rays makes the source for wingraph32 available at http://www.hex-rays.com/idapro/freefiles/wingraph32_src.zip.
+   5. dotty is a graph viewing tool included as part of the graphviz project.
+   6. Hex-Rays makes the source for qwingraph available at http://www.hex-rays.com/idapro/freefiles/qwingraph_src.zip.
+   7. A GDL reference can be found at http://www.absint.com/aisee/manual/windows/node58.html.
+   8. A DOT reference can be found at http://www.graphviz.org/doc/info/lang.html.
+   9. See http://www.graphviz.org/.
+   3. Make sure the serialization button is not selected!
+   4. Click the data sharing analysis button.
+   5. Press F5 to start debugging the program. The program should stop at a data race (probably in the `render_one_pixel` at `serial++` function). Press F5 again.
+   6. In the Thread Data Sharing Events window, highlight the event and from the context menu select Add Filter ➤ To This Data Object.
+   7. Press F5. The program will ignore all events associated with the object identified in step 6, and will stop at the next data race.

# IDB-Linux

+   8. Rebuild the debug version (note the extra command):
+      export CXXFLAGS="-debug parallel"
+      make clean
+      make build_openmp_debug
+   9. Launch the debugger:
+      idb -args tachyon.with_openmp dat/balls.dat &
+   10. Make sure the serialization button is not selected.
+   11. Choose Parallel ➤ Enable Detection to enable data race detection.
+   12. Press F5 to start debugging the program. The program should stop at a data race (probably in the `render_one_pixel` at `serial++` function). Press F5 again.
+   13. In the Thread Data Sharing Events window, highlight the event and from the context menu select Add Filter ➤ To This Data Object.
+   14. Press F5. The program will ignore all events associated with the object identified in step 6, and will stop at the next data race.

# Fixing the Data Races

Having identified the data races, you now need to come up with a solution. Listing 11-2 gives one possibility. If you place the start of the parallel region using the `#pragma omp parallel` construct before the declaration of `ison`, `serial`, `mboxsize`, and `local_mbox`, each variable will become thread-local.
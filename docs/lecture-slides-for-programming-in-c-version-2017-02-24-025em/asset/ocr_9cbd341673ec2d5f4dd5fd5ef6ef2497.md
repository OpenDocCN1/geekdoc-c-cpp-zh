+   * suppose that following command line given to shell:
+       program one two three

+   * main function would be invoked as follows:
+       int argc = 4;
+       char* argv[] = {
+           "program", "one", "two", "three", 0
+       };
+       main(argc, argv);

+   * return value of main typically passed back to operating system

+   * can also use function void exit(int) to terminate program, passing integer return value back to operating system

+   * return statement in main is optional

+   * if control reaches end of main without encountering return statement, effect is that of executing "return 0;"
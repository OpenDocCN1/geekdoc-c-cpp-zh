packages according to semantic constraints (see the “Semantic Constraints” section above)

+   edit package.json, change any necessary version numbers, and rerun npm install

To update global packages, run npm install <package> --global. Again, any number of space-separated packages can be listed.

# Update npm with npm

npm itself is a global package that you can update with npm install npm --global or the shorter npm i npm -g.

# Removing Packages

You should always remove unused packages. They increase installation times, use disk space, could have vulnerabilities, and are likely to confuse other developers working on the project. Remove packages with npm uninstall <package>, (or use the aliases remove, rm, r, un, or unlink in place of uninstall).
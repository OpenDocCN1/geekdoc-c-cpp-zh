smoke tests, and bundles for a release. A multi-step or fiddly process will cause avoidable problems and delays.

+   Have a QA (quality assurance) testing process and sign-off step after every release is built, and before it gets published. If a team is putting everything together the rush or the clash of different completed systems, tested against earlier versions of the codebase, can create lots of issues that need to be caught.

+   Create a Release Notes document with new features and known issues, which can help manage expectations of users and reduce duplicate bug reports.

+   On GNU/Linux you can get away with asking the user to have a few basic shared libraries, and some Linux users prefer this as part of the philosophy over statically compiled libraries. They'd like it even more if you distributed your program as source code, which is sometimes viable even for commercial software.

+   Creating a distribution-specific package, like a .deb for Ubuntu and Debian with a tool like dpkg-buildpackage is the most 'native' sort of installer, but sometimes just distributing a tar.gz archive that extracts and runs from a user's local folder is fine.

+   Have a system to capture user feedback and bug reports.

+   Allow users to send you a log or a dump if the program crashes.

+   Include user system specs in the reports you get to identify troublesome system configurations.
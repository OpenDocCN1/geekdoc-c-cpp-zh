a **license identifier value**. The Linux Foundation's Software Package Data Exchange (SPDX) at http://spdx.org/licenses/ lists the identifiers you can use for this value. For example, to specify that you’ve licensed your crate using the MIT License, add the `MIT` identifier:

![](bbox=[0.09, 0.2, 0.17, 0.23])

```
```
[package]
name = "guessing_game"
license = "MIT"
```
```

If you want to use a license that doesn’t appear in the SPDX, you need to place the text of that license in a file, include the file in your project, and then use `license-file` to specify the name of that file instead of using the `license` key.

Guidance on which license is appropriate for your project is beyond the scope of this book. Many people in the Rust community license their projects in the same way as Rust by using a dual license of `MIT OR Apache-2.0`. This practice demonstrates that you can specify multiple license identifiers separated by `OR` to have multiple licenses for your project.

With a unique name, the version, the author details that `cargo` new added when you created the crate, your description, and a license added, the `Cargo.toml` file for a project that is ready to publish might look like this:

![](bbox=[0.08, 0.56, 0.17, 0.59])

```
```
[package]
name = "guessing_game"
version = "0.1.0"
authors = ["Your Name <you@example.com>"]
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"
edition = "2018"

[dependencies]
```
```

Cargo’s documentation at https://doc.rust-lang.org/cargo/ describes other metadata you can specify to ensure others can discover and use your crate more easily.

# ### **Publishing to Crates.io**

Now that you’ve created an account, saved your API token, chosen a name for your crate, and specified the required metadata, you’re ready to publish! Publishing a crate uploads a specific version to https://crates.io/ for others to use.

Be careful when publishing a crate because a publish is *permanent*. The version can never be overwritten, and the code cannot be deleted. One major goal of https://crates.io/ is to act as a permanent archive of code so that builds of all projects that depend on crates from https://crates.io/ will continue to work. Allowing version deletions would make fulfilling that goal impossible. However, there is no limit to the number of crate versions you can publish.
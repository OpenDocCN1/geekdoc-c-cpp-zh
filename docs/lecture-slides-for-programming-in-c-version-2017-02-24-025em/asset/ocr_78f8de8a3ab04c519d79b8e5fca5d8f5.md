# Configuring User-Credential-Related Information

+   - To enable the global caching of user credentials for 1 hour (i.e., 3600 seconds), type:

```
git config --global \
credential.helper 'cache --timeout=3600'
```

+   - To disable all caching of user credentials (i.e., at the system, global, and repository levels) and purge any cached values, type:

```
git config --unset credential.helper
git config --global --unset credential.helper
git config --system --unset credential.helper
git credential-cache exit
```

+   - To ensure that prompting for user credentials employs standard input/output (as opposed to, say, a pop-up window), type:

```
git config --unset core.askPass
git config --global --unset core.askPass
git config --system --unset core.askPass
unset GIT_ASKPASS
unset SSH_ASKPASS
```
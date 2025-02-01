# Versioning
Keyper CLI uses [semantic versioning](https://semver.org/) to denote release versions[1](#1), indicating the state of backwards compatibility with previous versions and versions of the [Keyper Server](https://github.com/mlgupta/keyper).

## Major Versions
If releases of the Keyper Server API include in breaking changes, this project will attempt to adapt to them while maintaining backwards compatibility.  if maintaining backwards compatibility while supporting the breaking changes is not possible, or it results in excessive code logic branching, a new git branch with a name `stable-v<major-version>` will be created from the head of `main`, and the next release of Keyper CLI that supports the breaking changes will be a new major version. Fixes for bugs that exist in the latest and previous, [supported stable versions](#supported-versions) will be applied to both `main` and the `stable-v#` branches and new point releases made from each branch.

Example Scenario:
> Keyper CLI is currently at version 2.1.0, targeting Keyper 0.3.2 and there are features in development that have not been released for version 2.2.0 of Keyper CLI.  Before version 2.2.0 can be released, the Keyper Server sees version 0.4.0 released, which includes large scale changes to the API that can't reasonably be handled in Keyper CLI without breaking backwards compatibility with Keyper 0.3.2.
>
> The new features in development for version 2.2.# will be merged from `next` in to `main` as they are completed.  The addition of new features will be halted.  Once all the work-in-progress features have been released in the version 2.2.# line, work to add support for Keyper 0.4.0 will begin, and a new branch named `stable-v2` will be created - this will be used to track any bug-fixes in the version 2.2.# line, but will not have new features added to it.
>
> Work to adapt Keyper CLI to the breaking changes of Keyper 0.4.0 will begin in the `next` branch, and once complete, will be releases as version 3.0.0, and new the addition of new features can commence.  The new features will only support Keyper 0.4.0 or greater.

## Minor Versions
When a change to Keyper CLI results in a breaking change to the application's own public API (the commands, flags, and arguments) without breaking backwards compatibility[2](#2) with the Keyper Server/API, a new minor version will be released.  These changes will likely be the result of changes to OpenSSH dropping support for key algorithms, changes to third-party Go packages, or avoid command name conflicts when adding new features to Keyper CLI.  These minor version changes are intended to clarify documentation of differences between specific versions and help with user support.

Example Scenarios:
> A flag for an existing command has a spelling mistake, being `--algorhythm` instead of `--algorithm`.  After making a *point version* release to correct the mistake (see the first example for the [Point Versions](#point-versions) section below), a release removing the hidden alias will be made, and this will break backwards compatibility with the application's previous public API.
>
> OpenSSH remove support for using a specific encryption algorithm for generating keys, and so Keyper CLI removes it from the enumerated list of key types it can generate. Since this prevents a user who had been using that key type from doing so now, it is a breaking change and would require a *minor version* release.

## Point Versions
Point versions indicate releases of Keyper CLI that provide improvements or fixes for bugs without breaking backwards compatibility the application's own public API (the commands, flags, and arguments), or add minor post-execution improvements (prompting a user for something after the command has been executed, or updating an error message to clarify the cause or impact of the error).  These version will not require the user change their behaviour in order to use the application as they currently do and will not break compatibility the Keyper Server.

Example Scenarios:
> A flag for an existing command has a spelling mistake, being `--algorhythm` instead of `--algorithm`.  This would be corrected over multiple releases, the first one would be a *point version* release that replaces the `--algorhythm` flag with `--algorithm` but adds a hidden alias of `--algorhythm` so that both can be used interchangeably. This *point version* release does not break compatibility. The second release (explained in the first example  for the [Minor Versions](#minor-versions) section above) to remove the hidden alias would break backwards compatibility and would require a *minor version* release.
>
> OpenSSH deprecates an encryption algorithm for generating keys. A change is made to the `keyper keys new` command so that when you generate a key with that algorithm, you are warned that OpenSSH is deprecating that algorithm and support for it will be removed from Keyper CLI in the future. The addition of this message does not break compatibility.

## Preview Iterations
Ahead of the stable release of either major or minor versions, one or more alpha or beta preview iterations will be released.  These previews are intended for use by savvy users who use Keyper CLI for it's convenience (rather than as the only way they can achieve what it does) and have robust backup and restoration processes in place for their Keyper Server and own SSH keys and certificates.  The purpose of these previews is to solicit external feedback on the addition of new features and updates from experienced users ahead of a release to the general user base.  These Preview releases will be tagged from the short-lived `release`-branches created ahead of a stable release.

# Supported Versions
Supporting numerous stable branches is mentally taxing and time consuming, so this project places limits on how far back bug fixes will be ported.  At present, a maximum of three stable versions (including the latest current version) dating back a maximum of 12 months will be supported.

Example Scenarios:
> Keyper CLI has three existing stable branches: `main` (v3.0.#), `stable-v1` (v1.4.#), and `stable-v2` (v2.2.#). `stable-v1` was created 11 months ago, `stable-v2` was created 7 months ago. A new stable release 4.0.0 is made, resulting in `stable-v3` (v3.0.#) being created too. Support for `stable-v1` is dropped because 4.#.#, 3.0.#, and 2.2.# are now the three newer stable supported versions.
>
> Keyper CLI has four existing stable branches: `main` (v4.0.#), `stable-v1` (v1.4.#), `stable-v2` (v2.2.#), and `stable-v3` (v3.0.#). `stable-v1` was created 15 months ago, `stable-v2` was created 11 months ago, and `stable-v3` was created 4 months ago. 4.#.#, 3.0.#, and 2.2.# are less than 12 months old and are the only stable versions supported.
>
> Keyper CLI has four existing stable branches: `main` (v4.0.#), `stable-v1` (v1.4.#), `stable-v2` (v2.2.#), and `stable-v3` (v3.0.#). `stable-v1` was created 17 months ago, `stable-v2` was created 13 months ago, and `stable-v3` was created 6 months ago. 4.#.# and 3.0.# are less than 12 months old and are the only stable versions supported.

# Branches and Tags

## Integration and Release branches

### `main` branch
This is the branch from which releases to the current stable version will be made.

### `next` branch
This is the branch where bug-fixes and new features slated for release in the new stable version are integrated.  Immediately after a release of the current stable version is made (a pull request results in a merge in to the `main` branch) this `next` branch will be rebased on to the `main` branch to ensure the 

### `stable-v<major-version>` branches
These are the branches where bug-fixes slated for release in previous stable versions are integrated.

## Individual Work in Progress branches
The commits on these branches should have messages prefixed with an issue number so that after they have been squash-merged into the `next` branch, they can be easily cherry-picked into short-lived `release`-branches to be merged in to the `main` branch.

### `feat/<issue#>-<feature-description>`
These branches contain new features to be added to the latest stable version.

### `fix/<issue#>-<bug-description>` and `fix-v<major-version>/<issue#>-<bug-description>`
These branches contain bug-fixes for the latest stable version and back-ported bug-fixes for the supported stable versions.

## Tags
Tags for versioned releases will be prefixed with a `v`, followed by a semantic version.

The tag for the final release of a `stable-v<major-version>` branch will have the suffix `-final`.  This tag will be created once that release version exits support.

# Footnotes 
(Why does GitHub have support for footnote everywhere except the Wiki?!)

###### 1
Semantic Versioning - Keyper CLI uses the following format `v<Major#>.<minor#>.<point#>-<alpha|beta|final>.<alpha|beta-iteration#>` - examples `v2.5.4-final` `v3.0.0` `v3.1.2` `v3.2.0-alpha.1` `v4.0.0-beta.3` [Return Versioning](#Versioning)
###### 2
Backwards Compatibility - The ability to do execute a command in a new version the same way you did it in a previous version, without having to change the command parameters (commands, sub-commands, flags, and arguments) [Return to Minor Versions](#minor-versions)
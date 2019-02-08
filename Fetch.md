# Fetch

The `Fetch()` command is used as an advanced wrapper around the `FetchContent`
module included with CMake. `Fetch()` takes a special *dependency variable
reference*, which is in the form `PROVIDER{<recipe>,<options:...>}`. The exact
syntax of both `recipe` and `options` is different based on the `PROVIDER`
name. The current providers available are:

## `HUB` {: .label

 * `HUB` (GitHub)
 * `LAB` (GitLab)
 * `BIT` (BitBucket)
 * `SSH` (git clone over ssh)
 * `WEB` (git clone over https)
 * `BIN` (BinTray) (Not Yet Implemented)
 * `S3B` (S3 Bucket API) (Not Yet Implemented)
 * `URL` (Download Archive)
 * `ADD` (Add from subproject directory)
 * `SVN` (Subversion)
 * `CVS` (CVS)

Mercurial support is not currently provided, but will be in the near future.

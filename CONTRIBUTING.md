# Contribution Guide

crue follows the same licensing and rights rules as
[cue-lang/cue](https://github.com/cue-lang/cue/blob/master/CONTRIBUTING.md),
so that code can move between the two projects without friction.

The development workflow is not settled yet, so there are currently no rules
about issues, pull requests, or commit structure.

## License

crue is licensed under the Apache License, Version 2.0, the same license as
CUE. See [LICENSE](LICENSE).

## Developer Certificate of Origin

Contributions to crue must be accompanied by a [Developer Certificate of
Origin](https://developercertificate.org/); we are using version 1.1.

All commit messages must contain the `Signed-off-by` line with an email
address that matches the commit author. This line asserts the Developer
Certificate of Origin.

When committing, use the `--signoff` (or `-s`) flag:

```console
$ git commit -s
```

## AI assistance

Commits written with the help of an AI model must say so with an
`Assisted-by` trailer that names the model, the same trailer that
cue-lang/cue commits use:

```
Assisted-by: Claude Fable 5.2
Signed-off-by: Your Name <you@example.com>
```

An AI model cannot assert the Developer Certificate of Origin, so it must not
appear in `Signed-off-by`. The person who signs off the commit is responsible
for the whole change, including the parts an AI model wrote.

`Co-authored-by` is reserved for human co-authors.

## Copyright headers

Files in the crue repository don't list author names. Your name appears in the
git change log instead.

New files should use the standard copyright header with the current year
reflecting when they were added. Do not update the copyright year for existing
files that you change.

```
// Copyright 2026 The crue Authors
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
```

### Files ported from cue-lang/cue

A file that is ported from the Go implementation keeps the copyright line of
the original file unchanged, including its year, and states where it came from
directly below the header:

```
// Copyright 2018 The CUE Authors
//
// Licensed under the Apache License, Version 2.0 (the "License");
// ...
// limitations under the License.

// This file is a Rust port of cue/token/token.go from
// https://github.com/cue-lang/cue.
```

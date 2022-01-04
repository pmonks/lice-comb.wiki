## Usage FAQs

**Q.** How comprehensive and reliable is the license detection logic?  
**A.** While it makes a pretty good effort to find license information, this logic is no substitute for a forensic software license compliance service (such as [WhiteSource](https://www.whitesourcesoftware.com/), [fossa](https://fossa.com/), [SourceAuditor](https://sourceauditor.com/compliance/index.php/legal-and-compliance-professionals/), [nexB/scancode](https://github.com/nexB/scancode-toolkit) etc.).  It is, however, substantially cheaper than some of those services (i.e. free), substantially easier to use (it's just a library, not an entire application), and substantially better supported through [existing Clojure tooling](https://github.com/pmonks/tools-licenses).

**Q.** How does it work?  
**A.** The highest level API ([`lice-comb.deps/deps-licenses`](https://pmonks.github.io/lice-comb/lice-comb.deps.html#var-deps-licenses)) takes as input a tools.deps "lib map" (as returned by various functions in the [`tools.deps.alpha` API](https://clojure.github.io/tools.deps.alpha/clojure.tools.deps.alpha-api.html)), and for each dependency contained therein scans that dependency for licenses.

For `:mvn` type dependencies, this involves:
1. reading the pom file for that dependency (and, optionally, its parent pom(s)), and pulling out the data in any `<licenses>` elements that are found
2. if the pom and any parent pom(s) don't contain any `<licenses>`, the dependency's JAR file(s) are scanned for [probable license files](https://github.com/pmonks/lice-comb/blob/main/src/lice_comb/files.clj#L30-L37), and the license(s) (if any) in each one are identified.

For `:deps` (git coord) type deps, this involves scanning the cloned git repository on disk, looking for [probable license files](https://github.com/pmonks/lice-comb/blob/main/src/lice_comb/files.clj#L30-L37), and then identifying which license(s) (if any) are in each one.

In both cases, detected licenses are canonicalised against the [SPDX license list](https://spdx.org/licenses/), and (with a few exceptions) the results are SPDX license identifiers.  At the time of writing, the exceptions are:
* `NON-SPDX-Public-Domain` - [SPDX legal counsel have determined that public domain declarations are not legalistically a licensing mechanism](https://wiki.spdx.org/view/Legal_Team/Decisions/Dealing_with_Public_Domain_within_SPDX_Files), and have declined to assign an identifier for it. Because many works released into the public domain contain no other identifiable licensing information, I've elected to use this fake identifier to clearly signal such works, since (for example) the [Apache Software Foundation has a slightly different take on whether public domain works can be legally used in downstream Apache-licensed works or not](https://www.apache.org/legal/resolved.html#handling-public-domain-licensed-works).
* `NON-SPDX-Unknown (name)` - this pattern is used when a license name is read out of a pom file, but `lice-comb` can't match it to any known license.  I consider this a bug in almost all cases, so if you see this, [please raise an issue](https://github.com/pmonks/lice-comb/issues/new?assignees=pmonks&labels=unknown+licenses&template=Unknown_licenses.md) and provide the pom or dependency that resulted in this license appearing.

**Q.** How is pom license information canonicalised?  
**A.** For each `<license>` element in a pom (or its parent poms), the `<url>` is looked up in the SPDX license list and if there's a match, that match is used.  If there's no match the `<name>` is used to perform a match against the license names in the SPDX license list plus a set of common [aliases](https://github.com/pmonks/lice-comb/blob/data/spdx/aliases.edn), and again if there's a match, that match is used.  Note that both of these matching steps do some simplification to avoid false negatives due to typos, whitespace, etc.

**Q.** How are freeform license text files (LICENSES, COPYING, etc.) canonicalised?  
**A.** The logic pulls out the first two non-blank lines of content in the file, attempts to match it against the official license names in the SPDX license list, and if there's no match, uses a set of common [aliases](https://github.com/pmonks/lice-comb/blob/data/spdx/aliases.edn) to try to determine the license.

**Q.** Why not use [SPDX's matching guidelines](https://spdx.dev/license-list/matching-guidelines/) for these files? That seems like a more robust approach.  
**A.** [That is absolutely being considered](https://github.com/pmonks/lice-comb/issues/3).  I'd love to hear your comments / thoughts / suggestions, especially on how to implement this efficiently; the SPDX approach requires matching every probable license text against _every_ license template (since some license texts actually include multiple licenses - something `lice-comb` is currently unable to detect).

**Q.** Are files containing [SPDX documents](https://spdx.dev/resources/use/#documents) read by `lice-comb`?  
**A.** [Not yet](https://github.com/pmonks/lice-comb/issues/4).  While I consider this "low-hanging fruit" to implement, the sad reality is that the use of such documents is not widespread in the JVM ecosystem so the benefit is also low.

**Q.** What if an artifact includes licenses from other software it depends upon / incorporates? Won't that be mis-reported as a license for the dependency that artifact is part of itself?  
**A.** If those licenses are placed in [probable license files](https://github.com/pmonks/lice-comb/blob/main/src/lice_comb/files.clj#L30-L37), then yes they will.  Sadly the vast majority of JVM-ecosystem libraries (including Clojure libraries) don't yet use things like SPDX to express those kinds of more complex / nuanced licensing situations, so there's no deterministic way for a tool (any tool) to detect whether any given license fragment found in an artifact refers to that artifact or something upstream.  All I can suggest is that you treat dependencies that have multiple detected licenses as something that will need further manual investigation.

**Q.** But I'm using an upstream dependency that requires me to include their license in my derivative work; how should I handle this?  
**A.** For starters make it easy for someone to manually figure out that that's what's going on; you might have some explanatory text in your README, or place the upstream dependency's license text in some kind of "namespaced" folder structure, or wotnot.  You might also consider putting those license texts in a file that `lice-comb` doesn't scan for license fragments (`NOTICES` is a good choice, for example).

**Q.** `lice-comb` is not detecting a license for something that it should (a license name, text, or a `tools.deps` dependency that I suspect has a license). What should I do?  
**A.** **[Please raise an issue here!](https://github.com/pmonks/lice-comb/issues/new?assignees=pmonks&labels=unknown+licenses&template=Unknown_licenses.md)**
This happens when there is no identifiable license information in the dependency's artifacts AND the dependency has no fallback information either.  By raising a bug including the input(s) that produced the incorrect output, you give me the opportunity to manually determine the licenses for those dep(s) and update the [fallback list](https://github.com/pmonks/lice-comb/blob/data/deps/fallbacks.edn) accordingly.

**Q.** How does this differ from the license detection logic in recent versions of `tools.deps`?  
**A.** The license detection logic in `tools.deps` only considers the `<licenses>` block in the deployed pom file for each dependency, which means that it won't detect any licenses in dependencies that don't include that metadata in their pom (even though they may, for example, include a `LICENSE` file inside their deployed JAR), nor can it detect licenses in git coordinate style dependencies at all.  This matters because some Maven repositories (notably [Clojars](https:/clojars.org/)) don't mandate `<licenses>` metadata in the poms of artifacts they host.  It also has a smaller set of [SPDX license id canonicalisation patterns](https://github.com/clojure/tools.deps.alpha/blob/f7f86ea757585ab5b28ccef7c4d77b0201a60522/src/main/clojure/clojure/tools/cli/api.clj#L148-L176).

## Contributor FAQs

**Q.** Do you accept contributions?  
**A.** Absolutely - I'm a strong believer in the true value of open source being two-way _collaboration_, not just a shallow one-way _publishing_ mechanism (IMO the latter is better described as "free software", not "open source").  That said, open source collaboration isn't some kind of anarchistic "wild west"; contributions are expected to meet the [contributing guidelines](https://github.com/pmonks/lice-comb/blob/main/.github/CONTRIBUTING.md) and I reserve the right to reject any contribution (in which case I will endeavour to provide a rationale for the rejection).

**Q.** How do I build and/or test `lice-comb`?  
**A.** `lice-comb` uses `tools.build`. You can get a list of available tasks by running:

* `clojure -A:deps -T:build help/doc`

Of particular interest are:
* `clojure -T:build test` - run the unit tests
* `clojure -T:build lint` - run the linters (clj-kondo and eastwood)
* `clojure -T:build ci` - run the full CI suite (check for outdated dependencies, run the unit tests, run the linters)
* `clojure -T:build install` - build the JAR and install it locally (e.g. so you can test it with downstream code)

**Q.** When running the tests, I get warnings logged with the message `Unable to find a license for 'BSD'`. Is this a bug?  
**A.** No. The license string "BSD" is ambiguous (there are several legally distinct forms of the BSD license), so `lice-comb` deliberately doesn't attempt to guess which one is meant when presented with that value.  For those tests where a dependency was provided that uses this ambiguous license name (e.g. `org.ow2.asm/asm`), a manually verified [fallback](https://github.com/pmonks/lice-comb/blob/data/deps/fallbacks.edn) is used to disambiguate.
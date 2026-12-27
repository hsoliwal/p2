# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Eclipse Equinox p2 - Agent Instructions

Guidance for AI agents building, testing and changing this repository (Tycho/Maven based).

## Rules

* Always use Maven (`mvn`), online, with `package` or `verify`. Never `compile` only, never `-o`, no hand-rolled `javac`/`java -jar`.
* Use JDK 25 for Maven, as CI does (see "Java version").
* Always pass `-Dtycho.baseline.replace=none` when you want to see your own changes (see "Baseline replacement").
* Tests run in the `verify` phase (`eclipse-test-plugin`), not in `test`.
* Always list the reactor modules explicitly (`-pl <module> -am`), never build a single module without `-am` (see "Building single modules").
* Redirect Maven output to a file and grep it; a single run produces thousands of lines (e.g. `Resolving MavenDependencyRoots`).
  The ~240 lines of JVM flags at the top come from `.mvn/jvm.config` (`-XX:+PrintFlagsFinal`) and are noise.
* If your change has no effect: check `mvn -v`, that `replaced with the baseline` does not occur in the log, that the changed bundle and the module under test are in the `Reactor Summary`, and that a `Tests run:` line for your class exists.

## Quick start (commands)

```sh
export JAVA_HOME=<path to a JDK 25>        # confirm with the "Java version" line of `mvn -v`
# Package a bundle and everything it needs, no tests:
mvn -B -pl bundles/<bundle> -am package -DskipTests -Dtycho.baseline.replace=none
# Run one test class (tests are in bundles/org.eclipse.equinox.p2.tests):
mvn -B -pl bundles/org.eclipse.equinox.p2.tests -am verify \
    -Dtest=<TestClass> -Dsurefire.failIfNoSpecifiedTests=false -Dtycho.baseline.replace=none \
    > /tmp/build.log 2>&1; grep -n "Tests run:\|BUILD\|ERROR" /tmp/build.log | tail -30
# Did Tycho throw away my changes? Must print 0:
grep -c "replaced with the baseline" /tmp/build.log
```

## Java version

* Build with JDK 25, as CI does; Tycho 5.x itself needs at least JDK 21.
  Maven uses `JAVA_HOME` (when set) rather than the `java` on the `PATH`, so check `mvn -v`.
  If it points to an older JDK, look for installed ones (e.g. `/usr/lib/jvm`, `/opt/java`, SDKMAN) or ask the user.
* With an older JDK (e.g. 17) Maven fails immediately: `TychoFeatureMapping has been compiled by a more recent version of the Java Runtime (class file version 65.0)`.
* Bundles are compiled and tests are forked with the JDK running Maven.
  CI additionally passes `-Pbree-libs` (compile against the BREE JRE libraries via the machine-specific `~/.m2/toolchains.xml`); add it only when BREE-specific compile errors matter.

## `.mvn` configuration (picked up automatically from the repo root)

* `.mvn/jvm.config`: `-XX:+PrintFlagsFinal -Xmx2g`.
* `.mvn/maven.config`:
  * `-Pbuild-individual-bundles` resolves dependencies not found in the reactor from the Eclipse I-build p2 repository (`eclipse-sdk-repo`, https://download.eclipse.org/eclipse/updates/4.42-I-builds/). It is already active; nothing else needs to be set up.
  * `-Dtycho.localArtifacts=ignore` makes Tycho ignore artifacts of this repo previously installed in `~/.m2`, so `mvn install` of module A followed by `mvn -pl B` does NOT make B see A. Both have to be in the same reactor invocation.
  * `-Dtycho.surefire.deleteWorkDir=true` wipes the test work dir after each run.
* Do not edit these files to work around a problem, pass `-D`/`-P` options on the command line instead.

## Building single modules

* This repository is built standalone (CI, see `Jenkinsfile`: `mvn clean verify -Pbree-libs -Papi-check -Pjavadoc`), not inside `eclipse.platform.releng.aggregator`, of which it is a submodule (`equinox.p2`).
  The `relativePath ../eclipse-platform-parent` of the root `pom.xml` does not exist here, so the parent POM comes from `~/.m2` or repo.eclipse.org and may be stale.
  Changes to the parent are only seen here after installing it into `~/.m2` from the aggregator; this is rarely needed for p2 work.
* Everything not in this repo is downloaded from the I-build repository and Maven Central, so the first build needs network access.
* `mvn -pl <module> -am ...` builds the module plus all upstream modules from this repo from source (reactor resolution).
* `mvn -pl bundles/org.eclipse.equinox.p2.tests verify` without `-am` fails with `Missing requirement: ... requires 'osgi.bundle; org.eclipse.equinox.frameworkadmin.test 1.0.0' but it could not be found`:
  bundles that exist only in this repo are not in the I-build repository, and `localArtifacts=ignore` hides `~/.m2`.
  Even where it resolves, a module built without `-am` is compiled and tested against the I-build binaries of its p2 dependencies, not your working tree.
* With `-am` and `-Dtest=X`, upstream modules without a matching test fail, so add `-Dsurefire.failIfNoSpecifiedTests=false`.
* Whole-repo `mvn clean verify -DskipTests` works (see `README`) but is much slower than `-pl ... -am`.

## Baseline replacement (the main trap)

Symptom: build is green but your change is not in the jar, the tests, or the product built from the features.

Cause: the parent POM configures `tycho-p2-plugin` with `baselineRepositories` (the I-build repository).
In the `package` phase (goal `p2-metadata-default`) Tycho looks up every bundle/feature by id and version there.
If the same `major.minor.micro` exists, the freshly built jar (and the `-sources` jar) is silently overwritten with the baseline jar.
Everything downstream consumes the replaced artifact: the tests, features that include the bundle, and the test product materialized from those features (`reconciler.product` in `org.eclipse.equinox.p2.tests`, built in `pre-integration-test`).
In a clean standalone run of `-pl bundles/org.eclipse.equinox.p2.tests -am` about 28 modules are replaced.

Log output (INFO level, no failure):

```
[WARNING] MavenProject: org.eclipse.platform:org.eclipse.equinox.p2.core:2.13.300-SNAPSHOT ...: baseline and build artifacts have same version but different contents
[INFO] MavenProject: ...
    The main artifact has been replaced with the baseline version.
```

Diagnose: `grep -n "replaced with the baseline\|No baseline version" /tmp/build.log`.

Fix, pick one:

1. `-Dtycho.baseline.replace=none` on the command line. No replacements happen; the warning about differing content stays and is harmless.
2. Bump the `Bundle-Version` in `META-INF/MANIFEST.MF` (bundles are pomless, so the manifest is the only place), e.g. p2.core 2.13.300 -> 2.13.400.
   Tycho then logs `No baseline version <id>:<version>` and keeps your build.
   Do this only if the bump is a legitimate part of the change (see "API and versions") and bump the including features when required; never only to make a test run.

Does NOT work: `-Dtycho.baseline=disable` (the parent POM hard-codes `<baselineMode>warnCommon</baselineMode>`, which wins over the CLI property), `-U`, `mvn clean` or wiping `~/.m2` (it is not a stale cache).
`-Pjavac` disables the baseline in the parent but also switches the compiler; do not use it for this purpose.

Never commit `-Dtycho.baseline.replace=none` into a POM or `.mvn` file; CI relies on the baseline.

## Running tests

* Main test bundle: `bundles/org.eclipse.equinox.p2.tests` (`eclipse-test-plugin`, so `verify` is required).
  Other test modules (`*.tests.ui`, `*.tests.discovery`, `*.tests.verifier`, `org.eclipse.equinox.frameworkadmin.test`) are pomless.
* Single class: `-Dtest=StringHelperTest` (simple class name); the default is `testClass=org.eclipse.equinox.p2.tests.AutomatedTests`, which takes very long, avoid it unless asked.
* A successful targeted run takes about 40-70 seconds with `-am`; the log line `Tests run: N, Failures: 0, ...` is the proof that tests ran. Reports are in `<bundle>/target/surefire-reports`.
* UI tests need a display (CI uses `xvnc`).
* Network-related tests may fail without internet; judge by whether the failure relates to your change.

## API and versions

* This repo uses PDE API tooling. Do not break public API (packages not `x-internal`); new public API needs `@since` with the next bundle version. Prefer changing `internal` packages.
* Do not bump bundle versions drive-by; version bumps are done per release stream (`Version bump(s) for ...` commits) or when API changes require it.

## Code and commit style

Follow the surrounding code first; keep every change small and focused on the task.

* **Commits:**
  * Do not commit on your own initiative. Finish the task and suggest a commit message (subject and body) to the user instead.
  * If asked to commit, show the user the commit message and let them review it before committing, unless they explicitly said to go ahead.
  * Subject: imperative, <= ~72 characters, no trailing period, no prefixes (e.g. `Read p2 trust preferences without IPreferencesService`).
  * Body: always include one, even for trivial changes. Explain *why* (problem, motivation), not *what* the diff does; wrap at ~72 characters; reference issues as `Fixes: https://github.com/eclipse-equinox/p2/issues/<n>`.
  * One logical change per commit, no unrelated formatting or cleanup mixed in.
  * AI disclosure: end the message with an `Assisted-by: <Provider> <Model-Family> (<Version/ID>)` trailer naming yourself, e.g. `Assisted-by: GitHub Copilot (GPT-4o-2024-08-06)`; give as much of it as you know. Add further trailers such as `Co-authored-by:` only if the user or your tooling requires it.
* **Java:** tabs for indentation, keep the existing license header (EPL-2.0 with `SPDX-License-Identifier`) and update the copyright year range of files you modify; do not reformat untouched code.
  Use public or package-private top-level types instead of inner classes/interfaces/records (project preference).
* **Javadoc and comments:** short; one or two sentences on what a method does and anything non-obvious (units, null handling, threading, exceptions).
  No Javadoc for trivial getters/overrides; comment *why*, never *what*; no commented-out code.
* **Tests:** add or adjust a focused JUnit test for behaviour changes in `bundles/org.eclipse.equinox.p2.tests`, preferably in an existing test class; do not weaken or delete existing tests to make a build pass.
* **Hygiene:** `target/` and `.tycho-consumer-pom.xml` are git-ignored; do not commit `bin/`, build logs or other stray files, check `git status` before finishing.
* **Markdown:** start each sentence on a new line; pad tables so they are readable as plain text.

## Generative AI (Eclipse Foundation guidelines)

This project follows the [Eclipse Foundation Generative AI usage guidelines](https://www.eclipse.org/projects/handbook/#genai).
The human committer stays responsible for everything that is contributed; make that easy for them:

* **Transparency:** disclose AI involvement with the `Assisted-by:` commit trailer (format above).
  For new files that are largely or entirely AI-generated, ask the user whether the handbook's header with the "AI Disclosure" note (`SPDX-License-Identifier: EPL-2.0 and CC0-1.0`) should be used; the copyright holder is the responsible human, never invent a name.
* **Verification:** the output must be reviewable and verified. Run the relevant tests (see above), do not claim success without evidence, and point out what you did not verify.
* **IP cleanliness:** do not copy code from other projects or from memory of other sources; write it yourself or stop and ask. Do not add new third-party dependencies, bundled libraries or binaries without the user's explicit agreement, they require IP due diligence.
* **Confidentiality:** do not put secrets, credentials, personal data or other confidential content into code, commits, logs or issues.
* **No autonomous publishing:** do not push, open or merge pull requests, or write to issue trackers on your own; a human reviews and submits.



<!-- MOP-RDE-1 -->
## MOP-RDE-1 · Recursive design and verification

For each work item, including repairs, proposals, documentation and tests, apply these four steps at the smallest affected scope. Keep the record proportional to the change.

1. Discover the requirement, actor, nouns, verbs, constraints, source revision, open questions and acceptance conditions.
2. Structure the high-level design. Identify owners, services, interfaces, trust boundaries and affected callers.
3. Realize the detailed design. Check existing libraries, donors and recipes before adding code. Record the selected stack, middleware, algorithm, provenance, license and compatibility gaps. Preserve existing contracts.
4. Validate with positive and negative cases. Trace intent down to the changed unit and evidence back to its consumers. Record diff, lint, compile, tests and runtime results separately. Distinguish PASS, FAIL, HOLD, NOT_RUN and NOT_COVERED. Treat summaries and model suggestions as candidates.

Turn each unresolved, contradicted or withdrawn FAQ into a source-linked requirement for the next pass. Recheck affected dependents until no new questions arise. A stable list can still have open work. Respect stricter local rules, privacy, licensing and approval requirements. This guidance grants no access or release authority.
<!-- /MOP-RDE-1 -->

## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->

<!-- SYNEXIA-LDD-1:begin -->
## Account-wide engineering invariant — LDD (Log-Driven Scaffolding Development)
Canonical policy: https://github.com/hsoliwal/com.synexia/blob/develop/docs/M3-SCALE/invariants/SYNEXIA-LDD-1.md
Event contract: https://github.com/hsoliwal/com.synexia/blob/develop/docs/M3-SCALE/invariants/SYNEXIA-LDD-EVENT-1.schema.json
Executable orchestrator: `synexia-ldd` in the canonical Synexia Maven reactor.

This invariant applies to every repository, project, agent, source tree, build, test, documentation set, example, diagram and research artifact owned or maintained in this account. Treat chat, prompt, issue, TODO, FAQ and document requests as typed, source-linked intent. Pin the source revision, allowed scope, contract and acceptance gates before changing anything.

Drill down ACCOUNT → REPOSITORY → PROJECT → MODULE → PACKAGE → FILE → CLASS → METHOD → BEHAVIORAL ATOM. Imports are file-level dependency nodes; callers/callees, dependencies, implementations, tests and documentation are cross-cutting graph edges. Apply the same drill-down to documentation and requirements. Inventory existing implementations and seal contracts before scaffolding. Stub only missing behavior; delegate to an authorized reference when appropriate, otherwise fail explicitly as UNIMPLEMENTED. Never replace working behavior with fake-success stubs.

At every drill-down and drill-up boundary, capture bounded, redacted, source-bound JSONL events: run/scope/parent/atom IDs, sequence, event kind, revision and content hashes, contract ID, caller/callee/dependency/doc/test edges, input/output digests, observed effects and exceptions, tool/recipe, gate disposition, evidence refs, coverage and unresolved TODOs. Do not log secrets, credentials, tokens or unredacted personal data. Logs describe exercised observations; they do not prove unobserved behavior. Hashes, summaries and model outputs are candidates, not equivalence proofs.

Use existing M3/MOP/OpenRewrite recipes, FLLDCIM/BLLSE, CPULLM CPU/local tools, M3 text/Unix pipeline, regex/AST/compiler attribution, indexes and Luhn/Sumy summarizers first. Send only the smallest typed residue to a model. Atomize and patternize one source-bound scope per pass, preserve API/ABI and observable behavior, keep one writer, and improve reusable owning recipes. Drill back up atom → file → package → module → project → repository; reopen reverse caller/callee/dependency/test/document closure.

Only current, executed, source-bound diff/lint/compile/test/contract/integration/runtime/fixed-point evidence can PASS. FAIL, HOLD, NOT_RUN and NOT_COVERED remain distinct. Diagnostic instrumentation is candidate/test-only and must not ship in product postimages without separate approval and verification. Emit a checkpoint and next bounded TODO after each pass. This rule is additive: stricter local contracts, license/provenance, security, branch protection and workspace lease rules remain controlling. Policy installation is not implementation or execution proof.
<!-- SYNEXIA-LDD-1:end -->

<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1: donor-first, debug-log-driven scaffolding — all modules
For any bug, doc, enhancement, proposal, test or refactor, compare pinned qualified implementations, forks, recipes, licenses and contracts before inventing. Prefer reuse > composition > bridge > adaptation > fork > typed residue implementation. M3/MOP, FAQDD, SYNEXIA-LDD, knowledge compiler, deterministic CPU-first parsing/dedup and Luhn/Sumy; bounded untrusted CpuLLM only for unresolved typed gaps. Drill project>module>package>class>method>imports/caller/callee; scaffold typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured correlation-bound debug statements and trace comparison to find first divergence. Redact secrets, avoid production log bloat; logs are evidence not semantic authority. Preserve behavior, upstream licensing and stricter nested rules. Bottom-up independent diff/lint/compile/test/runtime/privacy/license gates; NOT_RUN!=PASS. Maven-first, OpenAPI-first only for established HTTP. Improve recipes themselves, commit permitted source/fixtures/redacted evidence to GitHub and mirror to Drive; no archives or unverified claims.
<!-- /M3-DCD-LDD-1:2026-12-26 -->

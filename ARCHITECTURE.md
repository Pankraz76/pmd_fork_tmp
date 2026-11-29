# PMD Architecture

This document gives contributors a top-down picture of how PMD 7 is put together: what it talks to, which modules
exist, how one file travels from disk to a report line, and where to change what. It follows the twelve sections of
[arc42](https://arc42.org/overview). The diagrams are UML and [C4](https://c4model.com) diagrams (context, container,
component) written in [PlantUML](https://plantuml.com); see [Diagrams](#diagrams) for how to change them. It complements the user docs and the developer docs in
[`docs/pages/pmd/devdocs`](docs/pages/pmd/devdocs).

Source links point to the code by path; class names are stable entry points to search for in your IDE.

## 1. Introduction and goals

PMD is a source code analyzer. It runs **rules** (Java classes or XPath expressions) against the **AST** of each
source file and reports **violations**. It also ships **CPD**, a copy-paste detector that works on tokens instead
of ASTs.

Goals visible in the code and docs:

- **Many languages, one engine.** `pmd-core` knows nothing about Java or Apex; every language is a plug-in module.
- **Easy rule writing.** Rules can be written as XPath expressions without Java code, and tested with plain XML
  test files.
- **Embeddable.** Besides the CLI, PMD runs inside Maven, Gradle, Ant, IDEs and CI through the `PmdAnalysis` Java
  API ([tools](docs/pages/pmd/userdocs/tools/tools.md)).
- **Fast on large code bases.** Multi-threaded file processing and an optional incremental analysis cache.

Stakeholders: users who run PMD (directly or via a build tool), rule authors, language module authors, and the
maintainers of tools that embed PMD.

## 2. Constraints

- **Java 8** is the minimum runtime and compile target (`maven.compiler.release` in [`pom.xml`](pom.xml),
  `java_run_version` in [`docs/_config.yml`](docs/_config.yml)).
- **Build:** Maven via the wrapper `./mvnw`, one multi-module build; building needs Java 21+
  ([CONTRIBUTING.md](CONTRIBUTING.md)).
- **Languages for development:** Java; Kotlin is allowed under the rules of
  [ADR 2](docs/pages/pmd/projectdocs/decisions/adr-2.md) (used for example in `pmd-lang-test`).
- **API compatibility:** semantic versioning and the public/internal split of
  [ADR 3](docs/pages/pmd/projectdocs/decisions/adr-3.md). Packages containing `internal` or `impl` are not public
  API, so this document names such classes only to help you find your way, not as stable API.
- **Grammars:** parsers are generated from JavaCC (`src/main/javacc`) or ANTLR (`src/main/antlr4`) grammars, or
  wrap an external parser.

## 3. Context and scope

![PMD system context (C4 level 1)](docs/images/devdocs/architecture/c4-context.svg)

In scope: the CLI, the analysis engine, all language modules, CPD, rule tests, the binary distribution and the rule
docs generator. Out of scope: the rule designer ([pmd/pmd-designer](https://github.com/pmd/pmd-designer), see
[`pmd-ui/README.md`](pmd-ui/README.md)) and the build tool plugins, which live in their own projects.

## 4. Solution strategy

| Goal | Approach |
|---|---|
| Many languages | A `Language` per module, found through `java.util.ServiceLoader` (`META-INF/services/net.sourceforge.pmd.lang.Language`); a `LanguageProcessor` per language and run owns its services. |
| Easy rules | Rules work on ASTs; XPath rules run on [Saxon](https://www.saxonica.com) over the same AST; XML test files. |
| Fast | One AST pass builds a `TreeIndex` (rule chain), then each rule visits only its node types; files run in parallel; cache skips unchanged files. |
| Robust | An error in one file or rule is reported and the run continues (exit code `5`). |
| Embeddable | Results stream through listeners (`GlobalAnalysisListener`, `FileAnalysisListener`); a `Report` is built only on request. |
| Duplicates | CPD is a separate token-based pipeline that only needs a lexer per language. |

## 5. Building block view

### Level 1: containers (C4 level 2)

![PMD modules (C4 level 2)](docs/images/devdocs/architecture/c4-container.svg)

| Module | Role |
|---|---|
| `pmd-core` | Analysis engine, language API, rule API, rulesets, reporting, renderers, cache, CPD core. |
| `pmd-cli` | The `pmd` command line (`PmdCli`, subcommands `check`, `cpd`, `designer`, `cpd-gui`, `ast-dump`). |
| `pmd-ant` | Apache Ant integration. |
| `pmd-java`, `pmd-apex`, ... | One module per language: parser, AST, language services, rules, CPD lexer. Some only support CPD. |
| `pmd-languages-deps` | Aggregates all language modules as dependencies. |
| `pmd-test` | Rule test framework (`PmdRuleTst`, `RuleTst`). |
| `pmd-test-schema` | Parser for the XML rule test format, without JUnit dependencies. |
| `pmd-lang-test` | Kotlin helpers for testing parsers and ASTs (`BaseParsingHelper`, `BaseTreeDumpTest`, AST matcher DSL). |
| `pmd-dist` | Binary distribution: assemblies (`pmd-bin.xml`, `pmd-src.xml`), `pmd` / `pmd.bat` scripts, default config. |
| `pmd-doc` | Generates the rule documentation (`RuleDocGenerator`) and checks docs links. |

### Level 2: components of pmd-core (C4 level 3)

![pmd-core components (C4 level 3)](docs/images/devdocs/architecture/c4-component-core.svg)

| Component | Package (in `net.sourceforge.pmd`) |
|---|---|
| `PmdAnalysis` | root package |
| `RuleSetLoader`, `RuleSet`, `Rule` | `lang.rule` |
| `RuleSets`, `RuleApplicator`, `TreeIndex` | `lang.rule.internal` |
| `FileCollector`, `TextFile`, `TextDocument` | `lang.document` |
| `Language`, `LanguageProcessor`, `LanguageProcessorRegistry`, `LanguageVersionHandler` | `lang` |
| `BatchLanguageProcessor`, `AbstractPMDProcessor`, `PmdRunnable`, module base classes | `lang.impl` |
| `GlobalAnalysisListener`, `FileAnalysisListener`, `Report`, `ViolationSuppressor` | `reporting` |
| `Renderer` and implementations | `renderers` |
| `AnalysisCache`, `FileAnalysisCache` | `cache.internal` |
| `CpdAnalysis`, `CpdLexer`, `MatchAlgorithm`, CPD renderers | `cpd` |

### Anatomy of a language module

Taking `pmd-java` as example:

| Piece | Where |
|---|---|
| Language entry point | `JavaLanguageModule` (extends `LanguageModuleBase`, implements `PmdCapableLanguage`, `CpdCapableLanguage`) |
| Service registration | `src/main/resources/META-INF/services/net.sourceforge.pmd.lang.Language` |
| Grammar | `src/main/javacc/Java.jjt` |
| AST | `net.sourceforge.pmd.lang.java.ast` |
| Language processor and services | `lang.java.internal.JavaLanguageProcessor`; `LanguageVersionHandler` methods `getParser()`, `getXPathHandler()`, `getExtraViolationSuppressors()`, `getLanguageMetricsProvider()`, `getDesignerBindings()` |
| Semantic layers | `lang.java.symbols`, `lang.java.types`, `lang.java.metrics` |
| CPD lexer | `lang.java.cpd` |
| Rules | `lang.java.rule.<category>` and `src/main/resources/category/java/<category>.xml` |

Simpler languages extend `SimpleLanguageModuleBase` (for example `SwiftLanguageModule`), and CPD-only languages
extend `CpdOnlyLanguageModuleBase`. Step-by-step guides:
[JavaCC language](docs/pages/pmd/devdocs/major_contributions/adding_a_new_javacc_based_language.md),
[ANTLR language](docs/pages/pmd/devdocs/major_contributions/adding_a_new_antlr_based_language.md),
[CPD-only language](docs/pages/pmd/devdocs/major_contributions/adding_new_cpd_language.md),
[dialect](docs/pages/pmd/devdocs/major_contributions/adding_a_dialect.md).

### Anatomy of a rule

- **Java rules** extend a language base class such as `AbstractJavaRulechainRule` (which declares the node types to
  visit) and report through the `RuleContext`.
- **XPath rules** need no Java code: the category XML declares
  `class="net.sourceforge.pmd.lang.rule.xpath.XPathRule"` and an `xpath` property.
- **Properties** are declared with property descriptors and can be set per rule in the ruleset XML
  ([defining properties](docs/pages/pmd/userdocs/extending/defining_properties.md)).
- **Registration:** each rule is declared in `category/<lang>/<category>.xml`; that is what users reference in
  their rulesets.

Files to touch when adding a Java rule `FooRule` in category `bestpractices`:

1. `pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/bestpractices/FooRule.java` (skip for XPath rules)
2. `pmd-java/src/main/resources/category/java/bestpractices.xml`: the `<rule>` entry
3. `pmd-java/src/test/java/net/sourceforge/pmd/lang/java/rule/bestpractices/FooTest.java`: an empty class
   extending `PmdRuleTst`
4. `pmd-java/src/test/resources/net/sourceforge/pmd/lang/java/rule/bestpractices/xml/Foo.xml`: the test cases

See also [rule guidelines](docs/pages/pmd/devdocs/major_contributions/rule_guidelines.md) and
[writing rules](docs/pages/pmd/userdocs/extending/writing_rules_intro.md).

## 6. Runtime view

### Start-up

![Start-up of pmd check](docs/images/devdocs/architecture/seq-startup.svg)

1. [`PmdCli`](pmd-cli/src/main/java/net/sourceforge/pmd/cli/PmdCli.java) hands the arguments to picocli.
   [`PmdRootCommand`](pmd-cli/src/main/java/net/sourceforge/pmd/cli/commands/internal/PmdRootCommand.java) lists the
   subcommands; `check` is
   [`PmdCommand`](pmd-cli/src/main/java/net/sourceforge/pmd/cli/commands/internal/PmdCommand.java), which builds a
   `PMDConfiguration`.
2. [`PmdAnalysis.create`](pmd-core/src/main/java/net/sourceforge/pmd/PmdAnalysis.java) adds the configured
   renderer, loads the rulesets through `RuleSetLoader` and collects files into a `FileCollector`. `PmdAnalysis` is
   also the public API for embedding PMD (see its class javadoc).
3. `PmdAnalysis.performAnalysisImpl` filters files to the languages that have rules, tees all listeners (renderers,
   user listeners, report builders, `AnalysisCacheListener`) into one `GlobalAnalysisListener`, reports
   dysfunctional rules as configuration errors, and creates a `LanguageProcessorRegistry` that starts only the
   applicable languages and their dependencies.
4. For each language it calls `LanguageProcessor.launchAnalysis(AnalysisTask)`. All processors get the same task
   with all files; each picks its own.

### The life of one file

![The life of one file](docs/images/devdocs/architecture/seq-file.svg)

- **Threading.** [`AbstractPMDProcessor.newFileProcessor`](pmd-core/src/main/java/net/sourceforge/pmd/lang/impl/AbstractPMDProcessor.java)
  returns a `MultiThreadProcessor` when `--threads` is greater than 0 (default `1C`, one thread per core) and a
  `MonoThreadProcessor` for `--threads 0`.
- **Per file.** [`PmdRunnable.run`](pmd-core/src/main/java/net/sourceforge/pmd/lang/impl/PmdRunnable.java) opens a
  `FileAnalysisListener`, skips the file if no ruleset applies, consults the analysis cache, and otherwise parses and
  applies the rules. A semantic error reported during parsing turns into a processing error and rules are skipped.
- **Rule chain.** [`RuleApplicator`](pmd-core/src/main/java/net/sourceforge/pmd/lang/rule/internal/RuleApplicator.java)
  walks the AST once and indexes nodes in a
  [`TreeIndex`](pmd-core/src/main/java/net/sourceforge/pmd/lang/rule/internal/TreeIndex.java). Each rule's
  `getTargetSelector()` then picks only the node types it wants, so most rules never traverse the tree themselves.
  An exception in a rule is reported as an error for that rule and file; the other rules still run.
- **Listeners and renderers.** Violations go to the tee'd `FileAnalysisListener`; renderers are wrapped as listeners
  by `PmdAnalysis.createComposedRendererListener`.

### CPD run

![CPD run](docs/images/devdocs/architecture/activity-cpd.svg)

[`CpdAnalysis`](pmd-core/src/main/java/net/sourceforge/pmd/cpd/CpdAnalysis.java) reuses `FileCollector` and the
language registry, but nothing of the rule pipeline: it tokenizes every file with the language's `CpdLexer`, runs
`MatchAlgorithm` over all tokens and hands a `CPDReport` to a `CPDReportRenderer` (implementations in
`net.sourceforge.pmd.cpd`, for example `SimpleRenderer`, `XMLRenderer`, `CSVRenderer`, `MarkdownRenderer`). The CLI
entry point is [`CpdCommand`](pmd-cli/src/main/java/net/sourceforge/pmd/cli/commands/internal/CpdCommand.java).

## 7. Deployment view

PMD is a library plus a command line; it runs inside the caller's JVM and has no server part.

- **Binary distribution:** `pmd-dist` builds a zip (assembly `pmd-bin.xml`) with the jars and the `pmd` / `pmd.bat`
  launch scripts ([installation](docs/pages/pmd/userdocs/installation.md)).
- **Maven artifacts:** each module (`pmd-core`, `pmd-java`, ...) is published separately, so tools pull in only the
  languages they need.
- **Embedded:** Maven, Gradle, Ant, IDE plugins and CI integrations call the Java API
  ([tools](docs/pages/pmd/userdocs/tools/tools.md)).

## 8. Cross-cutting concepts

### Suppressions

[`ViolationSuppressor`](pmd-core/src/main/java/net/sourceforge/pmd/reporting/ViolationSuppressor.java) defines the
built-in suppressors: `//NOPMD` comments and the `violationSuppressRegex` and `violationSuppressXPath` rule
properties. Languages add their own through `LanguageVersionHandler.getExtraViolationSuppressors()`, for example
Java's `@SuppressWarnings` handling in `JavaAnnotationSuppressor`.

### Incremental analysis cache

With `--cache <file>`, `FileAnalysisCache` (in `net.sourceforge.pmd.cache.internal`) stores violations per file
together with checksums of the file, the rulesets and the auxiliary classpath. `PmdRunnable` replays cached
violations for unchanged files instead of parsing them. `--no-cache` disables it; without either option, PMD logs a
hint to use it.

### Error handling and reporting

Errors come in three kinds: processing errors (`Report.ProcessingError`, one file failed), configuration errors
(`Report.ConfigurationError`, a rule is dysfunctional) and errors of the run itself, logged to the `PmdReporter`.
Renderers implement [`Renderer`](pmd-core/src/main/java/net/sourceforge/pmd/renderers/Renderer.java) and are
selected with `--format`.

### Exit codes

Defined in [`CliExitCode`](pmd-cli/src/main/java/net/sourceforge/pmd/cli/internal/CliExitCode.java) and chosen at the
end of `PmdCommand.doExecute`:

| Code | Name | Meaning |
|---|---|---|
| 0 | `OK` | No errors, no violations, no duplications. |
| 1 | `ERROR` | Unexpected error, PMD may not have run to the end. |
| 2 | `USAGE_ERROR` | Missing or invalid CLI parameter. |
| 4 | `VIOLATIONS_FOUND` | Violations or duplications found; disable with `--no-fail-on-violation`. |
| 5 | `RECOVERED_ERRORS_OR_VIOLATIONS` | At least one recoverable error, maybe also violations; disable with `--no-fail-on-error`. |

### Testing, build and CI

- **Rule tests:** a test class extending `PmdRuleTst` (from `pmd-test`) runs the XML test cases next to it
  ([testing docs](docs/pages/pmd/userdocs/extending/testing.md)).
- **Parser and AST tests:** Kotlin helpers in `pmd-lang-test`, including tree dump tests (`BaseTreeDumpTest`).
- **Build** ([building docs](docs/pages/pmd/devdocs/building/building_general.md)):

  ```sh
  ./mvnw clean verify -DskipTests -DskipITs  # full build without tests
  ./mvnw verify -pl pmd-apex -am             # one module and what it depends on
  ```

- **CI** ([`.github/workflows/build.yml`](.github/workflows/build.yml), described in
  [GitHub Actions workflows](docs/pages/pmd/devdocs/github_actions_workflows.md)) runs these jobs: compile, spell
  check with typos (`.ci/files/typos.toml`, annotates only), full verify, unit and integration tests, dogfood (PMD on
  PMD), documentation (generate rule docs, build site) and the
  [regression tester](docs/pages/pmd/devdocs/pmdtester.md) against a list of real projects.

## 9. Architecture decisions

Decisions are recorded as ADRs in [`docs/pages/pmd/projectdocs/decisions`](docs/pages/pmd/projectdocs/decisions)
([overview](docs/pages/pmd/projectdocs/decisions.md)):

- [ADR 1](docs/pages/pmd/projectdocs/decisions/adr-1.md): use architecture decision records
- [ADR 2](docs/pages/pmd/projectdocs/decisions/adr-2.md): policy on the use of Kotlin for development
- [ADR 3](docs/pages/pmd/projectdocs/decisions/adr-3.md): API evolution principles

## 10. Quality requirements

The project has no written quality scenarios. These qualities are enforced by the build and CI:

| Quality | Enforced by |
|---|---|
| Correct rule results | Rule test XML per rule; the regression tester compares results on real projects for every PR. |
| Code quality | Dogfood job: PMD runs on its own code. |
| Documentation | Generated rule docs, dead-link check in `pmd-doc`, spell check. |
| API stability | ADR 3 (semantic versioning, `internal` / `impl` packages, deprecation before removal). |

## 11. Risks and technical debt

Not documented here. Open issues in the [issue tracker](https://github.com/pmd/pmd/issues) are the place to look.

## 12. Glossary

| Term | Meaning |
|---|---|
| AST | Abstract syntax tree produced by a language's `Parser`; root is a `RootNode`. |
| Rule | A check run on an AST, written in Java or XPath. |
| Ruleset / category | XML file grouping rules. Categories (`category/<lang>/*.xml`) are the built-in ones. |
| Rule chain | Running rules only on the node types they target, using the `TreeIndex`. |
| Language processor | Per-language, per-run object that owns services like the parser and runs the analysis. |
| Language version handler | Per-version services: parser, XPath functions, suppressors, metrics. |
| Violation | A rule match at a location; becomes a report line. |
| Processing error | A file that failed to parse or analyze; PMD continues with other files. |
| CPD | Copy-Paste Detector; token-based duplicate detection. |
| Aux classpath | Compiled classes and jars (`--aux-classpath`) used by Java type resolution. |

## Appendix: where to change what

| I want to... | Look at |
|---|---|
| add or fix a rule | `pmd-<lang>/src/main/java/.../rule/<category>`, `category/<lang>/<category>.xml`, test XML |
| change parsing or the AST | the grammar (`src/main/javacc` or `src/main/antlr4`) and `lang.<lang>.ast` |
| add a CLI option | `pmd-cli/.../commands/internal/*Command.java` and `PMDConfiguration` |
| change how files are found | `lang.document.FileCollector` |
| change the order in which rules run | `RuleSets`, `RuleApplicator`, `TreeIndex` |
| add an output format | `net.sourceforge.pmd.renderers` (PMD) or `net.sourceforge.pmd.cpd` renderers (CPD) |
| change suppression | `ViolationSuppressor`, the language's `getExtraViolationSuppressors()` |
| change incremental analysis | `net.sourceforge.pmd.cache.internal` |
| change exit codes | `CliExitCode`, `PmdCommand.doExecute` |
| change the generated rule docs | `pmd-doc` (`RuleDocGenerator`) |

## Diagrams

The diagrams are PlantUML sources in [`docs/images/devdocs/architecture`](docs/images/devdocs/architecture), next to
the SVG files this document embeds. The C4 diagrams use the C4 library bundled with PlantUML (`!include <C4/...>`).
After changing a `.puml` file, regenerate its SVG with:

```sh
java -jar plantuml.jar -tsvg docs/images/devdocs/architecture/*.puml
```

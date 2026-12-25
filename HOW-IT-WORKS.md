# How REA works inside

This is a study guide to [morluto/rea](https://github.com/morluto/rea), the
original project. All code here is by morluto and the REA contributors, under
the [MIT licence](LICENSE). Only this file was added in this fork.

It was written by reading the source at commit `8cc03a2` (25 December 2026).
Every section links to the files it describes.

## The idea in one minute

REA does not contain an AI, and for native programs it does not contain a
decompiler either. It sits in the middle:

```text
AI agent  ->  REA  ->  the right analyser  ->  the app, file or web page
          <-       <-                      <-
              Evidence: the answer, where it came from, what is unknown
```

The agent asks a question. REA checks the request, picks an analyser, runs it
safely, and returns a structured record called **Evidence**. The agent does the
reasoning; REA supplies the facts.

## Following one request

1. **Start.** [`src/main.ts`](src/main.ts) starts an MCP server that talks over
   standard input and output.
2. **Answer fast, load later.**
   [`src/main/deferredRuntime.ts`](src/main/deferredRuntime.ts) reads a prebuilt
   tool list, checks its SHA-256 hash, and uses it to describe the tools. The
   heavy code in [`src/main/eagerRuntime.ts`](src/main/eagerRuntime.ts) is
   imported separately.
3. **Check the input.** Each tool has a contract: name, input and output shape,
   examples, and side effects. See
   [`src/contracts/toolContractTypes.ts`](src/contracts/toolContractTypes.ts).
4. **Run it.**
   [`src/server/contractToolHandler.ts`](src/server/contractToolHandler.ts)
   parses the input and calls the matching service.
5. **Return Evidence.**
   [`src/server/ToolResultDelivery.ts`](src/server/ToolResultDelivery.ts) sends
   the result. For tools with a `detail` option, results over 32,768 bytes become
   a summary by default, so they do not flood the agent.

The command line in [`src/cli.ts`](src/cli.ts) uses the same application code, so
both routes give the same kind of answer.

## The layers

Dependencies point inward, a rule written in [`AGENTS.md`](AGENTS.md).

| Layer | Folder | Job |
| --- | --- | --- |
| Facts and rules | [`src/domain`](src/domain) | Evidence, formats, parsing logic. The largest folder. |
| Tool contracts | [`src/contracts`](src/contracts) | What each tool accepts, returns and affects |
| Interfaces | [`src/ports`](src/ports) | What an analyser must provide, without naming one |
| Workflows | [`src/application`](src/application) | Sessions, comparisons, setup, multi-step analysis |
| Analysers | `src/hopper`, `src/ghidra`, `src/browser`, `src/android` and more | One adapter per engine or format |
| Wiring | [`src/composition`](src/composition) | Connects analysers to the interfaces |
| Front doors | [`src/server`](src/server), [`src/cli`](src/cli) | MCP and command line |

Because workflows depend on interfaces, a new engine can be added without
rewriting them.

## Evidence: the key design choice

The record is defined in [`src/domain/evidence.ts`](src/domain/evidence.ts). It
holds more than an answer:

- **What was examined**, identified by its SHA-256 hash.
- **Which analyser** produced the result, its version, and the parameters used.
- **How sure it is:** `observed`, `derived` or `inferred`.
- **What it could not see**, in `limitations`.
- **Where to look:** addresses, file offsets or paths.
- **Links** to the earlier Evidence it was built from.

The ID is `ev_` plus a hash of that content. If someone edits a record, the ID no
longer matches. The local file path is left out of the hash, so the same file
analysed the same way in another folder can still give the same ID.

This makes it harder for an agent to present a guess as a fact.

## How native programs are analysed

REA drives a decompiler that you install: Hopper, Ghidra, IDA or Kuna.

**Choosing one.**
[`AnalysisProviderRegistry.ts`](src/application/binary/AnalysisProviderRegistry.ts)
checks every engine against the target. If exactly one fits, it is used. If
several fit, REA returns an error and asks you to choose, for example with
`REA_ANALYSIS_PROVIDER`. It does not pick silently.

**Hopper.** [`BridgeLauncher.ts`](src/hopper/BridgeLauncher.ts) opens Hopper with
a small Python start-up file. That loads
[`bridge/hopper_bridge.py`](bridge/hopper_bridge.py) inside Hopper, which listens
on a private Unix socket. Messages are one line of JSON each:

```json
{"id": 1, "token": "<random secret>", "method": "...", "params": {}}
```

The token is 32 random bytes, new for each session. It travels in a file only
your user can read, and the bridge accepts a fixed set of operations.

**Ghidra.** [`GhidraLauncher.ts`](src/ghidra/GhidraLauncher.ts) runs Ghidra's
headless mode on a temporary project, then runs
[`ReaGhidraBridge.java`](bridge/ghidra/ReaGhidraBridge.java) as a script. It uses
the same token idea, over a Unix socket on Mac and Linux.

**IDA** is reached through a separate IDA MCP server
([`src/ida`](src/ida)). **Kuna** is run as a command
([`src/kuna`](src/kuna)).

## How JavaScript and Electron apps are analysed

This route needs no decompiler, and it reads the code without running the app.

1. Open the folder or Electron archive
   ([`AsarArtifactReader.ts`](src/artifacts/AsarArtifactReader.ts)).
2. Parse each file into a syntax tree with Babel
   ([`javascriptSourceParser.ts`](src/domain/javascript/javascriptSourceParser.ts)).
3. Work through the phases `parse`, `static`, `semantic` and `projection`
   ([`javascriptAnalysisWorkerProcess.ts`](src/composition/javascriptAnalysisWorkerProcess.ts)).
4. Join the files into a graph of modules and connections.

Parsing happens in a separate process with a memory limit
([`JavaScriptAnalysisWorker.ts`](src/javascript/analysis/JavaScriptAnalysisWorker.ts)),
so one bad file is less likely to take down the server.

## How websites are analysed

[`CdpBrowserProvider.ts`](src/browser/CdpBrowserProvider.ts) uses the Chrome
DevTools Protocol, the same interface behind the browser's developer tools, to
observe pages.
[`PlaywrightBrowserScenarioProvider.ts`](src/browser/PlaywrightBrowserScenarioProvider.ts)
uses Playwright to run and record a scenario.

## Safety

- **Declared side effects.** Each tool states whether it writes files, starts
  programs, uses the network or runs foreign code. See
  [`toolEffects.ts`](src/contracts/toolEffects.ts).
- **Target text is not trusted.** Results that carry text from the target are
  marked `untrusted_content`, and agents are told not to follow instructions
  found in it. See [`toolResultEncoding.ts`](src/server/toolResultEncoding.ts).
- **Clean-up.** REA tracks the programs it starts, so it can stop its own and
  leave yours alone. See [`src/process`](src/process).
- **It is not a sandbox.** REA runs with your account's permissions. Use a
  virtual machine for files you do not trust. See [`SECURITY.md`](SECURITY.md).

## Ideas worth reusing

1. Return evidence with limits, not just an answer.
2. Give each record an ID made from its own content.
3. Stop and ask when a choice is unclear.
4. Describe every tool's side effects in data, not only in prose.
5. Keep engines behind an interface so they can be swapped.
6. Treat everything read from a target as data, never as instructions.

## What was checked

- **Run:** the published 7.1.0 package started, listed 285 tools, and analysed a
  two-file JavaScript app without errors.
- **Read only:** the Hopper, Ghidra, IDA, Kuna and browser sections come from the
  source. Those engines were not run for this guide.
- **Not covered:** this is a guide to the main path, not a review of every file.

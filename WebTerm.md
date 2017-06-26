The Web Terminal provides power users with a familiar toolset for examining the system.

*WebTerm is still in development. This wiki may be out of date.*

## Objectives

The "CLI" refers to the command-line interface (the UI and environment).

 - The CLI **SHOULD** support autocomplete, history, theming.
 - The CLI **SHOULD** employ a bashlike syntax which translates predictably to JS function invocations.
 - The CLI **SHOULD** use trusted UIs to confirm changes to the system. Password prompts should not be required.
 - The CLI **SHOULD NOT** allow the execution of untrusted Javascript in its context.

"Commands" refer to the userspace programs which are executed by the CLI.

 - Commands **SHOULD** be executed in an isolated process, and communicate with the browser via IPC.
 - Commands **SHOULD** provide behaviors by interacting with the APIs provided by the browser.
 - Commands **SHOULD** be composable using `|` pipes.
 - Commands **SHOULD NOT** be able to invoke other commands.
 - Commands **SHOULD** render their output to the CLI using HTML.
 - Commands **SHOULD NOT** be able to provide custom JS or CSS for their HTML output.
 - Commands **SHOULD** be easily installable and managed (similar to `npm install -g {command}` but with better management).
 - Commands **SHOULD** be invocable from secure URLs, without prior installation (similar to `wget <url> | bash`).
 - Commands **SHOULD** have a simple JS programming model which auto hydrates the execution environment and abstracts away all IPC.
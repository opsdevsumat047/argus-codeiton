# ARGUS

ARGUS is a static code review tool developed by Team 46 for the 2026 CodeITon hackathon. It helps a reviewer answer a practical question after a code change: which findings need attention, and where in the code can the reviewer check the evidence?

## My contribution

I contributed to the abstract syntax tree (AST) architecture and the review interface. One change I implemented carried a finding’s review priority through the analysis pipeline. A second made that priority visible in the dashboard and in exported reports, so a reviewer could see the priority alongside each finding in either place.

## How the team project works

The analysis engine reads a source revision and indexes code such as function definitions and routes. During a change review, it uses that index to select relevant code beyond the edited lines. The interface lets a reviewer inspect a finding alongside the source evidence. A priority value helps order the review. An engineer still has to decide whether the finding applies.

The hackathon prototype was evaluated on synthetic examples. The team implemented the analysis engine, review workflow and presentation together.

Sumat Dhuwariya, CodeITon 2026, Team 46.

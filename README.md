# ARGUS

Our team built ARGUS for shift-left security review at the 2026 CodeITon hackathon on the Wells Fargo campus in Bengaluru. We learned at the event that Team 46 placed in the top 20. [Organisers’ participant guide and venue](https://github.com/ewfx/help/blob/main/PARTICIPANT_GUIDE.md)

## Selection and GitHub invitation

The organisers confirmed my selection for the 5–6 December hackathon at Wells Fargo India in Bengaluru. GitHub sent me a separate invitation to the event organisation. These two cropped emails document selection and the invitation. The top-20 placement above is my account of the on-site announcement.

![Email confirming selection for CodeITon at Wells Fargo India in Bengaluru](evidence/selection.jpg)

![GitHub invitation addressed to Sumat Dhuwariya from the CodeITon administrator](evidence/invitation.jpg)

## My contribution

I implemented finding prioritisation in the team’s static analysis pipeline. I also updated the reviewer dashboard and exported reports so a reviewer could see a finding’s priority alongside its evidence. I made these changes on 5 December 2026 in the private team repository. This public page describes my contribution.

## How the team project works

The team’s analysis engine uses an abstract syntax tree (AST) to index code such as function definitions. During a change review, it uses the index to select relevant code beyond the edited lines. The interface lets a reviewer inspect a finding alongside its evidence before release. An engineer decides whether the finding applies.

The hackathon prototype was evaluated on synthetic examples. The team implemented the analysis engine, review workflow and presentation together.

Sumat Dhuwariya, CodeITon 2026, Team 46.

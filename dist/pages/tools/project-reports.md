# [Project Reports](#project-reports)

`mxcli report <kind>` produces a report a team asks of any Mendix app. Bare
`mxcli report` is still the scored best-practices report ([mxcli report](#mxcli-report));
the kinds below answer specific questions instead of scoring.

| Kind | Question it answers |
| --- | --- |
| `architecture` | How do the app’s modules depend on each other; where are the layers, bounded contexts and real cycles; what is unused? |
| `tests` | What do the microflow tests and browser journeys check, did they pass, and which microflows do they reach, per module? |
| `security` | Who can read what, which client-callable flows trust the caller, which defaults are unsafe? |
| `performance` | Where does time go in the main journeys at production volume, and did a fix help? |
| `traceability` | Is each requirement in the specification built, and what proves it? |
| `map` | What does the app contain, and how does it fit together? (an interactive guide) |
| `release` | What does deploying this model do to the data already in production? |
| `dependencies` | What does the app stand on, and is it current and safe? |
| `configuration` | What must each environment supply, and what does the model fix so no environment can change it? |
| `ui` | Is the text in the running app readable, in light and dark mode — which colours do not follow dark mode or the theme palette, what is cut off, covered, overlapping or too small at desktop, tablet and phone width — and how consistent is each page? |
| `translations` | How far is each configured language translated, what is missing, and which translations lose a placeholder? |
| `readiness` | Taken together, is it ready for production — what blocks, what is a risk, what was not assessed? |
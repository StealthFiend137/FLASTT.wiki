# Review Workflow

Everything on this page has been agreed.

## Principles

- **Nothing is committed or pushed without the reviewer's explicit approval.** Approval covers one specific commit or push, and does not carry over to the next. This applies to the code and to this wiki.
- **Claude writes the code, and the project owner reviews it.** Claude never merges a pull request.
- **Changes are small,** so that each can be read line by line and learned from.
- **Conflicts with learning are pointed out.** If a decision works against the project's learning goal, Claude says so without being asked.
- **Performance claims need bench data.** Results from the virtual servo are not enough.

## Steps for each change

1. Claude makes the change locally, without committing it.
2. Claude presents the diff with a short note: what it does, what it teaches, and which datasheet or SDK section it relies on.
3. The reviewer asks questions. An unanswered "why?" means the change is not finished.
4. The reviewer approves the change, or asks for another version.
5. Only then is it committed, and pushed if that was approved too.
6. The reviewer merges the pull request on GitHub.

## Branches and pull requests

- The main branch is `main`. It changes only through a pull request with passing CI. The first commit is the one exception, because a pull request needs an existing branch.
- GitHub does not require an approval, because it does not let people approve their own pull requests. The review happens before the commit and again at the merge.
- Each change has its own branch and pull request, covering one topic in about 200 lines or fewer. Generated files are exempt from the limit, but go in a separate commit.
- The pull request template asks what changed, why, what it teaches and how it was tested.
- Logs or plots from the bench are attached when behaviour on hardware changes.
- Important decisions are recorded in this wiki with their reasons.

## Safeguard

The project's Claude Code settings require a confirmation prompt for `git commit` and `git push`. This backs up the first principle but does not replace it, because a command written in an unusual way might not be recognised.

## CI

| From | What CI does |
|---|---|
| M0 | Builds the firmware, checks C formatting, runs one PC test |
| M4 | Builds and tests the C# solution |
| M5 | Builds the simulation engine on Windows and Linux, runs SIL tests |
| M7 | Runs the full conformance suite against the virtual servo |

## Licence

The project uses the MIT licence, so that others can reuse the library.

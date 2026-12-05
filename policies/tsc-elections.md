# TSC Elections

**Status:** proposed, for a TSC decision.

This policy sets out who may vote and stand in elections for the Technical Steering Committee (TSC), how candidates are nominated, and what elected members commit to. The TSC adopts it under the [Technical Charter](../accord-project-technical-charter.md): section 5(a), which leaves nominations and elections to "the procedures set forth in the policies of the projects", and section 2(e), which lets the TSC adopt policies subject to approval by LF Projects.

Members serve two-year terms and may stand again (Charter, section 2(h)).

## 1. Announcing an election

The TSC announces each election in Discord `#announcements` and on an issue in the [technical-steering-committee](https://github.com/accordproject/technical-steering-committee) repository. The announcement gives:

- the **roll date** (see section 2), which is the date of the announcement;
- the number of seats to be filled;
- the nomination period, at least 14 days long;
- the voting period, at least 7 days long, which starts after nominations close.

## 2. Who may vote

Any individual who has made at least one commit to an Accord Project repository may vote (Charter, section 5(b)). For each election:

- **A commit counts if it was merged into the default branch of a repository in the [accordproject](https://github.com/accordproject) GitHub organization before the roll date.** Commits merged on or after the roll date count towards the next election, not this one. Nobody can become eligible to vote once an election has been announced.
- A merged pull request adding your name to the [Friends of Accord Project](../friendsOfAccordProject.md) is a commit, and the same date applies.
- The list of voters (the *electoral roll*) is drawn up from GitHub on the roll date, with the tool in `Tools/contributors` in the technical-steering-committee repository. It is committed to that repository when nominations open, so it can be checked.
- Anyone who believes they have been left off the roll by mistake can say so on the election issue before voting opens. The roll is corrected only for commits merged before the roll date.

## 3. Who may stand

Any individual may stand. Candidates don't need to have contributed code. The TSC is responsible for the project's budget, business and marketing as well as its technology (Charter, section 2), so it benefits from members with a range of experience.

## 4. Nominations

A nomination is made with the [TSC nomination](https://github.com/accordproject/technical-steering-committee/issues/new?template=nomination.md) issue template during the nomination period. Anyone may open one, including the nominee. A nomination is valid when all of these are on the issue before nominations close:

1. **Support from two voters.** Two people on the electoral roll, neither of them the nominee, each comment that they support the nomination.
2. **Acceptance.** The nominee comments that they accept the nomination.
3. **Statement.** The nominee gives:
   - a short biography, and why they want to serve;
   - their **affiliation**: their employer, and any organization that pays for, or directs, their work on Accord Project;
   - any **conflict of interest** that could affect their decisions on the TSC, or a statement that they have none;
   - a **commitment** to attend TSC meetings as set out in section 5, and to follow the Charter and the [LF Projects Code of Conduct](https://lfprojects.org/policies/code-of-conduct/).

A member who is elected tells the TSC if their affiliation or conflicts of interest change during their term.

## 5. Attendance

TSC members are expected to attend regular TSC meetings and to take part in electronic votes. The minutes of each meeting record who attended and who sent apologies.

A member's seat may be declared vacant if they:

- miss three regular TSC meetings in a row without sending apologies; or
- attend fewer than half of the regular TSC meetings held in any 12-month period.

Before a seat is declared vacant:

1. The Chair (or, if the member concerned is the Chair, another TSC member) contacts the member, says which meetings were missed, and asks whether they wish to continue.
2. The member has 30 days to reply.
3. The TSC then decides whether to declare the seat vacant, by a decision under section 3 of the Charter. The member concerned does not vote.

A member may ask the TSC for a leave of absence, for example for illness or parental leave. Meetings during an agreed leave of absence, up to six months in a term, don't count towards these thresholds.

## 6. Vacancies

When a seat becomes vacant, through resignation or under section 5:

1. It is offered to the unsuccessful candidate with the most votes in the most recent election who is willing to serve. They serve the rest of the term.
2. If no such candidate accepts and more than six months of the term remain, the TSC holds a by-election for that seat under this policy.
3. Otherwise, the seat stays vacant until the next election.

## 7. Changing this policy

Changes to this policy are made by pull request to the [governance](https://github.com/accordproject/governance) repository and approved by the TSC under section 3 of the Charter. A change made after an election has been announced applies from the next election.

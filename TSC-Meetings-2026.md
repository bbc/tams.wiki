<!--Use the template below for new meetings - edit agenda as needed
# 2026-XX-YY

*Attendees: *

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* AOB


## Topic
-->

# 2026-03-23

*Attendees: Sam Mesterton-Gibbons (chair), John Biltcliffe, Dan J, Richard Lynton-Evans, Robert W *

## Agenda
* Look at open/blocked PRs
* TAMS project planning board
* TSC membership update
* Other governance matters
* AOB


## Open Pull Requests
- [Profiles #130](https://github.com/bbc/tams/pull/130): has generated some work for John. Needs to have a chat with Dan about greedy match, and then make corresponding changes after decision at TAMSCon
- [Init Segments #167](https://github.com/bbc/tams/pull/167): good discussion at TAMSCon, need to write up new option, and reject some. **Sam to put some notes on the PR about TAMSCon discussion**
- [Decision Principles #172](https://github.com/bbc/tams/pull/172): needs wider review, but no significant objections to date
- [Role Naming Convention #173](https://github.com/bbc/tams/pull/173): good discussion inside BBC R&D - need to get more input from internal stakeholder, will then update the ADR with a bit more detail to make a decision
  - JB: It's probably the right place to put the virtual track number for an NLE to understand - we should have a think about that one
  - RW: Have a first turn to write up where we got to and talk to internal team, and then we have that discussion more widely
- [Integrity models #176](https://github.com/bbc/tams/pull/176): waiting on James back from leave
- [Flow examples #177](https://github.com/bbc/tams/pull/177): needs review
- [Remaining count/offset references #180](https://github.com/bbc/tams/pull/180): needs review

## Project Planning
Sam gave a demo of the project planning board
- SMG: Will look at giving TSC members write access to repo
- JB: Adding a PR pushing to "in review" might not make sense - does that necessarily mean it's in review?
- RLE: Seems good enough for now
- DJ: We view the PR as the act of the change, rather than that being the review of the change
- RLE: Do we anticipate putting these issues and items out to the community? At what point do we ask for feedback?
  - JB: How much of this can the world see
  - SMG: All of it, broadly
  - JB: Should be clear when something is ready for review. A PR doesn't necessarily mean we want comments yet, it might be an early draft!
  - RLE: Is that the last point where the community can comment?
- SMG: Can we do draft PRs? Would that keep it as In Progress until it's marked as Ready for Review
- SMG: Should there be a "TSC discuss" column? It's not getting detailed review, but needs a sense-check that we're happy to take the plunge on the change? Or is the tsc-discuss tag enough?
- JB: This might be where write access becomes important for us, because there might be limits to what we can drive forward

## TSC Membership Update
EOIs are being reviewed, and discussions are ongoing within the TSC. Looking to come to a conclusion next week.

## Other Governance
Sam, Rob and Leila will do some desk research on host organisations based on the questions from last time, and report back.

## AOB
None

# 2026-02-23

*Attendees: Sam Mesterton-Gibbons (chair), John Biltcliffe, Robin F, Dan J, Richard Lynton-Evans, Chris Swan*

## Agenda

* Should we have a chair?
* Where do we put the business of the TSC? Notes, minutes, tasks, etc?
* What's the standing agenda for these meetings?
* Next steps on governance

## Chair
Sam volunteers as chair. Unanimously carried by show of hands

## Business of the TSC
* GitHub probably makes sense
* RLE uses Issues for other external work
* Project board useful to drive agendas - issue to ADR
* Make a scratch repo and drive it a bit to figure out how to do projects.
* Wiki for notes.
* RLE: We want to share
    * Minutes (wiki)
    * Task and action tracking (board)
* JB: Where do we get tickets vs PRs. Might be useful if can link a PR together with an Issue.
    * RLE: Issue says "make a decision about Auth". Deliverable is PR
* RLE: Should someone minute the meeting, and then the minutes be approved? - Yes use slack canvas and then move to wiki page.
* CS: Maybe this gets better if in the future there is funding for TAMS, and that leads to a Zoom tenant or similar

**Action**: Sam to play with GitHub a bit around project boards and wikis

## Standing Agenda Items
* SMG: Likely to evolve over time - but start with: Looking at issues, Looking at PRs and then some governance issues.
* JB: Makes sense as a starting point

## Next steps on governance:
* TSC Membership
    * Organisations have expressed interest, but need to stress that we're looking for named people not general organisation representation.
    * CS: Had an organisation interested and would make a good candidate (*specifics redacted*)
    * Should think about later adopters of TAMS for second phase of TSC
    * JB: Do we need to think about Systems Integrator separately from Vendors/Customers?  Maybe in next phase
    * SI's ideal for seeing both sides of the equation
* Host organisations
    * Some questions we should ask
        * How does governance work? What's involved? Fixed process? Flexible process? Self-determination?
        * High-touch/low-touch?
        * Funding models?
        * Requirements? Are there particular goals we have to meet? Or continue to meet?
        * Supporting/surrounding services and infrastructure?
        * What happens if we want to part ways?
        * Velocity of decision making
        * Autonomy? How much are we left to our own devices vs controlled?
        * Industry/group alignment: is it lined up with M&E
        * IPR management? How is that handled? (Some orgs have patent complexities...)
        * Support for the setting up phase - what is it like?
        * Is there an attached community? (And do we want that community?)
    * We should build a grid or something to score/select
    * But first take the list of prompt questions above and have some conversations
    * Organisations to think about:
        * Linux Foundation (direct sub-project)
        * Academy Software Foundation
        * Joint Development Foundation (direct sub-project)
        * Alliance for Open Media
    * **Action:** Get advice from C2PA experience within BBC (SMG)
    * RLE: We should more precisely describe what is being governed. API spec. Test suite (when we build it)? Other software?
        * LF is geared towards shipping software. Are we just talking about an API spec
        * JB: Also branding, website, certification/partner approval process
        * SMG: TADS WG - if it exists
        * JB+DJ: Reference implementations? But TAMS should be implementation-agnostic so the separation may be useful

## AOB - TAMSCon Governance Session
* SMG: Want to largely be a Q&A session
* JB: Set up at the start with some slides? 40min slot, so 10-15min setup and positioning makes sense (SMG: Yes. Let's do that!)
* SMG: Will generate some suitable talking points
* RLE: What we want governed. What we want to get from the process. Orgs we are looking at. Discuss. Should probably also run a Slack channel for offline/async discussion on same topic


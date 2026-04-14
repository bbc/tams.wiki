<!--Use the template below for new meetings - edit agenda as needed
# 2026-XX-YY

*Attendees:*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* AOB


## Topic
-->

# 2026-04-14

*Attendees: Sam Mesterton-Gibbons (Chair), James Sandford, Richard Lynton-Evans, James Elliott, Glenn Skare Pedersen, Chris Swan, John Biltcliffe*

## Agenda
* Review the project board
* Welcome new members
* Look at open/blocked PRs
* Progress of governance process
* AOB

## Review the project board
SMG: It's not built yet - next time!

## Welcome New Members
Welcome to James and Glenn! This will shortly be announced on Slack (ed: it has now been shared on Slack) followed by a blog post and updates to the GitHub documentation.

Will set TSC meetings for Friday afternoons from the start of May onwards

## Open PRs
- [Flow Profiles #130](https://github.com/bbc/tams/pull/130): will continue discussions about greedy match implementation - there's generally some tidyup to do on that PR
  - JB: Hoping to spend a bit of time on that on the way to NAB
- [fMP4 #167](https://github.com/bbc/tams/pull/167): We discussed this at TAMSCon - ADR updated since
  - New option to embed init segments in each segment instead, although it isn't clear that actually works in fMP4. James has an internal ticket to do some experimentation and see if any options can be eliminated
  - There's a little bit of chasing on this because there's community interest
  - If this use of fMP4 is so nonstandard it makes it difficult to implement in it's own right, maybe we shouldn't support it. We're not at the point to make that call yet though.
- [Decision Principles #172](https://github.com/bbc/tams/pull/172): Sam would appreciate a little bit more review on this as a sense check. If it's wrong later we can change it, but at the moment it's mostly Sam's (and a bit James S/John B's) views
- [Role Naming Convention #173](https://github.com/bbc/tams/pull/173) - see below for a longer discussion
- [Integrity Models #176](https://github.com/bbc/tams/pull/176): BBC Archive Tech like having checksums for content. PR proposes how you might do that (in a non-breaking way) with an extended exploration about why you might not need to consider it. Now entering final review - wider consideration appreciated.
- [Diverse Flow Examples #177](https://github.com/bbc/tams/pull/177): Needs trivial rework before merge

### Roles
- SMG: Sam has some writeup to do
- JB: There's some work on multi-audio tracks - e.g. having 8x audio tracks for a piece of content, where the `role` ends up being `audio_1` or `audio_2` etc. There's a piece to think about on that too
  - Multi-video is likely to be a thing we need to think about too
- RLE: Should we evaluate the list of all the things that should go in there based on prior art - not a controlled vocab but we might be able to pull stuff from other place
  - In some ways this is what AppNote 20 is (draft in PR) but that's not very complete and should be expanded a bit
- JS: Would be useful to explore what _shouldn't_ be in this parameter
- JB: Some things are properties of the Flow and should probably be elsewhere. But maybe some things should ripple up/duplicate up so you can see some of them, making the API easier to use
  - JB: Or should there be another way to ask that question and get the whole Flow metadata collection
  - GSP: We should consider how we can reduce the number of API calls in this to get the info you need
- GSP: There may also be data tracks, and some of them are used quite a lot - e.g. SCTE markers or ID3 tracks
- JE: Some of the purpose names in the AppNote 20 draft sit within the role of a MAM, because they describe what is in the content. Applying "TAMS is not a MAM", should we be capturing that at all?
  - SMG: Have to strike a practical vs principle balance here, but yes, agree
- JS: Some of this info exists in the Flow metadata, but `role` exists because otherwise it's a blank list of Flow IDs without any extra info. We could improve that to not be a blank list of IDs - expose the Flow metadata in the listing instead, or add some query params to do `/flows?format=<snip URN>:audio&collected_by=<parentID>`
  - But that might be a breaking change to the collection objects, which should come with a high bar
- RLE: We should have a big matrix with all the things we might want to store and a recommendation as to where
- GSP: A player has to be able to find the information it needs more generally - e.g. "is this live now"
  - JS: We also have "tidy the tag listing" up as well
  - JB: Also filtering for top-level sources and sort by are in the list of odds and ends

## Governance Update
Sam, Rob W and a few other BBC folk have done some background research into "host organisations", which is now being written up and will be shared and published when that's finished.

## Comms
We discussed the need for a less ad-hoc approach to comms, and managing things like the TAMS presence on LinkedIn.
- Chris S will discuss control of the LinkedIn page with the current admins, and maybe rework who can post "as TAMS"
- James E volunteered to think about how to approach comms principles more generally

# 2026-03-23

*Attendees: Sam Mesterton-Gibbons (chair), John Biltcliffe, Dan J, Richard Lynton-Evans, Robert W*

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


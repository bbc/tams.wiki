<!--Use the template below for new meetings - edit agenda as needed
# 2026-XX-YY

*Attendees:*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB


## Topic
-->
# 2026-12-11

*Attendees: Sam Mesterton-Gibbons (chair), Anton S, James Sandford, James Elliott, David O'D, John Biltcliffe, Georgina S*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB

## Project Board

- [#239 Principles and wider transformation](https://github.com/bbc/tams/pull/239#issuecomment-7623740041): Rework done based on review comments, re-review welcome
- [#245 Alternative event stream mechanisms](https://github.com/bbc/tams/issues/245): Will come back to next time
- [#255 Captions and Teletext in data flows](https://github.com/bbc/tams/issues/255#issuecomment-7624151343): Discussed alongside [#259](https://github.com/bbc/tams/issues/259): will start with the latter's ADR first
- [#259 Raw ANC in data Flows](https://github.com/bbc/tams/issues/259#issuecomment-7624135171): Discussed alongside above: AS will write ADR and come back to continue discussion after that
- [#256 Object Timerange confusion](https://github.com/bbc/tams/issues/256): Bug, now fixed and merged
https://github.com/bbc/tams/issues/256 is merged
- [#257 Using out-of-band credentials](https://github.com/bbc/tams/issues/257#issuecomment-7624365101): Spec says you can either use presigned URLs, same-origin credentials or out-of-band, the latter not being defined or specified. Encompasses things like AWS IAM without embedding IAM into the spec. Had a discussion on how to make that usable in practice: answer is that you have to be able to derive from the URL what the resources and elements you need are. Probably we add a SHOULD to the spec saying that it won't work if you can't parse the URL.
- [#261 Storage backend parameter details](https://github.com/bbc/tams/issues/261): Moving away from semi-structured strings on storage backends didn't include a new appnote telling you how to fill in the various specific fields for common hyperscaler storage products. There probably should be one
- [#262 additionalProperties set in wrong place](https://github.com/bbc/tams/issues/262): Will fix
- [#263 Batch DELETE](https://github.com/bbc/tams/issues/263#issuecomment-7624523610): Not clear that the use case outweighs the added complexity
- [#264 Header formats, limits, cycles](https://github.com/bbc/tams/issues/264#issuecomment-7625386934): Extensive discussion on the points raised: DJ will split out into separate tickets to consider individual work items

## Other spec-related items
JB mentions the multipart GetPart API - might be of interest but doesn't remove the need for TAMS because the segments may not be decodable. Is drafting a blog post

AS: Would be interested in a way of doing batch-writing of re-used segments  
SMG: See https://github.com/bbc/tams/blob/main/docs/adr/0024-source-level-edit.md for an exploration of some of the complexity in there - happy to take a proposal on that.  
JB: Not entirely a "no", more we ran out of bandwidth to explore it at the time and parked the problem for now.  

## Governance Update
SMG: Linux Foundation have responded with questions about logo and domains which CS and JB have fielded. Now expecting DocuSign links to finalise formation.  

# 2026-11-27

*Attendees: James Sandford, David O'Dwyer, Richard Lynton-Evans, James Elliott, John Biltcliffe, Shaun Hirst, Leila Hoyle, Georgina Shippey*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB

## Project Board
* [#249 Support UUID versions 6-8 for IDs](https://github.com/bbc/tams/pull/249): Awaiting ADR and minor changes
* [#251 Clarifying path references when refering to TAMS content](https://github.com/bbc/tams/pull/251): Ready to merge
* [#250 Delete flow profiles](https://github.com/bbc/tams/pull/250): Ready to merge
* [#254 Read-only token for the CI workflow jobs and a lockfile for the workflow actions](https://github.com/bbc/tams/pull/254): Shall re-create changes for security purposes
* [#245 Alternative event stream mechanisms](https://github.com/bbc/tams/issues/245): No movement
* [#252 Spec does not define 401, 5xx or error response bodies, limiting generated clients](https://github.com/bbc/tams/issues/252): SH to put together PR

## Governance
JS: No movement since last time. SMG will keep chasing.

## Wider industry engagement
JB: Have posted the most recent call on the website. Won't post historic calls, but shall post future calls.

JB: Working with David O'Dwyer to populate "Solutions" page

JB: Planning to remove AWS publications from "resources" tab when publishing this, such that that tab is purely TSC + community created content

JE: Hackathon being organised around LPX, TAMS, and SOM 3-4th March '27. Shall be a mix of media orgs and vendors. Hybrid event. Will engage further with TSC to firm up details before publishing wider.

RLE: Aiming to have a v2.0 LPX spec for this event

## Wider strategic review
JE: Reviewed Sam's document (in [PR #239](https://github.com/bbc/tams/pull/239)) and provided feedback

## AOB
SH: Exploring means to report usage in Object store on shared instances. In some Object Store implementations, this would require scanning all objects or recording sizes.

JB: Points to Storage Backends feature

DOD: How accurate would recording sizes over time be?

SH: Can Storage Backends have multiple buckets in the same type and location

JS: Yes
SH: Should there be endpoints for registering new Storage Backends?

JS: We assumed this must be done on deploy due to the requirement for the Service to gain permissions to create Objects/URLs on the new storage backend


DOD: Will be presenting TAMS to an AI meetup next week


JS: I presented TAMS & TADS to EBU AI Evaluation Group on Weds. Inter-org auth came up again. We should probably look at getting some interested parties together to gather use cases.


# 2026-11-13

*Attendees: Sam Mesterton-Gibbons (chair), Richard Lynton-Evans, James Sandford, Dwayne C, David A, David O'D, Chris Swan, Dan J, Glenn Skare Pedersen, John Biltcliffe, Shaun H, Leila H, Georgina S*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB


## Project Board
- [#239 Wider Transformation Principles](https://github.com/bbc/tams/pull/239): Still awaiting review
- [#248 Flow Profiles can't be deleted](https://github.com/bbc/tams/issues/248): PR open, now needs review. One question to think about inline, now resolved
- [#244 Full API path clarification](https://github.com/bbc/tams/issues/244): PR open - one extra para added to AppNote 14 to make it clearer. Awaiting review.
- [#246 C2PA Live in TAMS](https://github.com/bbc/tams/pull/246): JS summarised discussion from the PR comment
- [#245 Alternative event stream mechanisms](https://github.com/bbc/tams/issues/245): See [inline comment](https://github.com/bbc/tams/issues/245#issuecomment-6857111187)

## Governance Update
SMG: Linux Foundation came back with a couple of questions about the logo and domains: thanks JB and CS for helping with responses. Will keep chasing.  

## Wider Engagement
SMG: Community call: thoughts on putting them on tams.org/generally somewhere public?  
DA: Yes. Could the invite be public?  
JB: Was supposed to be public but on somewhat limited release - probably we should've pushed harder on the day. Also probably should build a d-list: one of the things to do post Linux Foundation.  
DJ: Note that the recordings aren't invite-only, they're shared on the general channel on Slack  
SMG: Any reason we shouldn't share them publicly?  
JB: There's a TAMS YouTube channel - we could put them on there?  
JS: Should, as a courtesy, seek objections from the presenters.  
JB: Let's start from this one - will get it uploaded.  

## AOB
DOD: I have another demo to share: https://demo.tams.lwy.sh/ is a tool for exploring working with TAMS as a walkthrough running in a browser, and `curl -fsS https://api.tamoss.live/sources | jq .` is a public endpoint containing some useful media to explore  

# 2026-10-30
*Attendees: Sam Mesterton-Gibbons (chair), Shaun H, Glenn Skare Pedersen, James Elliott, Richard Lynton-Evans, Anton S, Leila H, Dwayne C, James Sandford, David O'D, David A*

## Project Board
- [#239 Principles on wider transformation](https://github.com/bbc/tams/pull/239) - Still awaiting review
- [#246 C2PA Live AppNote](https://github.com/bbc/tams/pull/246) - Still awaiting conversation with both R&D internal team and Sony
  - There's been an appnote on C2PA for some time, but this adds C2PA Live support
  - There are two mechanisms available and it isn't clear which is the correct one among that community - it would be frustrating to require everyone in the TAMS world to support both approaches
- [#245 alternative event stream mechanisms](https://github.com/bbc/tams/issues/245#issuecomment-6525684737) - see inline comments
- [#163 testing suite](https://github.com/bbc/tams/issues/163#issuecomment-6525866994) - BBC R&D still working on test tools. Hoping to have them finished by end of 2026. More in inline comments

## Governance Update

SMG: Waiting on Linux Foundation formation team to pull together some documentation and share with the BBC to bring the TAMS org into existence. Have seen them internally chasing - will ask again next week if no further progress. Once that's done, migration of various GitHub repos and domains should happen quite quickly (but all blocked on that step).

SMG: TSC held a meeting last week to discuss changing it's membership, reducing to one-org-per-seat and recruiting to fill emptied seats - JS kindly stepped in to chair.  
JS: Don't want to remove people from the TSC while the transfer is going on, but that doesn't prevent us inviting new people to join. But that should be led by our requirements. Are doing some analysis of the spread of individuals, backgrounds and skills already on the TSC to do a gap analysis of the sort of people we'd like to fill in to make us "well-rounded". Then in the medium term it might grow slightly, and then release some of the AWS/BBC seats later to manage down the over-representation of some organisations.  
JS: When GSP and JE joined the TSC, we did some consideration about what the TSC is for and what it was supposed to achieve (transfer of TAMS to community ownership) - much of that original remit is complete. Will revisit that question to make sure we understand our set of goals before we run off what we currently have.  
JE: The discussion we had on test frameworks is a good example of the sort of things we need the right mix of people for.

## Industry Engagement

SMG: Community Call coming up on 11th Nov - now have all the parts of an agenda, will pull together people involved, confirm timings, circulate further comms early next week

SMG: Still working on plans for an interop event - original plan was to hold in Manchester, but London seems to make more sense given that's where most of the people are and has limited cost implication in reality!  
DA: Continuous flowing interop - could we run a kind of lab environment?  
RLE: Having people together is useful to carve out time: otherwise it gets pre-empted by other things  
JS: Secondary purpose of in-person events is that we can get into the detail of particular issues or ideas in a way that's much harder asynchronously or in a call - don't underestimate that.  
RLE: Could be the basis and start of a lab environment: for managing how Source IDs flow around, and exchanging credentials and future approaches to auth. We discuss that, and then something more permanent comes into existence.  
AS: Interested in types of content and profiles in use: have some specific use cases that we can see TAMS fitting, but they differ to what some others might do, so would like to have a list of formats/known content types  
JS: Profiles feature has an ambition to define some known/common profiles that we can refer to - will still do, it's just not done. Would be good to move that forward.  
SMG: Would be good to put together a list of what those look like - interop might be a good opportunity to do that  
SH: Can we use that as a chance to talk about TADS too?  
JS: No reason why not.  

## AOB
DOD: Have done some work compiling TAMS into WASM - in part to test performance, and also to look at running TAMS in a browser or an edge-based architecture. Can start leaning in to more event-based infrastructure: but those envs have hard limits on how much CPU time you can use, so we've done some good profiling

# 2026-10-16
*Attendees: Sam Mesterton-Gibbons (chair), James Sandford, Richard Lynton-Evans, James Elliott, Leila H, David O'D, John Biltclfife, Georgina S, Chris Swan, Dwayne C*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
  * Community Call
  * Interop Event
* Strategic review
* AOB

## Project Board
- [#248 Flow Profiles can't be deleted](https://github.com/bbc/tams/issues/248): See [inline comment](https://github.com/bbc/tams/issues/248#issuecomment-6216679444)
- [#239 Big picture principles](https://github.com/bbc/tams/pull/239): Review requested
- [#198 Finding Flows to Play](https://github.com/bbc/tams/pull/239): See [inline comments](https://github.com/bbc/tams/pull/198#discussion_r4295304635)
- [#242 Flow Status endpoint](https://github.com/bbc/tams/issues/242): Now merged

## Governance Update
SMG: Found out who in the BBC can sign the paperwork - now awaiting Linux Foundation to sign it  
SMG: Any progress on the logo question?  
CS: Work was done for the TAMS community: slightly grey area  
JE: Could check logo into TAMS repo - at which point it becomes a contribution and becomes Apache 2.0  

JS: What about TAMS website? Logo and assets are a part of that?  
SMG: What's the website code licence?  
JB: Unsure. Should put a licence on it. Apache 2.0 makes sense since that's what TAMS is  
JE: Suggest explicitly adding the brand to the website codebase: can then use the Git workflow for tracking changes  
CS: Versioning built into the brand kit, so having the track record in Git makes sense.  
JB: There's a "here is the brand" page on the website - that's all in the website codebase  
SMG: So I guess it's just a matter of setting a licence on the repo  

SMG: Domain is easier - just need to do it  
JB: Yes - there's a button to press  
JS: Will assign ownership of GitHub org as well once the project formation step is done  

JS: On the website. There's a few PRs open on the repo  
JB: Will make a note and merge those  

SMG: TSC recruitment. How many people do we want to recruit, and what type. Part of the goal of our governance work was that TAMS was owned by the community, so wouldn't want undue BBC control, but want to be lead by the rest of the TSC and community on this.  
SMG: Propose TSC closed meeting next week for shape of person spec  
JB: Looking at who owns the spec and contributes the most, at present that's SMG and JS: it would make sense to retain both of them for the time being  
RLE: Agree that it makes less sense for me to stay here: not able to contribute in the same way  
JB: Having a view from the user base is useful too. Loathe to remove a major contributor at this point in the project's lifecycle  
RLE: Happy to step back  
JE: Thinking about best interest for project and community  
JS: Not too worried: still open meeting and we have other contributors (e.g. DOD) to talk us through thinking and changes. Would not expect contributors not being on the TSC would inhibit their ability to contribute to the project.  
RLE: JS's contributions lend considerable weight to arguments put to the TSC  

SMG: Will arrange a TSC session some time next week. Might make sense for us to have another "customer" in some sense, and maybe a store implementer's voice, but not sure how exactly we'd shape that.  
JB: Makes sense to include the customer and vendor split as well, and think about where SIs fit  

## Industry 
SMG: Community call  
CS: Tues 10, 1600 or Weds 11, 1600  
SMG: Slight preference for Weds 11, 1600 maybe. Will find a Voice of the Vendor.  
_Discussed rest of proposed call agenda: IBC update, TADS, spec_  
JS: Would be good to have a more broad discussion about C2PA  
SMG: Will follow up with C2PA team - draft PR flagged to discuss next time.  

SMG: Interop event dates. Not w/c 16 Nov - BBC could host 3/4 Dec  
DC: Excited to hear there's a planned interop. Can we welcome remote participants?  
CS: Yes - not always as good an experience but not a blocker  
SMG: Aware out-of-London is sometimes not ideal: higher friction  
CS: Will have a look in both London and Manchester  
SMG: Might make sense to have simultaneous in-person and online: trying to be in-person but host online usually isn't as good experience as leaning in to remote-first  
 
## Wider Strategy & Ecosystem
SMG: SOM and LPX and working together?  
RLE: Thinking about running something early-mid-March bringing some of those groups together: various people working on locations and who is interested. No dates fixed yet.  
JE: We talked about doing something on the general governance piece as well, on a shorter timeline  
JE: Probably can start those discussions as calls: getting people together is useful, but calls are easier.  
JB: Will follow up on SOM  
RLE: SOM runs a bus inside a newsroom, and has a fairly clear TAMS relationship. LPX moves media from streams<->TAMS and between organisations (whereupon it might be announced on a SOM bus) and started out looking at things like SRT: would be useful to discuss how LPX/TAMS data models fit together  
SMG: Would an LPX<->TAMS call be useful? Easy to arrange.  
JE: Yes, let's start with that  
JE volunteers to try and set up LPX session

## AOB
_JB gives a demo of a logging tool using TADS_

# 2026-10-02

*Attendees:Sam Mesterton-Gibbons (chair), Glenn Skare Pedersen, Shaun H, David A, Chris Swan, John Biltcliffe, Leila H, Georgina S, David O'D, James Elliott*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB


## Project Board
- [#247 types of UUID](https://github.com/bbc/tams/issues/247#issuecomment-5953621315) - Moved to backlog - some notes added inline

## Governance
SMG: Am trying to sort out getting the project contribution agreement signed  
SMG: Once done, JS will transfer GitHub org he's holding to the Linux Foundation, then we'll get the TAMS repo moved over  
JB: Will sort out domains and website repo once ready to transfer  

SMG: We said we'd recruit more people to the TSC, and some seats would be yielded. The BBC and AWS folks need to think about who steps back.   
SMG: Need to think about the sort of people we want to recruit and write some more person specs - let's do that in Slack and discuss next time.  
JB: Need to figure out the makeup of people we want. Vendors, SIs, users etc. From there we can work out the detail of the people we're looking for. Makes sense to consider next time. Need to figure a timeline too.  
JE: We're still on a journey - we know the current position is the right one for the immediate term, but that won't be our final form. So we shouldn't assume that the founders of TAMS necessarily need to immediately go from 3 members to 1 - we could consider 3 to 2 and then 2 to 1 - don't necessarily need to assume that reduction. We should discuss.  
SMG: Yes, we should discuss that.  

JE: How do we feel about referring to BBC R&D team as "founders"?  
JB: Have been using "original authors" for the same.  
DA: In some ways the term "founder" implies ownership (in the sense of a founder of a company) which may or may not be what we want

JB: Question around the wider industry bodies. Had a discussion with SOM team who are in a similar place, and would benefit from us getting together. Discussions strongly resonated. Similar story across some other projects too.  
SMG: There's a paper about this we've been sent from SOM (which I haven't read yet, but will).  
JE: LPX are in a similar vein. Idea of alliances come to mind here, and given we've talked about doing some kind of event, maybe it makes sense to roll this into that space as well.  
JB: There's probably two things here: talk of an event in around March next year and also the nearer-term governance piece.  
SMG: Probably need to arrange that governance discussion sooner than March?  
JB: Yes - will try and arrange  
_...some discussion about where to host that_

SMG: LF will do a press release if we have 5x members who'll support TAMS: AWS and the BBC make 2x - can we find 3x more. When LH and RW looked into this, it looks like we just need a line in support from some people.  
_after some discussion GSP located https://raw.githubusercontent.com/jmertic/lf-landscape/refs/heads/main/landscape.yml and we have some people to go and ask now_ 

## Industry Engagement
SMG: Thinking about community calls and interop events: we should probably try and organise these things  
_collectively agreed proposed 12th October date now too close_  
SMG: Will go look at rooms again for BBC - CS will do the same at AWS, to try and find a date in November  

SMG: Willing to run the community call  
CS: Proposal is 15th October  
JB: Is there anything in running events and mailing lists in the Linux Foundation  
SMG: Believe there's a function for that (and VC/webinar)  
DOD: Yes, there is - has some really robust capabilities  

JB: Going to start the solutions page on the website. Going to change the resources page to have a Solutions page including TAMOSS, AWS implementation, others (and then Resources is things from the TSC/spec focused)  

JB: Also could do with getting some more blog content. Not sales pitches, but customer stories, tech howtos, case studies etc.  
JE: Wished I'd caught some interviews/recordings of some of what I'd seen at IBC to drip-feed into the blog. Would be kinda neat if someone manages to do that at NAB?  
JB: Event in March might be a good opportunity to do that too  
JB: Very easy to get content on the blog platform  
GSP: NAB New York might be an option to do something like this too - high concentration of TAMS users  
CS: Could see who we have at NAB NY as well - likely new SA working on this in the US  
GSP: Will have a think about what that looks like in practice - we have a booth so can see what we can do.  

## AOB
DOD: Been working on TAMS endpoint validation tooling: runs a suite of OpenAPI spec checks against your TAMS endpoint  
_...proceeds to give a demo_  

DA: Built a non-indexed data store "TEDS" that ties together TAMS and TADS flows. Demos receiving a satellite feed and writing it into TAMS, writing all the metadata into TADS and providing an interface to explore it for compliance recording.  
_...gives demo_
DA: Also been working on streaming without HLS - got a 30ms keypress to glass latency  

# 2026-09-18

*Attendees:Sam Mesterton-Gibbons (chair), David A, James Elliott, Shaun H, Richard Lynton-Evans, John Biltcliffe, Chris Swan, James Sandford. Apologies from Glenn Skare Pedersen*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB


## Project Board
- [#244 Full API paths in AppNote 0014](https://github.com/bbc/tams/issues/244): Triaged in
- [#245 Alternative event stream mechanisms](https://github.com/bbc/tams/issues/245): See [inline comments](https://github.com/bbc/tams/issues/245#issuecomment-5730845187) - triaged in
- [#242 Flow Status Endpoint](https://github.com/bbc/tams/pull/243#issuecomment-5730877186): Now awaiting review

## Governance
SMG: BBC internal legal team have reviewed the Linux Foundation formation paperwork and supported our conclusions (from 21st August) that we should stick with Apache 2.0. Now working on getting the paperwork signed, and will work out what needs to happen from the non-BBC contributors to TAMS. Will update again when there's more to share.

## IBC Update
- SMG: Lots of people had heard of TAMS across IBC! Lots of pin badges were worn.  
- JB: Surprising number of audio people we saw with TAMS demos or implementations. Mostly spawned from the needs of visualised radio and might be an interesting space to see continuing to grow.  
- JB: Also seeing similar effects elsewhere with other players who have customers starting to ask TAMS-shaped questions so they're developing solutions.  

- JE: Asked a vendor about interoperability: "is it TAMS at the heart, or an interop piece". For the former, asking about access and authentication and the guidance we've put together. Generally because the storage of chunks of time relied on their existing model, they relied on that existing model. Got to talking about fine-grained authz, and a possible pre-signed URL approach. Posed a theoretical question about how this is solved in other OSS tools: e.g. things like AD explore this space.  
- JS: Pre-signed URLs are allowed in the spec, but it doesn't really explain how to use them.  
- SMG: Although the spec is sufficiently thin on this topic that I'm not sure it would be implementable  
- JS: Although a client could probably figure out what to do with it from the spec, just there's no guidance on how to generate/validate it  
- JB: Had some discussions with other vendors on this: need to see about having some discussions and generating some useful output for the community (but this is early days at the moment).  
- JS: Need to explore how to handle off-spec auth as well: how do we provide enough info that a vendor can be confident in their chosen approach, without going too far into the weeds  
- SMG: Think we can do this using some of the newer RFCs in OAuth et al. There's an interesting option around doing  
- JS: Should we do a workshop on this at some point and try and dig in to the finer technical details  
- JE: Need to use a little care, because in some cases this is quite commercially specific and we'll need to consider the mix of participants  
- JB: Might do a selection of small working group discussions and then bring that together into a wider approach  
- SMG: Might be able to publish some work on this: we have a nice diagram of a proposed piece of work (that hasn't started yet!) - could de-BBC it to remove references that don't make sense internally.  

- JB: Thinking about doing a more interop-focused session, probably in the autumn, probably based in Manchester, UK (but with some virtual participation). Now working to confirm dates and then get something booked.

## AOB
- DA: We discussed some time ago storing JPEG-XS and what you'd put it in, and then we started thinking about how you'd do byte-range requests to find the right parts. Now we're thinking about thumbnails, and how you might deal with multiple timeranges (e.g. the hourly thumb and the 1-second thumb). Could do a thumbnail-per-object, but it produces a lot of objects.  
- DA: Could we have some sort of decimated list of content: so we can zoom out on the list when requesting certain sorts of objects from TAMS. Similarly how do you get an index to access into the object.  
- JB: Images is supported already, it's how TAMS Tools does thumbnails. Have seen demo of decimation in thumbs, but don't really know how it works. Talked during original images work on trick-play where you put lots of thumbs in one image and reference where they are: parked to come back to.  
- DA: Also there's data that's like an image, but isn't an image, and is still a puzzle too  
- JS: Possibility to add a query paramter to `GET /flows/<flowid>/segments` that is a "return rate": preferred spacing of segments returned - or generally some way to ask for a sparse list. Unsure how much that performance optimisation improves resource usage vs. doing it clientside.  
- DA: Or ask for the range and then pick the ones you want  
- JB/JS: Or get the segments without a presigned URL, and then come back and request a URL for the object ID  
- JS: Get URL doesn't have to be an object URL: you could encode more into that URL like a range request: although you'd need something at the other end that understands how to read it  

- SMG: You could put an index at a predictable location of your object (e.g. the first kilobyte) and then grab that first and make a range request afterwards.  
- SMG: Or you could invent a segment format that indicates byte ranges for a big object.  
- SMG: Or you could abuse the fMP4 init segments to store the whole object in the init segment...  
- JS: Don't do that. Don't do crazy weird stuff. (_SMG, ed:_ fair enough)  

- JS: An approach of providing a URL-per-frame isn't completely crazy for this either - we know other people are doing this  

- JE: If you had a filesystem, it's fairly common that you'd have a sidecar to avoid this problem, because it told you some of the information needed to jump into the right place in the file. However it ends up being quite proprietary. Would be good to think about a way that solves this problem more openly.  
- JS: It's ok if the architecture and implementation are proprietary, so long as the interface is not  
- SH: Can you use TADS here?  
- JS: Not sure: it removes the layer of indirection of going from segment listing -> URL -> media. Instead you just get some JSON back directly.

- JE: Some people don't love MPEG-TS. Some people don't love that they have to implement MPEG-TS and then seek in it. Some people would like us to be more specific than the "you can implement anything you like". It might be sensible for us to try more things that deliberately don't use MPEG-TS to see if some of these problems surface.

- DA: Is there another Community Call coming up?
- SMG: There will be, but it currently isn't planned. We should plan one.

# 2026-09-04

*Attendees: Sam Mesterton-Gibbons (chair), Chris Swan, Glenn Skare Pedersen, James Elliott, James Sandford, Shaun H, Richard Lynton-Evans, Georgina S, David A, John Biltcliffe, Dan J*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB


## Project Board Updates
[#242 Flow status endpoint](https://github.com/bbc/tams/issues/242): was discussed to go in to v8.2 and got missed in the process. Now Issue and PR exists to add it

## Governance
There was no further feedback on the governance proposal in [#211](https://github.com/bbc/tams/pull/211).

The matter was put to a vote, which was unanimously carried.

SMG will mark the ADR as Accepted and merge the PR, and put some comms on the TAMS Slack.

BBC Legal will work their way through some draft paperwork that the Linux Foundation provided us, and begin the steps to move TAMS out of BBC ownership. SMG will update when progress is made on that front. SMG will also notify the Linux Foundation of our decision.

## IBC
JS: BBC R&D have been thinking about a Time Addressable Data Store (TADS) specification, which is currently in early alpha. That will likely be released as open source within the next week. Initially this will be a BBC R&D project under the BBC's GitHub. Once it is mature enough to deserve a place in the wider ecosystem, JS/SMG/et al will bring a discussion to the TSC about whether it becomes part of the TAMS ecosystem and what to do about governance models.

JS: For now this isn't necessarily the right answer to what to do about time addressable data stores, but it is an answer, and gives a point to work around.

JE: Has anybody lined up any meetings people talked about with anyone around governance? Might be an opportunity to line some up next week.  
SMG: Going to get on to Brad and Willem next week - need an intro from Rob W.  
JE: Will look into SMPTE.  

JB: New branding is up, as is the new website at https://tams.org. The redirect from the old website isn't working, which JB is working on. There are cards and stickers at IBC - stop by the AWS stand.

JB is also collating known TAMS demos and presentations to post on tams.org. We discussed some of these to try and make sure we've captured the ones we know about.

## TAMS Content in other systems
JB: There's a grey area in AppNote 0014 when you have a TAMS API with additional sections of path parameters between the domain and the TAMS API. For example if you have `tams://tams.example.org/my/awesome/tams/store/flows/<flowid>` is that allowed? Assume probably yes, but the appnote is quite vague.  
SMG: Yes, the intention is that it works that way, but the documentation doesn't explain that very well.  
JS: Came up in the TADS space. Question whether it's useful that you can use `https://` or `tams://` pseudo-protocol. Especially when referring to media that's in other systems.  
RLE: This crosses over into LPX which has an adjacent problem in working out where the media is. Will watch this space.  
JB: If we get AppNote 0014 updates, specs that start talking about this should be referred across to that master reference.  
JB: Will put in an Issue.  


# 2026-08-21

*Attendees: Sam Mesterton-Gibbons (chair), John Biltcliffe, Leila H, James Elliott, Glenn Skare Pedersen*

## Agenda
* Review the project board, look at open/blocked PRs and TAMS continuous improvement
* Progress of governance process
* Wider industry engagement
* Strategic review
* AOB


## Project Board
- [#240 Container missing from multi-essence Flows](https://github.com/bbc/tams/issues/240) - Bug found after release due to schema refactoring, now repaired
- [#239 Principles](https://github.com/bbc/tams/pull/239/) - awaiting review

## Governance Discussion
No feedback yet on proposal to go to Linux Foundation - it's summer holiday season!

Vote remains set for Friday 4th Sept

### Community Specification Licence
The Linux Foundation suggested we take a look at https://github.com/CommunitySpecification/Community_Specification as an alternative to Apache 2.0 - some research (but no professional legal advice) suggests the stronger patent protections may be useful for a specification (as TAMS is) rather than a piece of software.

However switching to it would mean relicencing (do-able) and also it's not a standard open source licence like Apache 2.0. Most large organisations retain a list of standard licences they can engage with and this isn't often one of them, so would require extensive legal review for everyone before they can start contributing.

The strength of the associated patent protections are unclear: theoretically it may be possible to make a contribution to TAMS which escapes the patent grant in Apache 2.0, but for which an implementation is infringing. SMG is awaiting a followup discussion with an internal legal team.

Additionally the overall novelty of TAMS is quite limited: it works well because it's open source and common foundation: the actual technology is an evolution of 20 years of prior art in various places, all rolled together under a common banner.

## Website and Graphics
JB is working on getting new website ready to go, and also sorting out the graphics in various places. Has made minor layout tweaks. Will put branding package on new website.

## Wider industry engagement
Plans for the TSC to catch up during IBC, for those who are there

# 2026-08-07

*Attendees: Sam Mesterton-Gibbons, James Sandford, Glenn Skare Pedersen, John Biltcliffe, Dan J, Georgina S, Leila H, Chris Swan, Shaun H*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* Pre-IBC prep work
* AOB

## Project Board
- [#190 Profiles](https://github.com/bbc/tams/issues/190#issuecomment-5217762066): Ready to merge - merged during meeting
- [#237 Tag endpoints missing list types](https://github.com/bbc/tams/issues/237): Bug fixed, PR ready to merge
- [#188 Roles](https://github.com/bbc/tams/issues/188#issuecomment-5218530335): See [issue comment](https://github.com/bbc/tams/issues/188#issuecomment-5218530335)
- [#214 Source collected by](https://github.com/bbc/tams/issues/214#issuecomment-5217888262): See [issue comment](https://github.com/bbc/tams/issues/214#issuecomment-5217888262)
- Various other things are ready to merge ahead of release next week

Will cut a release next week - hopefully early next week once the awaiting PRs have merged. JS will write a changelog.

## Governance
SMG: [#211](https://github.com/bbc/tams/pull/211/) updated with complete SWOT table, new option about funded Linux Foundation to make the distinction clear, and detailed research. TSC has been sent some final decision wording to review so we can share early next week.  
SMG: That moves our timeline a bit: discuss next time, vote on 4th September, decide.  
JS: Could put a special in? Although if it's clear next time, we decide next time.  
CS: Not sure how much engagement we'll get, but good to let people have their say. Also need to consider asking the relevant org if they're happy?  
SMG: We have an invitation from LF to come talk to us on this topic. Do we want to take them up on that for next time?  
JB: Risks derailing the community discussion  
JB: Suggest LF session out of sync, then we discuss with the community as planned.  
SMG: Ok, let's do that. Then we publish next week, discuss on 21st, vote either on 21st (if no feedback) or 4th. Need to confirm that with other TSC members prior to publication.  

## IBC Prep
JB: Collecting sessions of interest for IBC from various partners. Will start chasing closer to the time if we don't get people I know should be in there.

## Branding
CS offers to do a show and tell on branding work  
JB: Have also bought tams.org after a bit of work. Now need to work out how to use that and the brnading together.  

CS: Demonstrated some AI-assisted brand identity documentation  
SMG: Any objections to moving ahead with this branding and sharing it for IBC?  
_No objections were raised_  

SMG: Will invite objections from absent TSC members, but would be nice to share that for IBC  
CS: Will extract the relevant parts of the brand kit ahead of IBC  
JB: Will likely create a brand page on the website

JS: Do we need some guidance on when you can and can't use this?  
SMG: Could have a certification scheme later  
JB: Ok, so we put just the main lockups and not a built on/powered by  
SMG: And then we put this on tams.org when it launches  
JB: Yes - might build it there and then transition the old website to point to the new  
JB: Also working on some more interactive guides for working on TAMS which will eventually appear on the public website too: designed to be both human readable and scrapable  
_New guides were demonstrated, and are very nice_  

GSP: Partner page? Can we share that ahead of IBC?  
JB: Robin was going to do a table to capture the data - who is where at IBC is easy because it's all text, whereas this is logos and images. Need a process - will chase. Will try to get it done in time.  

## AOB
JS: Following merging of the init segment support a little while ago, I got on to the person thinking about C2PA live appnote updates: he's working on it, although will chase a little bit. Hoping to have a draft PR ahead of IBC.

SMG: Anyone know anything about https://tams.media/ ?  
_Nobody does. References to PHRAME in a few places but not much more_  
JS: Concerned that this overlaps with the existing TAMS website, and dilutes the message. We'd prefer to consolidate than diverge our community.  

CS: Considering a TAMS interop in October in Salford - hopefully we can confirm that and start to socialise.  

# 2026-07-24

*Attendees: Sam Mesterton-Gibbons (chair), Glenn Skare Pedersen, Richard Lynton-Evans, James Elliott, John Biltcliffe, Chris Swan, Dan J, James Sandford, David A, Leila H, Shaun H*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* AOB

## Project Board and PRs
- [#206 Review Tags for elevation to core spec](https://github.com/bbc/tams/issues/206#issuecomment-5070475486): Review complete, ready to merge  
- [#226 Audio channel mapping](https://github.com/bbc/tams/issues/226): New, ready for triage  
- [#231 Authz changes in proxy example](https://github.com/bbc/tams/issues/231#issuecomment-5070496119): Draft PR to align examples with spec, no rush  
- [#190 Flow Profiles](https://github.com/bbc/tams/issues/190#issuecomment-5070521619): Ready to merge next time, subject to final comments 
- [#236 Be clearer about setting bitrate fields](https://github.com/bbc/tams/issues/236): Came out of Flow profiles, ready for triage  
- [#232 Tenancy and isolation](): Waiting for Akshay to come back with more thoughts following some reading  
- [#233 S3 Key Sharding](https://github.com/bbc/tams/issues/233#issuecomment-5070568003): Need to figure out if we want to make any generic recommendations
- [#228 Deleted async Flows read only](https://github.com/bbc/tams/issues/228): Good discussion on the ticket - actual issue is inconsistency in the docs, lead to...  
- [#234 Inconsistency in documentation around Flow DELETE](https://github.com/bbc/tams/issues/234): Needs triage  
- [#235 Decide approach to diagrams](https://github.com/bbc/tams/issues/235#issuecomment-5070630668): New, ready for triage  
- [#214 Source collected by](https://github.com/bbc/tams/issues/214#issuecomment-5070693663): Will add missing field  

## Governance progress
SMG: Finished discussions, now putting proposal together  
JE: Set out to turn the research notes into something we could publish. Noted in the course of it we said we'd decide a host organisation _and_ set out an open source strategy. We've clearly addressed the first bit, the second not so much, so I put something together  
JE: _Ran us through proposed strategy_  
JE: Shared a plan around that research process (_there were nice diagrams, which will be shared later_)  
JE: There are some limitations in that research, which produce some questions we should go away and answer an then review  
CS: We originally discussed a timeline where we make a decision ahead of IBC - would be good to try and meet that. Not sure we'll be able to land that on fortnightly calls  
RLE: Having done some reading around the funded/unfunded piece it is complex, and I'd like to make sure we understand what our options are and which options we propose that we tick  
JB: If we're going to put something out about a decision, do we need to have spoken to that organisation and got some tacit agreement too? So we need to propose, decide, get agreement, etc.  
JE: Do we collectively feel we have enough information to make that decision. There is some time pressure, but we shouldn't let that overtake the need to make the right decision  
JS: Two sides: what's the right decision for the BBC in terms of ceding control of this project, and what is the right decision for the community as a whole? In terms of risk comfort, we're reasonably comfortable with the initial proposal, and think we understand enough to make that choice. But I'm not against having more information  
SMG: Should we publish remaining analysis and review (e.g. the SWOT table) and then resolve the gaps in our pieces of work?  
RLE: JE's work is backwards-compatible, so we should make use of that. And then make sure we understand the options that we're ticking.  
JS: Is there something in our collective/some of our heads not written down? Do we need to capture it better?  
SMG: Suspect this is only in meeting notes from our 2nd LF meeting: we should pull that out.  
SMG volunteers to pull that out, JE will tidy up by next Friday  
SMG: Will also publish our SWOT analysis shortly  

## AOB


# 2026-07-10
*Attendees: Sam Mesterton-Gibbons (chair), Richard Lynton-Evans, Robin F, Glenn Skare Pedersen, James Sandford, James Elliott*  
*Apologies: John Biltcliffe, Chris Swan*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Work ahead of IBC
* Progress of governance process
* AOB

## Project Board and PRs
- [#219 Segments not in time order](https://github.com/bbc/tams/issues/219#issuecomment-4935887896): Now merged
- [#131 Tag name parameters validity](https://github.com/bbc/tams/issues/131#issuecomment-4935901799): Will defer changing how we approach this until it becomes more widely supported and then use a newer version of OpenAPI spec
- [#188 Roles](https://github.com/bbc/tams/issues/188#issuecomment-4935956426): New PR open for review
- [#221 Unsigned S3 URIs](https://github.com/bbc/tams/issues/221#issuecomment-4935999091): PR discussed - comments welcome 
- [#189 Sorting Flow/Source listings](https://github.com/bbc/tams/issues/189#issuecomment-4936030082): Draft ADR published: comments and preferences requested

## Work for IBC
Discussion on what work we'd like to land ahead of IBC: either for a release we make at the time of IBC or just before, or for a release we make far enough in advance for implementations to land.

Current "in progress" tickets expected to land ahead of IBC
- [#188 Role names](https://github.com/bbc/tams/issues/188)
- [#214 Source collected by](https://github.com/bbc/tams/issues/214)
- [#190 Flow Profiles](https://github.com/bbc/tams/issues/190)
- [#221 Unsigned upload URLs](https://github.com/bbc/tams/issues/221)
- [#189 Sorting Flow/Source listings](https://github.com/bbc/tams/issues/189)

In addition we could probably do the two remaining spec changes which are:
- [#206 Review tags for elevation to core spec](https://github.com/bbc/tams/issues/206)
- [#209 Support permissions on storage backends](https://github.com/bbc/tams/issues/209)

In order to make a release in early August after a 2 week TSC review hold we need to land PRs in the next two weeks. James thinks that's doable.

### Discussion
SMG: Should we land this ahead of IBC (and expect implementations to come up to date) or during/after IBC so that pressure backs off?  
GSP: Being up to spec is high-priority, but the run up to IBC is a busy time  
JS: Note that all of this is non-breaking changes from a client's perspective  
SMG: So it matters for the store implementers: need to understand how this feels for the people who own a store implementation  
RLE: Not sure how significant it is: people can say "we support 8.1, and will support 8.2 in October or so". Also do we want to show off any significant addition at IBC?  
SMG: fMP4 is arguably the big one that comes in v8.2. Unclear how much support will be present in time for IBC. Flow Profiles might be the other big one  
RF: It tends to be a long-ish process anyway from a capability to flow from the spec to actual customer implementation  
RLE: Being clear when the fMP4 support lands is valuable to allow vendors to say "it's coming in Q2" or similar because it's all in their control after that  
JS: Also C2PA support probably comes in v8.2 (if the AppNote gets written in time)

Conclusion: We will release v8.2 on or about the TSC meeting of 7th August. It will definitely contain fMP4 and everything currently merged in `main`, and should contain the current In Progress/In Review tickets too.

## Governance update
TSC have wrapped up their discussions and are putting together a proposal for the future governance of TAMS.

1. Throughout July we'll build out the proposal among the TSC, which will consist of:
    1. Review of ADR0046: confirm that is the right direction and that we can do detailed analysis based on its conclusion
    2. Detailed analysis of the options in various forms
    3. Summarising our thinking and conclusions
2. Proposal is circulated to TAMS community and comments invited. A date for a vote is set (will be during a future TSC meeting)
3. At that meeting: discussion opened on the proposal and whether to accept it, or to reconsider
4. A vote is called of the TSC members on whether to proceed or reconsider

## AOB
JS: Should #206 and #209 move to the top of the backlog as the remaining technical changes?  
SMG: Yes.


# 2026-06-26

*Attendees: Sam Mesterton-Gibbons (chair), Shaun H, Leila H, John Biltcliffe, James Sandford, Dan J*  
*Apologies: Chris Swan*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* AOB

## Discussion Items
* [#188 Role Names](https://github.com/bbc/tams/issues/188): See [inline comment](https://github.com/bbc/tams/issues/188#issuecomment-4810492649)
* [#190 Flow Profiles](https://github.com/bbc/tams/issues/190): See [inline comment](https://github.com/bbc/tams/issues/190#issuecomment-4810106171)
* [#214 Sources Collected By](https://github.com/bbc/tams/issues/214): See [inline comment](https://github.com/bbc/tams/issues/214#issuecomment-4810113580)
* [#217 Mismatched Docs/Diagrams](https://github.com/bbc/tams/issues/217): Bugfix made, ready to merge once review finished
* [#219 Segments not in time order](https://github.com/bbc/tams/issues/219): Triaged for fix
* [#220 Include original segment example](https://github.com/bbc/tams/issues/220): Triaged for improvement
* [#131 `tag.{name}` in OpenAPI](https://github.com/bbc/tams/issues/131): See [inline comment](https://github.com/bbc/tams/issues/131)

## PR Statuses
* [#167 Init Segments](https://github.com/bbc/tams/pull/167) ([issue](https://github.com/bbc/tams/issues/194)): See [inline comment](https://github.com/bbc/tams/issues/194#issuecomment-4810223521)
* [#215 Include Object Timerange](https://github.com/bbc/tams/pull/215) ([issue](https://github.com/bbc/tams/issues/203)): Trivial change, will merge

## Governance
SMG: We've spoken to ASWF and Linux Foundation various times, and have some questions to push back.

SMG: Plan is for the TSC to meet and discuss and try to make a decision and proposal, to publish that to the community and then create space for discussion, then hold a vote as a TSC on our approach

JE: Want to push back a little on this process. Would prefer we are clearer or what we're voting on. There are still concerns and unanswered questions about exactly which way to go, and the process/analysis/writeup is all still a bit too limited. Don't want to give the impression we came together and made a foregone conclusion (that doesn't seem to be the case, but we should be clear).

_after some discussion on timeline_
SMG: The only timeline pressure here is that we said at the beginning we were going to have chosen a host org by IBC 2026.  
JE: By starting and doing some of the work, we could probably go back to the community that we couldn't do it by the planned deadline: the fact that we've done the work and have clear reasons to delay satisfies the deadline's intent, which was that we don't sit on it forever.  
JB: Agreed: more important to get it right than hit an arbitrary deadline

## AOB
SH: Some questions in chat
SMG: Will follow up

SH: Noticed that `format` isn't required in Flow Core, but is required in most of the types. Noted that there is an error message for it in some cases. Will write up.

DA: Have been testing 500x writers on 4sec chunks hitting our TAMS (5x Flows each for 2500 Flows) - generally running perf testing on own pipeline. Would be happy to explore that with other store implementations to characterise performance.
DA: Will publish some numbers and articles on that soon too

SH: Have fixed openAPI generator problems

_General discussion on weather and World Cup_
GKP: It's nice in Norway. Hoping we beat France tonight

# 2026-06-12

*Attendees: Sam Mesterton-Gibbons (chair), Richard Lynton-Evans, Glenn Skare Pedersen, Georgina S, Leila H, James Sandford, Chris Swan, Rhys S-K, David A, John Biltcliffe*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* Partners on Website
* AOB

## Discussion Items
- [#188 Role Names](https://github.com/bbc/tams/issues/188): Thorny issue is audio channel mapping: expect updates in the next week or so: have some sessions with BBC teams to think about it
- [#204 Flow Generation Description](https://github.com/bbc/tams/issues/204): Wording improved, now merged
- [#209 Permissions on Storage Backends](https://github.com/bbc/tams/issues/209): Now triaged into backlog
- [#213 Checksum Implementations](https://github.com/bbc/tams/issues/213): see [inline comments](https://github.com/bbc/tams/issues/213#issuecomment-4691799786)
- [#194 Init Segments](https://github.com/bbc/tams/issues/194): see [inline comments](https://github.com/bbc/tams/issues/194#issuecomment-4691881817)

Also [#191 Transform](https://github.com/bbc/tams/issues/191) 

## Governance
Had a session with Academy Software Foundation a few weeks ago: useful and effective conversation.

### Academy Software Foundation
One of our considerations for which organisation to go with is losing/moving our community (and the cost of movement). Interesting development from this is we wouldn't necessarily be leaving our community, but joining another one (possibly very directly - e.g. merging Slack spaces together). It would be a bit of a change though: e.g. ASWF Slack is channel-per-project and perhaps not as chatty as we are on average.

There is clear appetite to expand the ASWF beyond it's original film/VFX remit. There is a discussion to have as to whether that is the right thing for us to be involved in. There's also a consideration as to whether this is the equivalent for TV/broadcast, or whether there's another space.

Looking at the other projects in ASWF, some of them are well aligned with us: e.g. OpenTimelineIO. Working together could be beneficial to us connecting with other parts of production workflows.

There are ASWF events annually: this could be a useful route to running events like TAMSCon every year without the massive overhead someone otherwise has to take on.

### Next Steps
Have a discussion with Linux Foundation later today. Will pull together a session to further discuss options in the coming weeks, specifically on this topic.

We originally said that the TAMS repo would move to a different governing organisation by IBC: that's still the aim.

## Partners on Website
We discussed last time putting a directory of tools and capabilities on https://timeaddressablemediastore.org/ - there's a draft that's been put together (and the feedback from last time has been taken on: images are now of products rather than logos).

JB discussed how we now need to collect descriptions, images and logos once we're happy with the shape and style. Will need to put together some requirements about what's required, e.g. images.

On the requirements to be on the page, broadly it has to be something that exists that could be made use of, not a future project.

## Logos
CS: Still playing with it. Need to keep playing with it
JB: Would like to put a brand kit on the website too: bits and pieces of logos and descriptions are appearing in places, it would be better if that was consistent. Logo, colour scheme, general consistent guidance

## Recommended Formats
DA: It would be useful to have some common formats or recommended use cases for interoperability testing
JS: We had some discussion on that in the context of profiles: that we'd provide a small number of "standard profiles" that have a strong global identity (but that you can have your own "house format"). 
SMG: Would be useful to have some suggested profiles: could start an Issue and share that with the community

JB: More generally there's an interesting question about essence validation and whether the e.g h.264 inside a Flow is correct and functional
DA: Lots to validate, so we might not be able to cover all of it

## IBC
Discussions are starting to happen about TAMS at IBC among the various organisations/vendors/users. If interested, speak to John B or Chris S who have a fairly wide view of the ecosystem.

JS: Might be interesting to share the message that now TAMS is being deployed for real: compare to 2025 where we were seeing products coming to market, since then we're seeing real deployments.
JB: Very useful to get writeups on this from the people involved

# 2026-05-29

*Attendees: Sam Mesterton-Gibbons (chair), Richard Lynton-Evans, Glenn Skare Pedersen, James Sandford, James Elliott, Dan J, Thomas P, Georgina S, John Biltcliffe*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* AOB

## fMP4 init_segments
See inline discussion: https://github.com/bbc/tams/issues/194#issuecomment-4575861886

## Discussion items
- Bug reports on the spec: webhooks are missing `responses`, which is triaged for fixing [#200](https://github.com/bbc/tams/issues/200)
- Discussed duplicate model names issue [#201](https://github.com/bbc/tams/issues/201) - now triaged into backlog
- JS has put in tickets for all remaining work in the BBC R&D Jira on the TAMS spec. These are [#203](https://github.com/bbc/tams/issues/203), [#204](https://github.com/bbc/tams/issues/204), [#206](https://github.com/bbc/tams/issues/206), [#207](https://github.com/bbc/tams/issues/207), [#208](https://github.com/bbc/tams/issues/208) and [#209](https://github.com/bbc/tams/issues/209)  . Now added to main backlog

## Open PRs
- [Transcode Architectures](https://github.com/bbc/tams/issues/191#issuecomment-4575947051) - ready to merge. Will flag at community call 
- [Collected By](https://github.com/bbc/tams/pull/183): Needs a matching Issue. Next step is to implement spec change

## Community Call
Where we talk about PRs: it's a call-to-action to discuss on the PRs ahead of merging

More generally we have an agenda for Weds 3rd.

## Partners on Website
JB: We talked a while ago about getting a list of partners on the https://timeaddressablemediastore.org/ website or generally the shape of the community - JB has built a demo page exploring what this might look like

- Some questions about when you split between cards or not - e.g. some vendors might have multiple small capabilities that fall into separate cards or don't
  - Possibly one deployment/application = one card, but we're not sure on how to do this yet

- Plan to do a call for content at Community Call to get logos and descriptions

- RLE: What's the bar at which people are able to add things?
  - JB: We need to have a think about that - probably there is some level at which something is worth including/someone we've talked to/generally not a free for all. But we need to come up with some guidance.
  - JS: May need to manage down the number of entries in this list: e.g. lots of small tools from a company might not warrant 10s of cards

- JE: Might be good to have some guidance around the graphics - for example about use of logos: would be better if the graphic represented the product or project rather than the company logo
  - Could have a smaller company logo next to their name, or a screenshot, or a diagram
  - JS: Definitely prefer some sort of representative image

- JS: Might be easier to consider the bar at which things get added depending on when they pass the validation suite...when we've built the validation suite

- RLE: Initial stab at some guidelines:
> - Usable implementation at the point that the card is made available - i.e. not aspirational  
> - Solution works directly with the TAMS API  
> - There's a link to a product page/github repo  
> - Provide us with a usable graphic (in an aspect ratio that looks good in the space)!  

## TAMS Release
TAMS v8.1 released this week - see https://github.com/bbc/tams/releases/tag/8.1

Expect next release to come much sooner, because we're working on more features and spec changes rather than just appnotes

JB: We should post on the blog and LinkedIn
SMG: Yes. Will draft
JS: Release notes describe changes that may be required

## AOB
- The proposed approach of putting checksums into headers in [#193](https://github.com/bbc/tams/issues/193) doesn't actually work in S3 presigned URLs: you have to know the checksum at the time of creating the URL
  - It's not clear whether this is unique to S3, or true of most cloud object stores
  - We need to think about how this changes the appnote/guidance: currently that is a "SHOULD" but we could improve it a bit
  - Will open an Issue to work on this

# 2026-05-15

*Attendees: Sam Mesterton-Gibbons (chair), James Sandford, Richard Lynton-Evans, Chris Swan, James Elliott, Shaun H*

## Agenda
* Review the project board
* Look at open/blocked PRs
* Progress of governance process
* AOB

## MPTS Updates
* Various TAMS panels at MPTS this week - generally lots of people enthusing about the benefits of TAMS
* Some discussion of how TAMS reduces storage footprint and is more cost effective than other approaches
  * There is work to do to rigorously prove this, however organisations that deploy TAMS are sharing impressive savings

## Project Board and PRs
* [#193 Integrity Models](https://github.com/bbc/tams/issues/193#issuecomment-4460286081): James summarised how this came about and the discussion with BBC AT&S, and the material covered in the AppNote. Ready to merge
  * Some discussion on how you can in some circumstances store checksums in tags (see ADR/AppNote in that PR) - similar thinking applies more generally where you manage data
* [#191 Transcode Architecture](https://github.com/bbc/tams/issues/191#issuecomment-4460394368): James summarised what is in these two PRs. Some discussion on terminology and scope
* [#194 fMP4 Init Segments](https://github.com/bbc/tams/issues/194#issuecomment-4460484921): See notes on Issue
* [#173 Role Names](https://github.com/bbc/tams/issues/188#issuecomment-4461224501): See notes on Issue

## Governance
ADR on host organisations drafted, being summary reviewed by TSC before being shared as a public draft, but there are a few tweaks to make before that happens.

- Still trying to set up to talk to ASWF - will keep trying to arrange
- SMG will speak to internal BBC contacts about who to speak to at the Linux Foundation

- JE: Should we work out the values of TAMS, what it is and who we are, and do some kind of SWOT analysis?
  - CS: Do the values fall out of decision making principles?
  - SMG: Yes, the decision making principles are a good first pass. We should review, and change as we think we need to
  - We'll set a session, but possibly defer for availability until ~June. SMG to put an Issue in so we remember

## Release
JS: We haven't had a release for a while, and should make one. Will post list of changes, but for the most part it's docs and appnotes since the last release of v8.0 in October 2025.
- If `label` is not set it returns a 404, which is inconsistent with the rest of the API (that would return an empty response)
- Signalling timeouts of URLs has been made more explicit.

There are a number of PRs in flight as discussed today.

There's also a couple of roadmap items (which will eventually become Issues):
- Webhooks are missing `object_timerange` 
- Sorting Flow/Source listings (this is [#189](https://github.com/bbc/tams/issues/189))
- Permissions on storage backends
- Better calling out where key implementation details are in descriptions
- Use of `default` in API specs, because the underlying tooling bugs are likely fixed
- Tidy up uses of regexes and types: some of our strings are excessively permissive in regexes compared to their descriptions
- AppNote on Flows where technical parameters change

Planning to make a release in the next few weeks - around the end of May.

# 2026-05-01

*Attendees: Sam Mesterton-Gibbons (Chair), John Biltcliffe, David A, James Elliott, James Sandford, Shaun H, Chris Swan*

## Agenda
* NAB Summary
* Progress of governance process
* Review the project board
* Look at open/blocked PRs
* AOB


## NAB Summary
* Overall a good show for TAMS: appeared on quite a lot of different stands throughout the show
  * Active on several vendor stands, including the logo (first time we've seen logos at trade shows?)
* Spoke to various vendors: people are actively coming to talk to them about it. Overall awareness is higher vs. last year where people had vaguely heard the name but didn't know too much of the detail
  * Now we're getting more awareness, good reactions and more followups where people want to know more and get involved in practive
* Number of new interested parties too, although the "we need a customer to ask" effect remains
* Lots of news, and US news organisations interested. Overall news remains low-hanging-fruit, although some sport interest is starting to come through
* Name-checked a few times by Devoncroft, from some expected and unexpected parties
  * Major news organisation interested in including TAMS in future facing news workflows
  * And other industry groups in their post-show: e.g. mentions from DPP, TVBEurope
* Overall a step forward, even from IBC 2025

## Governance and Host Organisations

* Sam and team carried out some desk research on possible host organisations: a fuller summary will be written up
  * Looked at Academy Software Foundation, Alliance for Open Media, Cloud Native Computing Foundation, Joint Development Foundation, Linux Foundation.
  * Considered what is involved in hosting a project, how governance works and the shape of the community in each case.
  * Conclusion is that all of the organisations considered eventually lead back to the Linux Foundation
  * Directly under the Linux Foundation is the most lightweight of the options, but also brings the least common community and structure, compared to some of the others
  * JDF is specifically intended for open specifications, but it's not yet clear whether that is appropriate for where TAMS is today.
  * Need to use this understanding to shape conversations and decision making now.
* John and Chris met with some folks from ASWF and got more of an introduction and background on TAMS
  * Keen to talk, and talk through the pros and cons of going with ASWF vs Linux Foundation
* **Action**: Chris will follow up and try and book in a session to discuss further - will figure out slots based on collective availability
* James S has provisionally registered a GitHub org, just in case we decided a path that caused us to have our own organisation was the correct one
* Should we talk to the Linux Foundation? 
  * Yes. **Action**: Sam to talk to internal BBC contact and set up a session
  * We should also have a discussion about JDF as an option there
* We should more firmly spell out the criteria and score the various possible organisations
  * This is probably an ADR. But one that we discuss as a group before publication?
  * **Action**: Sam volunteers to write an ADR, but given the non-technical nature of this decision, will share with the TSC first

## Project Board and PRs
Went through and demonstrated board, looked at open discussion items.

- [#186](https://github.com/bbc/tams/pull/186): JS did some Git archaeology to figure out why it is that way and didn't get anywhere, which suggests it's a mistake. Will update and merge
- [#191 discussed inline](https://github.com/bbc/tams/issues/191#issuecomment-4359717174)
- [#190 discussed inline](https://github.com/bbc/tams/issues/190#issuecomment-4359728004)
- [#183 discussed inline](https://github.com/bbc/tams/pull/183#issuecomment-4359737571)

## TAMS Community Call
* Need to get the next one in the diary: likely a post-NAB wrapup and general updates - the Weds/Thurs 4PM slot in the middle of May
* Let's split "who makes the call" and who runs and hosts it
* Will start a thread in the TSC Slack channel

## TAMS and time-based metadata
JB pulling together a small group of the people known to be playing in that space to do a first knowledge sharing event. Several people were interested in being involved in this - something will get set up

## Releases
JS points out we need to do a release. Will discuss next time.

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


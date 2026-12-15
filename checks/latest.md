# Verification log – 2026-12-15 (scheduled run, Mon 16:15 SGT)

**This run could not open any organiser pages, so events.json was not changed.** Third run in a row (2026-12-07, 2026-12-14, 2026-12-15).
- WebFetch failed with `getaddrinfo ENOTFOUND` for blackhat.com and www.safmc.com.sg (the tool says these hosts are outside the session's allowed network domains).
- Direct `curl` through the agent proxy was refused (HTTP 403 "this session's network settings don't allow this host") for defcon.org and www.asiatechxsg.com.
- Following the run rules ("If WebFetch cannot open pages, change nothing except the log"), events.json, meta.lastChecked, every `checked` date and the CRAWL.md watch list are unchanged.

**Fix:** in the claude.ai/code environment settings for this routine, set network access to Full (or allow-list the organiser domains), then re-run.

## Upcoming events (23)

"Dates / registration" columns show the values in events.json; they were NOT verified this run.

| id | URL(s) opened with WebFetch | Dates (events.json) | Registration (events.json) | Change | Notes / human check (search only) |
|---|---|---|---|---|---|
| bh27 | none (page failed: network policy) | 2027-02-28 – 2027-03-03 (unchanged) | open (unchanged) | no change | Search snippet of blackhat.com/asia shows 28 Feb–3 Mar 2027. **Human check (carried over):** events.json says early rate until 15 Jan; earlier runs saw 17 Jan in the official-page snippet. |
| safmc27 | none (page failed: network policy) | 2027-03-01 – 2027-03-01 (unchanged) | open (unchanged) | no change | **Human check (high priority):** search found no SAFMC 2027 dates (Science Centre page still shows the 2026 edition, 11–27 Mar 2026). events.json lists 1 Mar 2027, reg "open". If safmc.com.sg does not show 2027 dates, move it to the waiting list. |
| sca27 | none (page failed: network policy) | 2027-03-01 – 2027-03-04 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| ape27 | none (page failed: network policy) | 2027-03-03 – 2027-03-05 (unchanged) | open (unchanged) | no change | Not re-searched this run. |
| dccool27 | none (page failed: network policy) | 2027-03-15 – 2027-03-16 (unchanged) | open (unchanged) | no change | Not re-searched this run. |
| robosg27 | none (page failed: network policy) | 2027-03-20 – 2027-03-20 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| spark27 | none (page failed: network policy) | 2027-04-10 – 2027-04-10 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| genaix27 | none (page failed: network policy) | 2027-04-15 – 2027-04-16 (unchanged) | open (unchanged) | no change | Listings: 15–16 Apr 2027; pricing/tickets "to be announced". **Human check:** events.json says open (US$100 visitor pass). |
| aicsa27 | none (page failed: network policy) | 2027-04-16 – 2027-04-16 (unchanged) | open (unchanged) | no change | ti.to page appeared in search. Matches. |
| aisum27 | none (page failed: network policy) | 2027-05-26 – 2027-05-28 (unchanged) | open (unchanged) | no change | Via ATxSG 26–28 May 2027. Matches. |
| atx27 | none (page failed: network policy) | 2027-05-26 – 2027-05-28 (unchanged) | open (unchanged) | no change | Search: 26–28 May 2027 (asiatechxsg.com snippet). Matches. |
| sprint27 | none (page failed: network policy) | 2027-06-08 – 2027-06-10 (unchanged) | open (unchanged) | no change | Not re-searched this run. |
| cemat27 | none (page failed: network policy) | 2027-07-20 – 2027-07-22 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| itap27 | none (page failed: network policy) | 2027-07-20 – 2027-07-22 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| cts27 | none (page failed: network policy) | 2027-08-20 – 2027-08-20 (unchanged) | open (unchanged) | no change | **Human check (high priority):** no organiser or listing source for a 2027 Singapore date (2026 edition was 15 May 2026). events.json lists 20 Aug 2027 as "reported". Under the confirmed-only rule it should be removed and put on the waiting list once the organiser page can be opened. |
| sai27 | none (page failed: network policy) | 2027-09-08 – 2027-09-09 (unchanged) | open (unchanged) | no change | Not re-searched this run. |
| dcw27 | none (page failed: network policy) | 2027-10-13 – 2027-10-14 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| tw27 | none (page failed: network policy) | 2027-10-13 – 2027-10-14 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| gw27 | none (page failed: network policy) | 2027-10-25 – 2027-10-27 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| sicw27 | none (page failed: network policy) | 2027-10-25 – 2027-10-27 (unchanged) | interest (unchanged) | no change | Not re-searched this run. |
| switch27 | none (page failed: network policy) | 2027-11-02 – 2027-11-04 (unchanged) | tbc (unchanged) | no change | Not re-searched this run. |
| sff27 | none (page failed: network policy) | 2027-11-10 – 2027-11-12 (unchanged) | open (unchanged) | no change | Not re-searched this run. |
| cai27 | none (page failed: network policy) | 2027-11-30 – 2027-12-02 (unchanged) | tbc (unchanged) | no change | Not re-searched this run. |

No event has `checked` = 2026-12-15.

## Waiting for confirmation list

Nothing can be added back without WebFetch. All items stay.

| Item | Result this run |
|---|---|
| AWS Summit Singapore 2027/2028 | Not re-searched (last run: AWS page still shows 2026). Stays. |
| AWS Public Sector Day 2027 | Not re-searched. Stays. |
| Microsoft AI Tour Singapore 2027 | Not re-searched. Stays. |
| Google I/O Extended Singapore 2027 | Not re-searched. Stays. |
| Snowflake / Databricks World Tour SG 2027 | Not re-searched. Stay. |
| National Robotics Competition 2027 / WRO SG 2027 / ROSCon SG 2027 | Not re-searched. Stay. |
| Pro Integration Future Asia + The Security Event Asia 2027 | Not re-searched. Stays. |
| Safety & Security Asia 2027 | Not re-searched (aggregators: 9–11 Nov 2027). Stays. |
| Drones & Uncrewed Asia 2027 | Not re-searched (aggregators: 17–18 Mar 2027). Stays. |
| IEEE SPS Summit / ICIP 2027 | Not re-searched. Stays. |
| GITEX AI Asia 2027 | Not re-searched; organiser conflict unresolved. Stays. |
| Cisco Connect Singapore 2027 | Not re-searched. Stays. |
| 2028 editions | Not re-searched. Stay. |

## New candidates found (not added: organiser pages could not be opened)
- **DEF CON Singapore 2 (2027):** search snippet of defcon.org/html/defcon-singapore-2/dc-singapore-2-index.html gives **4–6 Mar 2027 at Marina Bay Sands**, right after Black Hat Asia. Registration status on the snippet is contradictory ("registration open" heading vs "online registration will open soon"). Training 10–12 Mar 2027 is tentative and excluded anyway (training). Strong fit for cns/csf. Add the conference once defcon.org can be opened.

## Searches run (4)
SAFMC 2027; Conversational Tech Summit Asia 2027; GENAIX 2027 registration; DEF CON Singapore 2027.
With fetching blocked no field could be changed, so the run did a short check on the open human-check items only.


## Manual browser check – 2026-12-15 (staff, in-app browser)
Pages opened directly because the cloud run is blocked by its network policy:
| id | page opened | finding | change |
|---|---|---|---|
| bh27 | blackhat.com/asia/registration.html | Early rate until Fri 15 Jan 2027; Business Pass and Student Pass offered | no change (15 Jan is correct) |
| safmc27 | safmc.com.sg | SAFMC 2027 registration open; 20% early bird until 15 Jan 2027 5pm; closes 12 Feb 2027 5pm | cost text updated |
| genaix27 | genaixworld.com/register | 15-16 Apr 2027; Visitor US$399, Delegate US$1,299 (early) | cost updated; audience Staff only |
| cts27 | conversationaltechsummitasia.com/singapore/tickets | CACES Singapore 2027 on 20 Aug 2027, tickets on sale | dateStatus confirmed |
| dcsg27 (new) | defcon.org DEF CON Singapore 2 page; sg.shop.defcon.org | 4-6 Mar 2027, Marina Bay Sands; registration open; S$440 early / S$340 SG students | added |

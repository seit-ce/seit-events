# Verification log – 2026-12-15 (scheduled run, Tue 16:45 SGT)

**This run could not open any organiser pages, so events.json was not changed.** Fifth blocked run in a row (2026-12-07, 2026-12-14, 2026-12-15 early run, 2026-12-15 16:44 run, and this one).
- WebFetch failed with `getaddrinfo ENOTFOUND` for www.blackhat.com, www.asiatechxsg.com and www.safmc.com.sg (the tool says these hosts are outside the session's allowed network domains).
- Direct `curl` through the agent proxy was refused (HTTP 403 "this session's network settings don't allow this host") for www.gitexasia.com.
- The run rules say "If WebFetch cannot open pages, change nothing except the log". So events.json, meta.lastChecked, every `checked` date and the CRAWL.md watch list stay as they are. The `checked` = 2026-12-15 values on bh27, safmc27, dcsg27, genaix27 and cts27 come from the staff manual browser check earlier today (section below), not from this run.

**Fix:** in the claude.ai/code environment settings for this routine, set network access to Full (or allow-list the organiser domains), then re-run.

## Upcoming events (24)

The "Dates / registration" columns show the values in events.json. This run did NOT verify them.

| id | URL(s) opened with WebFetch | Dates (events.json) | Registration (events.json) | Change | Notes |
|---|---|---|---|---|---|
| bh27 | none (page failed: network policy) | 2027-02-28 – 2027-03-03 (unchanged) | open (unchanged) | no change | checked=2026-12-15 (not changed by this run). |
| safmc27 | none (page failed: network policy) | 2027-03-01 – 2027-03-01 (unchanged) | open (unchanged) | no change | checked=2026-12-15 (not changed by this run). |
| sca27 | none (page failed: network policy) | 2027-03-01 – 2027-03-04 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| ape27 | none (page failed: network policy) | 2027-03-03 – 2027-03-05 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| dcsg27 | none (page failed: network policy) | 2027-03-04 – 2027-03-06 (unchanged) | open (unchanged) | no change | checked=2026-12-15 (not changed by this run). |
| dccool27 | none (page failed: network policy) | 2027-03-15 – 2027-03-16 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| robosg27 | none (page failed: network policy) | 2027-03-20 – 2027-03-20 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| spark27 | none (page failed: network policy) | 2027-04-10 – 2027-04-10 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| genaix27 | none (page failed: network policy) | 2027-04-15 – 2027-04-16 (unchanged) | open (unchanged) | no change | checked=2026-12-15 (not changed by this run). |
| aicsa27 | none (page failed: network policy) | 2027-04-16 – 2027-04-16 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| aisum27 | none (page failed: network policy) | 2027-05-26 – 2027-05-28 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| atx27 | none (page failed: network policy) | 2027-05-26 – 2027-05-28 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| sprint27 | none (page failed: network policy) | 2027-06-08 – 2027-06-10 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| cemat27 | none (page failed: network policy) | 2027-07-20 – 2027-07-22 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| itap27 | none (page failed: network policy) | 2027-07-20 – 2027-07-22 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| cts27 | none (page failed: network policy) | 2027-08-20 – 2027-08-20 (unchanged) | open (unchanged) | no change | checked=2026-12-15 (not changed by this run). |
| sai27 | none (page failed: network policy) | 2027-09-08 – 2027-09-09 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| dcw27 | none (page failed: network policy) | 2027-10-13 – 2027-10-14 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| tw27 | none (page failed: network policy) | 2027-10-13 – 2027-10-14 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| gw27 | none (page failed: network policy) | 2027-10-25 – 2027-10-27 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| sicw27 | none (page failed: network policy) | 2027-10-25 – 2027-10-27 (unchanged) | interest (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| switch27 | none (page failed: network policy) | 2027-11-02 – 2027-11-04 (unchanged) | tbc (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| sff27 | none (page failed: network policy) | 2027-11-10 – 2027-11-12 (unchanged) | open (unchanged) | no change | checked=2026-12-07 (not changed by this run). |
| cai27 | none (page failed: network policy) | 2027-11-30 – 2027-12-02 (unchanged) | tbc (unchanged) | no change | checked=2026-12-07 (not changed by this run). |

## Waiting for confirmation list

Nothing can be added back without WebFetch, so every item stays.

| Item | Result this run |
|---|---|
| AWS Summit Singapore 2027/2028 | Not checked: WebFetch blocked by network policy. Stays. |
| AWS Public Sector Day 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Microsoft AI Tour Singapore 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Google I/O Extended Singapore 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Snowflake World Tour Singapore 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Databricks Data + AI World Tour Singapore 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| National Robotics Competition 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| World Robot Olympiad Singapore Nationals 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| ROSCon Singapore 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Pro Integration Future Asia + The Security Event Asia 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Safety & Security Asia 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Drones & Uncrewed Asia 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| IEEE SPS Summit / ICIP 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| GITEX AI Asia 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| Cisco Connect Singapore 2027 | Not checked: WebFetch blocked by network policy. Stays. |
| 2028 editions (APE, GITEX AI Asia, ATxSG, GovWare, SICW, Tech Week) | Not checked: WebFetch blocked by network policy. Stays. |

## Searches run (0)
No web searches: with organiser pages blocked, no field could be changed, so snippet searches would not alter anything.

## Manual browser check – 2026-12-15 (staff, in-app browser)
Pages opened directly because the cloud run is blocked by its network policy:
| id | page opened | finding | change |
|---|---|---|---|
| bh27 | blackhat.com/asia/registration.html | Early rate until Fri 15 Jan 2027; Business Pass and Student Pass offered | no change (15 Jan is correct) |
| safmc27 | safmc.com.sg | SAFMC 2027 registration open; 20% early bird until 15 Jan 2027 5pm; closes 12 Feb 2027 5pm | cost text updated |
| genaix27 | genaixworld.com/register | 15-16 Apr 2027; Visitor US$399, Delegate US$1,299 (early) | cost updated; audience Staff only |
| cts27 | conversationaltechsummitasia.com/singapore/tickets | CACES Singapore 2027 on 20 Aug 2027, tickets on sale | dateStatus confirmed |
| dcsg27 (new) | defcon.org DEF CON Singapore 2 page; sg.shop.defcon.org | 4-6 Mar 2027, Marina Bay Sands; registration open; S$440 early / S$340 SG students | added |

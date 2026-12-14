# Verification log – 2026-12-14 (scheduled run, Mon 09:07 SGT)

**This run could not open any organiser pages, so events.json was not changed.**
- WebFetch failed with `getaddrinfo ENOTFOUND` (blackhat.com, www.safmc.com.sg). The tool reported that these hosts are outside the session's allowed network domains.
- A direct `curl` through the agent proxy was also refused (HTTP 403 "this session's network settings don't allow this host") for blackhat.com and www.asiatechxsg.com.
- Only web search worked. Under the run rules ("If WebFetch cannot open pages, change nothing except the log"), events.json, meta.lastChecked, every `checked` date and the CRAWL.md watch list were all left unchanged. This is the second run in a row with this problem (the last was 2026-12-07).

**Fix:** in the claude.ai/code environment settings for this routine, set network access to Full, or allow-list the organiser domains. Then re-run.

"URL opened" is "none (page failed: network policy)" for every event. The "search evidence" columns show what web search returned and are for human review only.

## Upcoming events (24)

| id | URL(s) opened with WebFetch | Dates seen (search only) | Registration seen (search only) | Change | Notes / human check |
|---|---|---|---|---|---|
| bh27 | none (page failed: network policy; tried blackhat.com/asia/registration.html) | 28 Feb–3 Mar 2027 | Open. Briefings S$2,050 early, S$2,250 regular. **Early rate ends 17 Jan** (snippet of the official page). Payment deadline 5 Feb 2027. | no change | **Human check:** events.json says the early rate runs until 15 Jan. Two runs of search now say 17 Jan. |
| safmc27 | none (page failed: network policy; tried www.safmc.com.sg/registration/) | No 2027 dates found. Science Centre page is out of date (2025/2026). | Not seen | no change | **Human check:** events.json lists 1 Mar 2027 with reg "open". No search evidence for a 2027 date. If safmc.com.sg doesn't show 2027 dates, this should go to the waiting list. |
| sca27 | none (page failed: network policy) | nscc.sg/portfolio/item/sca2027 exists ("returns to Singapore in 2027"), but the snippet gave no days | Not seen | no change | — |
| ape27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| dccool27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| robosg27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| spark27 | none (page failed: network policy) | 10 Apr 2027 (snippet of the SANS register-interest page) | Register interest | no change | Matches events.json. |
| genaix27 | none (page failed: network policy) | 15–16 Apr 2027 (listings) | Listings say pricing and tickets are "to be announced" | no change | **Human check:** events.json says open (US$100 visitor pass). Confirm on genaixworld.com/register. |
| aicsa27 | none (page failed: network policy) | 16 Apr 2027, in person and remote (ti.to snippet) | Tickets on ti.to | no change | Matches events.json. |
| aisum27 | none (page failed: network policy) | 26–28 May 2027 (ATxSG) | Via ATxSG | no change | Still "reported". |
| atx27 | none (page failed: network policy; tried www.asiatechxsg.com) | 26–28 May 2027, Singapore EXPO (snippets) | Not re-checked | no change | — |
| sprint27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| cemat27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| itap27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| cts27 | none (page failed: network policy) | **No organiser 2027 date.** One unofficial listing says "Singapore, December 2027". The 2026 Singapore edition was 15 May 2026. | Not seen | no change | **Human check (high priority):** events.json lists 20 Aug 2027 as "reported". The organiser called that date indicative, and no source now supports it. Under the confirmed-only rule this should be removed and added to the waiting list once the organiser page can be opened. |
| sai27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| dcw27 | none (page failed: network policy) | 13–14 Oct 2027, Sands Expo (Tech Week co-located show, search) | Register interest | no change | — |
| tw27 | none (page failed: network policy) | 13–14 Oct 2027, Sands Expo (search) | Register interest | no change | Matches events.json. |
| gw27 | none (page failed: network policy) | Not re-searched (govware.sg passes page appeared in results) | — | no change | — |
| sicw27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| switch27 | none (page failed: network policy) | Not re-searched | — | no change | — |
| sff27 | none (page failed: network policy) | Not re-searched | — | no change | events.json says super early-bird until 15 Jan 2027. |
| cai27 | none (page failed: network policy) | Not re-searched | — | no change | — |

No event has `checked` = 2026-12-14. No organiser page was opened.

## Waiting for confirmation list

| Item | Result this run (search only; nothing can be added without WebFetch) |
|---|---|
| AWS Summit Singapore 2027/2028 | AWS page still shows 6 May 2026. No 2027 date. Stays. |
| AWS Public Sector Day 2027 | Not searched separately. Stays. |
| Microsoft AI Tour Singapore 2027 | No 2027 date (the page shows 19 Feb 2025). Stays. |
| Google I/O Extended Singapore 2027 | Not searched separately. Stays. |
| Snowflake / Databricks World Tour SG 2027 | Not searched separately. Stay. |
| National Robotics Competition 2027 / WRO SG 2027 / ROSCon SG 2027 | Not searched separately. Stay. |
| Pro Integration Future Asia + The Security Event Asia 2027 | Aggregators: TSEA 9–11 Nov 2027. PIFA is TBD on showsbee. No organiser source. Stays. |
| Safety & Security Asia 2027 | Aggregators (cantonfair, luminik, clocate): 9–11 Nov 2027, Sands Expo. No organiser source. Stays. |
| Drones & Uncrewed Asia 2027 | Aggregators: 17–18 Mar 2027, Sands Expo (with Geo Connect Asia). No organiser source. Stays. |
| IEEE SPS Summit / ICIP 2027 | Not re-searched. Stays. |
| GITEX AI Asia 2027 | Search summary says the gitexasia.com headline gives 29–30 Apr 2027 at Marina Bay Sands. The organiser page's own conflict (title 26–28 May) could not be checked. Stays. |
| Cisco Connect Singapore 2027 | Cisco's US events listing: 16 Jun 2027, venue "TBD", "Coming soon". The SG page still shows 2026. Stays. |
| 2028 editions | Not re-searched. Stay. |

## New candidates found (not added: organiser pages could not be opened)
- **DEF CON Singapore 2 (2027):** the search snippet of defcon.org/html/defcon-singapore-2/ gives **4–6 Mar 2027 at Marina Bay Sands**. It says registration is open and the CFP closes 31 Dec. Training may be 10–12 Mar 2027 (tentative). Strong fit for cns/csf. Add it once defcon.org can be opened. Note: DEF CON Training is a training course, which is excluded, so add the conference only.

## Searches run (14)
Black Hat Asia registration; SAFMC 2027; GITEX AI Asia 2027; CACES Asia 2027; AWS Summit SG 2027; Cisco Connect SG 2027; Safety & Security Asia 2027; Drones & Uncrewed Asia 2027; Microsoft AI Tour SG 2027; Singapore tech conference 2027; GENAIX 2027 registration; Spark CTF 2027; DEF CON Singapore 2027; Pro Integration / Security Event Asia 2027.
This was not the full 30–60 search run. With fetching blocked, no field could be changed anyway, so the run stopped at a targeted check for items that need a human.

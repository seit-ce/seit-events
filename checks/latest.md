# Verification log – 2026-12-07 (scheduled run, 20:00 SGT)

**This run could not open any web pages.** WebFetch failed with a DNS error (`getaddrinfo ENOTFOUND`) for every host it tried (blackhat.com, safmc.com.sg, nscc.sg, asiaphotonicsexpo.com, ecv-events.com, a-star.edu.sg, asiatechxsg.com, en.wikipedia.org). The cloud environment's network policy blocks these sites. Only web search worked.

So, following CRAWL.md:
- No event's fields were changed on search snippets alone, except where the organiser's own channel clearly contradicted an aggregator date (GITEX AI Asia, below).
- No event was given a new `checked` date this run. The existing `checked` = 2026-12-07 values come from the manual audit earlier today (commits be9acaa, 50a30eb, 48da410), not from this run.
- "URL opened" below is "none (page failed: DNS blocked)" for every event. The "search evidence" column shows what web search returned instead.

Fix: set the environment's network access to Full (or allow-list the event sites) in the claude.ai/code environment settings, then run again.

## Upcoming events

| id | URL(s) opened with WebFetch | Dates seen (search) | Registration seen (search) | Change | Notes |
|---|---|---|---|---|---|
| bh27 | page failed: DNS blocked (blackhat.com/asia/registration.html) | 28 Feb–3 Mar 2027, MBS | Open; Student Pass; Briefings S$2,050 early / S$2,250 regular | no change | Search summary gives the early-rate deadline as **17 Jan**. events.json says 15 Jan. Human to check. |
| safmc27 | page failed: DNS blocked (safmc.com.sg/registration/) | No 2027 dates in search (results show the 2026 edition) | Not seen | no change | — |
| sca27 | page failed: DNS blocked (nscc.sg) | 1–4 Mar 2027 (one NSCC post says 15–19 Mar, probably an error) | Register interest on sc-asia.org; registration not open | no change | — |
| ape27 | page failed: DNS blocked (asiaphotonicsexpo.com) | 3–5 Mar 2027, Sands Expo | Visitor pre-registration on the official site (not confirmed in detail) | no change | — |
| dccool27 | page failed: DNS blocked (ecv-events.com) | 15–16 Mar 2027, Singapore (eco-business) | Not seen | no change | — |
| robosg27 | page failed: DNS blocked (a-star.edu.sg) | Finals at RoboSG! on 20 Mar 2027 | No deadline found | no change | — |
| spark27 | page failed: DNS blocked (sans.org) | 10 Apr 2027 | Interest page | no change | — |
| genaix27 | page failed: DNS blocked (genaixworld.com) | 15–16 Apr 2027 | Listings say pricing not published. events.json says open (US$100 visitor) | no change | Human to check that registration is still open. |
| aicsa27 | page failed: DNS blocked (ti.to) | 16 Apr in person (SJ Campus, 38 Cleantech Loop); remote 20 Apr | Tickets on ti.to | no change | — |
| gx27 | page failed: DNS blocked (gitexasia.com) | **29–30 Apr 2027, Marina Bay Sands** (organiser's newsroom and LinkedIn, plus several listings) | Pre-register only | **Dates and venue changed** from 26–28 May at Singapore EXPO to 29–30 Apr at Sands Expo, MBS. dateStatus set to reported. | This morning's edit used a Showsbee listing whose 26–28 May dates match ATxSG. Human to confirm on gitexasia.com. |
| aisum27 | page failed: DNS blocked (asiatechxsg.com) | 26–28 May 2027 (aggregator); no 2027 AI Summit page on ATxSG | Via ATxSG registration | no change | Still "reported". |
| atx27 | page failed: DNS blocked (asiatechxsg.com/registration/) | 26–28 May 2027, Singapore EXPO Halls 3–5 | Open; Premium S$750 until 14 Feb 2027; ATxEnterprise is 18+ | no change | — |
| sprint27 | page failed: DNS blocked (pheedloop.com) | 8–10 Jun 2027, MBS (Showsbee) | Not seen | no change | — |
| cemat27 | page failed: DNS blocked (cematseasia.com) | Homepage says 20–22 Jul 2027 at MBS. The register-interest page still says 4–6 May at Singapore EXPO. | Register interest | no change | The conflict on the organiser site is already resolved in favour of July. |
| itap27 | page failed: DNS blocked (industrial-transformation.com) | 20–22 Jul 2027, MBS (Hannover Messe news) | Pre-registration | no change | — |
| cts27 | page failed: DNS blocked (conversationaltechsummitasia.com) | No organiser 2027 date found. Aggregators say Dec 2027. | Not seen | no change | **Human to check.** The organiser called 20 Aug "indicative". If it isn't confirmed, remove this event and add it to the waiting list. |
| sai27 | page failed: DNS blocked (superai.com) | 8–9 Sep 2027, MBS (official llms.txt) | Pro US$999 featured on checkout | no change | — |
| dcw27 | page failed: DNS blocked (singaporetechnologyweek.com) | 13–14 Oct 2027, Sands Expo (organiser) | Register interest open | no change | — |
| tw27 | page failed: DNS blocked (singaporetechnologyweek.com) | 13–14 Oct 2027, Sands Expo | Register interest | no change | — |
| gw27 | page failed: DNS blocked (govware.sg) | 25–27 Oct 2027, Sands Expo (post-event report) | Not seen | no change | — |
| sicw27 | page failed: DNS blocked (sicw.gov.sg) | 25–27 Oct 2027 save-the-date | Register interest | no change | — |
| switch27 | page failed: DNS blocked (switchsg.org) | 2–4 Nov 2027, MBS Halls A–C | "Stay tuned" | no change | — |
| sff27 | page failed: DNS blocked (fintechfestival.sg) | Not searched separately | — | no change | — |
| cai27 | page failed: DNS blocked (cai.ieee.org) | 30 Nov–2 Dec 2027, MBS; part of the IEEE SPS Summit (29 Nov–4 Dec) | Not open (save-the-date) | no change | — |
| cisco27 (new) | page failed: DNS blocked (cisco.com) | 16 Jun 2027, MBS, "Coming soon" on Cisco's events page | Not open | **Added** with dateStatus reported | Came off the waiting list. Human to confirm on cisco.com. |

## Waiting for confirmation list

| Item | Result this run |
|---|---|
| AWS Summit Singapore 2027/2028 | No official date (an AWS sponsor listing on ATxSG is not the Summit). Stays on the list. |
| AWS Public Sector Day 2027 | Nothing new. Stays. |
| Microsoft AI Tour Singapore 2027 | Nothing new. Stays. |
| Google I/O Extended Singapore 2027 | Nothing new (2026 was 27 Jun). Stays. |
| Snowflake World Tour SG 2027 | Nothing new. Stays. |
| Databricks Data + AI World Tour SG 2027 | Nothing new. Stays. |
| Cisco Connect Singapore 2027 | 16 Jun 2027 at MBS on Cisco's events page. **Added to events.json** and removed from the list. |
| National Robotics Competition 2027 | Nothing new. Stays. |
| WRO Singapore Nationals 2027 | Nothing new. Stays. |
| ROSCon Singapore 2027 | Nothing new. Stays. |
| Pro Integration Future Asia + The Security Event Asia 2027 | Aggregators list 9–11 Nov 2027; organiser not seen. Stays. |
| Safety & Security Asia 2027 | Aggregators list 9–11 Nov 2027; organiser not seen. Stays (note added). |
| 2028 editions | Only TBD placeholders on aggregators. Stay. |
| New: Drones & Uncrewed Asia 2027 | Aggregators list 17–18 Mar 2027 at Sands Expo; organiser not seen. Added to the list. |
| New: IEEE SPS Summit / ICIP 2027 | SPS news says 29 Nov–4 Dec 2027 in Singapore. Added to the list for review. |

## Searches run (~30)
Black Hat, SAFMC, SCA, APE, RoboSG, Spark CTF, GENAIX, AI Coding Summit, GITEX (×3), ATxSG/AI Summit, SPRINT, CeMAT/ITAP, CACES, SuperAI, Tech Week/DCW, GovWare/SICW, SWITCH, IEEE CAI, AWS Summit, AWS PS Day, Microsoft AI Tour, Snowflake/Databricks, Cisco (×2), Pro Integration/Security Event, NRC/WRO, ROSCon, Google I/O/DevFest, 2028 editions (×2), cybersecurity 2027, AI 2027, cloud/data centre 2027, electronics/semiconductor 2027, student CTF 2027, robotics/drone 2027, Drones & Uncrewed Asia, security/CCTV 2027, big tech 2027.

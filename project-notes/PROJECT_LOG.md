# Project log

Keep this up to date as you go — a few lines per work session is enough. It's much harder to reconstruct at the end.

**Team name: Loki**
**Startup name: Blank Space**
**Live site link: https://loki-hashire.github.io/BlankSpace/**

---

## Work sessions

### Session 1 - Nov 2nd
- goal: start
- key prompts
  - I would like to monetize a web page by adding 20 working Ad slots
  - Create a new page in which a user can add, move, and connect customizable text boxes. Make the new page accesible though a button labeled "create" on the header
  - In the create page, make a menu to swap between different organization tools. Label the existing tool "Bulletin" and make a second tool "Timeline" on which users can add customizable markers on extendable columns.
- everything more of less working as intended
- Timeline alignment bars conflicted with existing infrastructure, moved infrastructure onto the alignment bars
- Committed 3 times; Total Overhaul

### Session 2 - Nov 9
- goal: add drawing space
- key prompts
  - Add a new tool to the create page labeled "Map" with a space for users to draw on
- added eraser tool and second drawing layer tied to timeline alignment bars
- second drawing layer was dysfunctional, was able to properly inform Co-P of the issue after discovering only the top-left corner worked
- Committed 3 times today; Schwarschild Radius

### Session 3 - Nov 16th
- goal: add remaining tool ideas
- key prompts
  - Remove the year selector and year labels
  - On the create page, add a new tool called "Notes". Make it so a user can create, name, and sort text documents. In addition, allow the user to add shortcuts to other text documents they wrote by using _
- added calendar, notes, import/export, night mode, and "Empty Canvas"
- looping year bug, removed year
  Navigation broke after manual alterations, Co-P found the site was searching for old page ID's and updated them
- Comitted 4 times; OV3RWR1TE
- Thanked Co-P

### Session 4 - Nov 27th
- goal: transfer word doc reccords to site
- key prompts:
- added minor fixes
- no bugs
- Commit: DivideZero

## Things that broke (running list)

| Date | What went wrong | What we tried | What finally fixed it |

- | Nov 2 | Timeline alignment bars overlapping with existing events and column menus | Asked Co-P to start timeline with an alignment bar | Asked Co-P to make events an alignment bar exclusive, Co-P created a grid-based space for timeline tool |
- | Nov 2 | Drag and drop organization not working | explained the issue to Co-P and asked for a fix | removed drag and drop |
- | Nov 9 | Second drawing layer not working | Asked Co-P to correct it | Discovered top left corner works, scale isn't 1:1, gave Co-P new information and successfully patched it |
- | Nov 16 | looping year | asked Co-P to remove year | removed year |
- | Nov 16 | map did not save progress | asked Co-P to have map progress saved | saved map progress |
- | Nov 16 | navigation menu not working, only home page | asked Co-P for diagnosis | updated site startup to match manually altered details |

## What a real version would need

- | Monetization via Ad | money | easy; I just need to run the site through Google Ads |
- | Drag and Drop organization | ease of use | veyr hard; prior attempts indicate a minimum of 1 dedicated day of effort |
- | Third sketch layer | overlapping complexity | medium difficulty; would require some messing with the UI |
- | Multi-event days | concurrent events | easy; one or two prompts should suffice |
- | Bulletin improvements | integration, ease of use, additional applications | hard; uncertain how to execute and several parts to consider |
- | Settings page | user personalization | easy; convert existing filler page and carry on |
- | App version | reduce reliance on web browser storage | hard; needs alternate layout, RAM optimization considerations, and continued monetization methods |

*Tables were not working, so I did this instead.*

## Reflection (fill in at the end)

1. What surprised you most about building software with AI?

On occasion, I would suggest something to fix a perceived problem, and Co-P would do something to fix the root cause of the issue. Something it probably did in the name of optimization.

I honestly expected there to be a bloated mess I’d have to trim and optimize to have a high functioning piece of code, but in the brief glimpses of its thought process I managed to catch, Co-P was actively trimming code that wasn’t needed anymore and pre-emptively handling requests I hadn’t explicitly asked yet.

I am not a tech wizard. I can decipher what the electric languages mean, I just can’t speak them.


2. Which parts were easy, and which were hard? Why do you think that is?

AI models are like autistic kids; the clearer your instructions – and the more closely it aligns with their specialties – the better job they do. I knew what I wanted and I let my own autism speak, being clear, direct, and specific.

By clearly defining the specifics of the exact thing I wanted – where I wanted it, how I wanted it, why I wanted it – the AI could easily understand me and get it right the first time around. This helped save a lot of time and minimized the need for troubleshooting.

I still checked the website between each prompted slab of code to make sure everything worked, but even for the few times something did break, I just had to report exactly what was happening and only occasionally needed to offer a potential solution.

As I’m writing this, I have not managed to make drag and drop organization for the Timeline or Notes tools. I put that idea on hold after three unsuccessful debug prompts that couldn’t get past square 1, and I may come back to it at a later date in hopes of implementing it.

Overall, this was almost a trivial experience and I’m already having ideas on how to further improve and interconnect the existing tools.


3. If a competitor had the same AI tool, how long would it take them to copy your site?

With the same AI engine available to build the site, how long it takes for someone else to replicate the site is dependent on how they approach it.

I once heard – in reference to indie games centered around a gimmick – that the best way to make it harder to steal your work is by having the gimmick work in conjunction with another gimmick. I replicated this idea by integrating the tools into each other, building the site one connection at a time so that changing one thing influences everything tied to it. My primary defence is complexity.

Because of that, if someone were to try and do everything all at once, it would almost certainly be a bug-ridden mess that doesn’t hold up against what I’ve orchestrated. I could imagine this taking at least a week, possibly several if everything’s gridlocked enough.

However, if someone were more patient and started with the basics before bringing it all together, this would still take a few days to mimic. Which I would argue is enough to deter a lot of normies from trying, especially since a singular ad for all that functionality is hardly a harrowing price to pay.

I built Blank Space with the intention of using it myself.
It will be the finest piece of sugar honey iced tea I can possibly conjure.

This project activated my neurodivergent side, thank you.

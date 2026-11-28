# Ko-fi API integration and MCP server: connect Ko-fi to ChatGPT, Claude and any AI agent

**Ko-fi API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Ko-fi account.** Ko-fi has no official MCP server and no ChatGPT or Claude app, and no API for reading supporters, orders or posts; it has a webhook for payments and a Zapier app (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Ko-fi account to any AI agent, so you ask in plain words and the AI helps you find orders and commissions waiting too long, prepare fees for your accountant, thank new supporters, read members by tier and check scheduled shop items.

## What you can ask

> List shop items scheduled to go live this week, which ones are not public and publish the ones that did not appear. Save after my OK.

> List shop orders and commissions that are not fulfilled with the supporter and days waiting, so I do not get a dispute.

> For each shop order this month without an invoice, prepare an invoice text with the item, amount and date. Send nothing.

> List this month's Ko-fi fees per payment with date and amount in a table I can give my accountant.

> List supporters who joined or tipped this week and draft a personal thank-you message to each. Send after my OK.

## What creators who earn on Ko-fi: artists, writers, game developers and streamers ask their AI to do in Ko-fi

From creators who earn on Ko-fi: artists, writers, game developers and streamers' posts on Reddit, forums, review sites and the Ko-fi help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Schedule shop items and check they went live | "List shop items scheduled to go live this week, which ones are not public and publish the ones that did not appear. Save after my OK." | When you ask |
| Fulfil orders and commissions on time | "List shop orders and commissions that are not fulfilled with the supporter and days waiting, so I do not get a dispute." | Daily |
| Invoices for buyers | "For each shop order this month without an invoice, prepare an invoice text with the item, amount and date. Send nothing." | When you ask |
| Fees for tax and VAT records | "List this month's Ko-fi fees per payment with date and amount in a table I can give my accountant." | Your own endpoint, called from a sheet or n8n |
| Thank new supporters | "List supporters who joined or tipped this week and draft a personal thank-you message to each. Send after my OK." | Weekly |
| Schedule a post or premium extra | "Prepare the post for next week with the extra file attached and set it to publish on the date I give." | When you ask |
| Membership tiers and who pays what | "List my members by tier with their start date and the total monthly income from memberships." | When you ask |
| Goal progress and supporter list for my site | "Show my current Goal progress and the list of supporters who agreed to be shown, so I can put them on my site." | When you ask |
| Back up posts and content | "Export my posts and shop item descriptions to a document I can keep." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Ko-fi API

Ko-fi has no API for reading supporters, orders or posts we could find; its help center describes a webhook that sends payment events to a URL you set (checked 27 Nov 2026). With Cotlet.dev you build your own Ko-fi API: show your AI agent a job once in your signed-in Ko-fi account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/kofi

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unfulfilled-orders`: Shop orders and commissions not yet fulfilled, with the days waiting
- `monthly-fees`: Payments and Ko-fi fees per payment for a month
- `supporters-by-tier`: Members by tier with the start date and the monthly income
- `thank-you-messages`: Send a thank-you message to a new supporter after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unfulfilled-orders`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Ko-fi tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"kofi":{"command":"uvx","args":["kofi-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t kofi-mcp .
docker run -i --rm -e COTLET_API_KEY kofi-mcp
```

Tools: `kofi_guide`, `kofi_status`, `kofi_open`, `kofi_read`, `kofi_click`, `kofi_type`, `kofi_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install kofi-mcp        # or run it once: uvx kofi-mcp connect
kofi-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 kofi_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 kofi_agent.py status    # is Ko-fi ready in your Cotlet.dev account
python3 kofi_agent.py guide     # Ko-fi screens and sign-in link
python3 kofi_agent.py read      # open Ko-fi, read the page, close the browser
python3 kofi_agent.py tools     # list Cotlet.dev tools
python3 kofi_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Ko-fi

These are real jobs Ko-fi users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Ko-fi account.

### Shop and orders

#### Can ChatGPT or Claude help me schedule shop items in Ko-fi and check they went live?

Yes. With Cotlet, your agent opens the Shop items in your signed-in Ko-fi account, lists the ones scheduled to go live this week and which are not public, and publishes the ones that did not appear. Nothing changes until you say yes.

Ask your agent: "List my Ko-fi shop items scheduled to go live this week, show which are not public and publish the ones that did not appear. Ask me first."

#### Can ChatGPT or Claude help me fulfil Ko-fi orders and commissions on time?

Yes. With Cotlet, your agent reads the Orders and Commissions in your Ko-fi account and lists everything not fulfilled yet, with the supporter, the item and the days waiting, oldest first. It only reads, so nothing changes in Ko-fi.

Ask your agent: "List my Ko-fi shop orders and commissions that are not fulfilled, with the supporter, the item and the days waiting, oldest first."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to post the list to Slack.

#### Can ChatGPT or Claude help me with invoices for buyers in Ko-fi?

Partly. With Cotlet, your agent reads this month's shop orders in your Ko-fi account and prepares an invoice text for each with the item, amount and date. It is a draft you send or file yourself, and Cotlet sends nothing.

Ask your agent: "For each Ko-fi shop order this month without an invoice, prepare an invoice text with the item, amount and date. Send nothing."

### Fees and income

#### Can ChatGPT or Claude help me with Ko-fi fees for tax and VAT records?

Yes. With Cotlet, your agent reads the payments in your Ko-fi account and lists this month's fees per payment with the date and the amount in a table you can give your accountant. It is a copy you keep, and nothing changes in Ko-fi.

Ask your agent: "List this month's Ko-fi fees per payment with date and amount in a table I can give my accountant."

As an API endpoint: Yes. Save the fee table as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to fill a Google Sheet.

#### Can ChatGPT or Claude help me see Ko-fi membership tiers and who pays what?

Yes. With Cotlet, your agent reads the Memberships in your Ko-fi account and lists your members by tier with their start date, plus the total monthly income from memberships. It only reads.

Ask your agent: "List my Ko-fi members by tier with their start date and the total monthly income from memberships."

As an API endpoint: Yes. Save the members list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to email it to you.

### Supporters and goals

#### Can ChatGPT or Claude help me thank new supporters in Ko-fi?

Yes. Ko-fi lets you message a supporter from My Supporters. With Cotlet, your agent lists who joined or tipped this week and drafts a personal thank-you for each one. Nothing is sent until you say yes.

Ask your agent: "List Ko-fi supporters who joined or tipped this week and draft a personal thank-you message to each. Send after my OK."

As an API endpoint: Yes. Save the new-supporter list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get the names and drafts by email.

#### Can ChatGPT or Claude help me get my Ko-fi goal progress and supporter list for my website?

Yes. With Cotlet, your agent reads your Ko-fi Goal progress and the list of supporters who agreed to be shown, and gives you both ready to paste on your site. It only reads.

Ask your agent: "Show my current Ko-fi Goal progress and the list of supporters who agreed to be shown, so I can put them on my site."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that returns goal progress and supporter names as JSON, and call it from a script on your site or from n8n or Make.

### Posts and backups

#### Can ChatGPT or Claude help me schedule a post or premium extra in Ko-fi?

Yes. With Cotlet, your agent opens New post in your Ko-fi account, fills in next week's post, attaches the extra file and sets the publish date you give. Nothing is saved or published until you say yes.

Ask your agent: "Prepare my Ko-fi post for next week with the extra file attached and set it to publish on the date I give. Show me before saving."

#### Can ChatGPT or Claude help me back up my posts and shop content in Ko-fi?

Yes. Ko-fi's help centre shows no export of posts or shop items. With Cotlet, your agent reads your posts and shop item descriptions in your signed-in account and saves them to one document you keep. It only reads.

Ask your agent: "Export my Ko-fi posts and shop item descriptions to one document I can keep."

## Questions from Ko-fi users

**Does Ko-fi have an API?**

Ko-fi has no API for reading supporters, orders or posts we could find; its help center describes a webhook that sends payment events to a URL you set (checked 27 Nov 2026). With Cotlet.dev you build your own Ko-fi API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/kofi

**How do I connect Ko-fi to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Ko-fi once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Ko-fi API key.

**Is there a way to use Claude with Ko-fi?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Ko-fi account.

**Is there a Ko-fi MCP server?**

Ko-fi has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Ko-fi account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Ko-fi have an API or MCP server I can use for my creator page?**

Ko-fi has no official MCP server. It has a webhook that sends payment events to a URL you set and a Zapier app, but no API to read supporters, orders or posts (checked 27 Nov 2026). Cotlet.dev works in your Ko-fi account in a browser, with no key.

**Can ChatGPT or Claude read my Ko-fi orders and supporters?**

Yes, through your own browser session in Ko-fi. It reads Orders, Commissions, Payments and My Supporters. Messages and changes wait for your approval.

## Find it on

- [Ko-fi on Cotlet.dev](https://cotlet.dev/integrations/mcp/kofi?utm_source=github&utm_medium=readme&utm_campaign=kofi&utm_content=find)
- [PyPI package kofi-mcp](https://pypi.org/project/kofi-mcp/)
- [Odel](https://odel.app/modules/cotlet/kofi)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/kofi/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/kofi?utm_source=github&utm_medium=readme&utm_campaign=kofi

Start free: https://cotlet.dev/signup?app=kofi&utm_source=github&utm_medium=readme&utm_campaign=kofi

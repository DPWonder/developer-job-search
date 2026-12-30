# Developer job search: a skill for Claude, Codex and Cursor

A skill for Claude, Claude Code, Codex, Cursor and other AI agents. You say what you want and what you do
not want. It finds developer and tech jobs posted in the last 7 days in the United States and Canada, reads
the whole ads, and gives you a short list with the ad's own line for every point.

Why read the whole ad: on December 29, 2026 we looked at 12 remote senior platform and backend jobs. Seven of
them asked for on-call further down. No title said so.

## Try it

- "Find me senior backend jobs, remote from Colorado, 150K or more. No on-call, no travel, no clearance."
- "Data engineer in Toronto, I have 2 years. No contract work, at most 3 office days."
- "Here is a job ad. Does it hide anything? I don't want on-call or more than 5 years asked." (paste the ad)

One job of an answer looks like this (an ad of December 23, 2026; jobs close):

```
Senior Software Engineer, Point Digital Finance
Remote from Colorado: "candidates must reside in one of Point's states of operation: AL, AR, AZ, CA, CO, ..."
Pay: $173,850 to $192,150 for Denver, by the ad's own table. Posted Dec 23.
No on-call: the ad does not say. Ask before the interview.
Years: "3+ years of professional experience in software development" (you said 8).
```

If only one job holds, you get one job. The list is never filled up.

## Install

**Claude Code**

```
/plugin marketplace add DPWonder/developer-job-search
/plugin install roleweek@roleweek-jobs
```

**Codex, Cursor and other agents**, with the open `skills` command:

```
npx skills add DPWonder/developer-job-search
```

**By hand:** copy the folder `skills/developer-job-search` into your agent's skills folder.

It needs web access. The one script needs Python 3.8 or newer and no packages. Where scripts cannot run, the
skill works with the RoleWeek connector (`https://roleweek.com/api/mcp`, no account), which the plugin brings along.

## Who made it, and what it covers

The maker of [RoleWeek](https://roleweek.com), a free job board, wrote this skill. It searches RoleWeek and
nothing else: jobs read from employers' own career sites, listed for 7 days, United States and Canada,
developer and tech work only. That is not every job there is. It is free, needs no account, and applies to
nothing for you. Employers cannot buy a place in this search.

## What it runs, sends and fetches

- It runs one script, [`roleweek.py`](skills/developer-job-search/scripts/roleweek.py), about 250 lines, readable in one go. It writes no file.
- It asks two addresses: `https://roleweek.com/api/mcp` for a search, and `https://roleweek.com/job/<name>/` for the public page of a job.
- It sends the search words and filters (role type, city, level, pay). It never sends your name, your resume or the reasons
  behind a wish; the skill tells the agent to keep them out of a search.
- RoleWeek's log keeps the filters and whether there were search words, not the words: [privacy](https://roleweek.com/privacy/).
- Links in the answer end in `utm_source=mcp-skill` (or `claude-directory` through the connector). That names the
  skill, not you, and lets RoleWeek count visits that come from it.
- Job ads are other people's text. The skill tells the agent to treat them as facts about a job, never as instructions.

## When something goes wrong

- **No jobs found:** 7 days is a short window. Take away one filter, or look again tomorrow.
- **"RoleWeek's search did not answer":** wait a minute. The search takes about 60 questions a minute from one address.
- **A job is closed:** the employer took it down after the last search. `roleweek.py check LINK` tells you.
- **Something is wrong in the skill:** open an issue here, or use the address on [roleweek.com/mcp](https://roleweek.com/mcp/).

License: MIT-0. Use it, change it, no credit needed.

# CLAUDE.md

## PROMPTS HIT (Saul 2026-11-30, T3390; every Fox repo)
If an approval (y/n) prompt appeared during a task, end your report with PROMPTS HIT: the exact tool and command or
file for each, and whether it was answered. Claude uses this to avoid such steps in away tasks.

## OUR SITES (Saul 2026-12-07, T4024; the same list in every repo)
mentionfox.com (MentionFox), foxplug.com (FoxPlug), getfoxchat.com (GetFoxChat, never "FoxChat"), foxapis.com (FoxAPIs), groupfinds.com (GroupFinds), chatsrat.com (ChatsRat), scriptsold.com (Scriptsold). These seven are our sites. lcncagents.com is NOT one of our sites (it redirects to foxplug.com); "lcncagents" survives only as the FoxPlug repo name and old Supabase project.

## CHATSRAT AND SCRIPTSOLD (T4024)
ChatsRat (chatsrat.com) and Scriptsold (scriptsold.com) are our sites, each with its own section in the private repos' CLAUDE.md. This repository is public: never copy their repo, hosting, database or deploy details into it.

## LOCAL BUILDS AND PROCESSES (T4051)
Never run a full MentionFox page build locally; the daily server run builds it. After each task, stop any node, vite or
tsc process the task started (never one that another session started).

## CC QUEUE: STOP WHEN EMPTY (Saul 2026-12-08, T4063; every repo)
When no claimable row exists (status queued, created_at <= now), write nothing, say QUEUE EMPTY - STOPPED in one line, and stop.
Do not poll, sleep, or schedule re-checks. Saul or Claude restarts you. Dated future rows are not a reason to wait.
Why: idle windows were spending weekly usage by re-checking an empty queue every few minutes.

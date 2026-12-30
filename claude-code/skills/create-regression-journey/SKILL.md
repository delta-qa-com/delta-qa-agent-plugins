---
name: create-regression-journey
description: Create, fix, validate or verify a Delta-QA regression journey on a website or web app through the Delta-QA MCP server. Use when the user asks for a regression test, a visual check of a page or a flow (sign-up, login, checkout), to check what changed after a deployment, or shares a link from the Delta-QA app.
---

# Create a regression journey with Delta-QA

Delta-QA replays a journey in its own browser, on the real site, photographs each step, and
compares the photos with the reference at every verification. The same difference always gets
the same verdict. Web only: websites and web apps, not native mobile apps.

## Create and validate a journey

1. `list_workspaces`: pick the workspace. If there are several, ask the user which one.
2. `create_scenario`: a name people understand ("Sign up from the home page") and the absolute
   start URL. Step 1 opens that URL and is added by Delta-QA.
3. `set_scenario_steps`: the user's gestures in order, each on a CSS selector, with the visible
   text of the element when it has one. Your steps are numbered from 2.
   - Mark passwords, card numbers and other secrets `"sensitive": true`.
   - Prefer stable selectors (`#email`, `[name=email]`, `button[type=submit]`) over long paths.
4. `capture_scenario`, then `get_capture_result` until the capture is finished.
   - FAILED: the result names the step that did not replay ("Action #3 …"). Read it with
     `get_scenario`, fix that step with `set_scenario_steps`, and capture again.
   - COMPLETED: show the user what was captured.
5. `activate_scenario` on the COMPLETED capture, once the user agrees: it becomes the reference.

Never call a journey validated before `activate_scenario` succeeded on a COMPLETED capture.

## Verify after a release

`verify_scenario`, then `get_verification_result` until `finished` is true. Report the
differences step by step, and give the link to the report so the user can review the photos.

## Links from the Delta-QA app

A link such as `…/w/<workspaceId>/scenarios/<id>` or `…/w/<workspaceId>/comparisons/<id>`:
call `open_link`, which says what it shows and which tool to call next.

## Limits

When a tool answers that a limit of the plan is reached, tell the user what the answer says and
stop. Do not retry.

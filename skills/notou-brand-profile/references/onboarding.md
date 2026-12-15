# Add a brand and set it up

Setup takes a new brand from its website to its first monitoring run. Each step is Notou AI data only. A person confirms the profile, the competitors and the prompts: show each draft and wait for a yes.

## Contents

- Before you add
- Add the brand
- Research
- Confirm the profile
- Confirm competitors
- Confirm prompts
- Finish

## Before you add

1. `get_add_brand_offer`: the plan's brand count and whether this member may add a brand. When `canAdd` is `false`, the member asks an admin in the app.
2. `check_brand_website` with the domain: it normalizes the address and reads the homepage's title and name. It creates nothing. Show the result.

## Add the brand

- With a website: say that the brand uses one of the plan's brands, then `create_brand` (core) with an `idempotencyKey`. The same domain again returns the same brand. `capacity_reached` means the plan has no room: nothing was added.
- Without a website (a person, a local business): `create_brand_without_website`. Visibility works; analytics needs a domain later (`attach_brand_domain`).

## Research

`create_brand` starts the research. `start_onboarding_research` (core) resumes it; it uses no AI credits. Poll `get_onboarding_research` (core) until `done` is `true`; a stage takes up to 2 minutes. `get_onboarding_state` says the setup step.

## Confirm the profile

- `get_onboarding_business_profile_draft`: the drafted name, description, category, customers and terms.
- Show it. With the person's changes, `confirm_onboarding_business_profile`. The confirmed name becomes the brand's name.
- For a brand without a website, `create_onboarding_business_profile` with `profile.companyName` and `profile.description` from the person.

## Confirm competitors

- `list_onboarding_competitor_candidates`: each suggestion with its reason.
- `confirm_onboarding_competitors` with the whole selection and any `manualCompetitors`. A competitor left out stops being tracked. The plan's competitors per brand apply.

## Confirm prompts

- `list_onboarding_prompt_drafts`: the starter prompts and the tracked prompts the plan has left.
- `update_onboarding_prompt_draft` to change one; `dismiss_onboarding_prompt_drafts` to remove named drafts, after a yes for each.
- `confirm_onboarding_prompt_drafts`: each confirmed draft becomes a tracked prompt that runs every day and counts against the plan's tracked prompts. Say how many first.
- When the research drafted no prompt, `continue_onboarding_without_prompts`.

## Finish

`complete_onboarding` starts the first monitoring run now, within the plan. It can also name the workspace after the brand, which can change the workspace's slug and so the MCP URL: say so before you call it. Then set up tracking with `notou-install-tracking`.

To go back a step, `transition_onboarding_state` with `allowBackEdit: true`.

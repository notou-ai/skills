# Operations of notou-brand-profile

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id. An agent without a write scope can ask a person to change the brand context with the hand-written `propose_brand_context_change`.

## Contents

- Profile
- Profile review
- Brand context
- New brand and setup
- Person only

## Profile

| Operation             | MCP tool                           | CLI                                       | Class                    |
| --------------------- | ---------------------------------- | ----------------------------------------- | ------------------------ |
| `getBrandProfile`     | `get_brand_profile` (core)         | `notou brand profile get`                 | read                     |
| `updateBrandProfile`  | `update_brand_profile` (core)      | `notou brand profile update`              | write: data              |
| `replaceBrandTerms`   | `replace_brand_terms` (`brands`)   | `notou brand profile replace-brand-terms` | write: data              |
| `attachBrandDomain`   | `attach_brand_domain` (`brands`)   | `notou brand profile attach-domain`       | write: data              |
| `createOwnedSource`   | `create_owned_source` (`brands`)   | `notou owned sources create`              | write: data              |
| `deleteOwnedSource`   | `delete_owned_source` (`brands`)   | `notou owned sources delete`              | write: data, destructive |
| `updateBrandSettings` | `update_brand_settings` (`brands`) | `notou brand settings update`             | write: data              |

## Profile review

| Operation                 | MCP tool                                | CLI                                 | Class         |
| ------------------------- | --------------------------------------- | ----------------------------------- | ------------- |
| `startBrandProfileReview` | `start_brand_profile_review` (`brands`) | `notou brand profile reviews start` | write: capped |
| `getBrandProfileReview`   | `get_brand_profile_review` (`brands`)   | `notou brand profile reviews get`   | read          |

## Brand context

| Operation                 | MCP tool                                | CLI                            | Class       |
| ------------------------- | --------------------------------------- | ------------------------------ | ----------- |
| `getBrandContext`         | `get_brand_context` (core)              | `notou brand context get`      | read        |
| `saveBrandContext`        | `save_brand_context` (core)             | `notou brand context save`     | write: data |
| `reviewBrandContext`      | `review_brand_context` (`brands`)       | `notou brand context review`   | write: data |
| `seedBrandContext`        | `seed_brand_context` (`brands`)         | `notou brand context seed`     | write: data |
| `getBrandContextActivity` | `get_brand_context_activity` (`brands`) | `notou brand context activity` | read        |

## New brand and setup

| Operation                            | MCP tool                                           | CLI                                         | Class                    |
| ------------------------------------ | -------------------------------------------------- | ------------------------------------------- | ------------------------ |
| `getAddBrandOffer`                   | `get_add_brand_offer` (`workspace`)                | `notou member-requests add-brand-offer`     | read                     |
| `checkBrandWebsite`                  | `check_brand_website` (`brands`)                   | `notou brands check-website`                | write: data              |
| `createBrand`                        | `create_brand` (core)                              | `notou brands create`                       | write: capped            |
| `createBrandWithoutWebsite`          | `create_brand_without_website` (`brands`)          | `notou brands create-without-website`       | write: data              |
| `getOnboardingState`                 | `get_onboarding_state` (`brands`)                  | `notou onboarding get`                      | read                     |
| `transitionOnboardingState`          | `transition_onboarding_state` (`brands`)           | `notou onboarding transition`               | write: data              |
| `startOnboardingResearch`            | `start_onboarding_research` (core)                 | `notou onboarding research start`           | write: capped            |
| `getOnboardingResearch`              | `get_onboarding_research` (core)                   | `notou onboarding research get`             | read                     |
| `getOnboardingBusinessProfileDraft`  | `get_onboarding_business_profile_draft` (`brands`) | `notou onboarding business profile get`     | read                     |
| `confirmOnboardingBusinessProfile`   | `confirm_onboarding_business_profile` (`brands`)   | `notou onboarding business profile confirm` | write: data              |
| `createOnboardingBusinessProfile`    | `create_onboarding_business_profile` (`brands`)    | `notou onboarding business profile create`  | write: data              |
| `listOnboardingCompetitorCandidates` | `list_onboarding_competitor_candidates` (`brands`) | `notou onboarding competitors list`         | read                     |
| `confirmOnboardingCompetitors`       | `confirm_onboarding_competitors` (`brands`)        | `notou onboarding competitors confirm`      | write: data              |
| `listOnboardingPromptDrafts`         | `list_onboarding_prompt_drafts` (`brands`)         | `notou onboarding prompts list`             | read                     |
| `updateOnboardingPromptDraft`        | `update_onboarding_prompt_draft` (`brands`)        | `notou onboarding prompts update`           | write: data              |
| `confirmOnboardingPromptDrafts`      | `confirm_onboarding_prompt_drafts` (`brands`)      | `notou onboarding prompts confirm`          | write: data              |
| `dismissOnboardingPromptDrafts`      | `dismiss_onboarding_prompt_drafts` (`brands`)      | `notou onboarding prompts dismiss`          | write: data, destructive |
| `continueOnboardingWithoutPrompts`   | `continue_onboarding_without_prompts` (`brands`)   | `notou onboarding research continue`        | write: data              |
| `completeOnboarding`                 | `complete_onboarding` (`brands`)                   | `notou onboarding complete`                 | write: data              |

## Person only

A key or a token gets `human_approval_required` with a link. Give the link to the person.

| Operation                 | MCP tool           | CLI                                 | Class       |
| ------------------------- | ------------------ | ----------------------------------- | ----------- |
| `applyBrandProfileReview` | none (person only) | `notou brand profile reviews apply` | person only |

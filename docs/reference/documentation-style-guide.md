# Documentation style guide

Use these rules for maintained prose, including repository files, instructions,
comments and text that generates documentation. They adapt the
[OpenRAE writing rules](https://github.com/OpenRAE/sdl/blob/ca2efb5289b28d09f006825f941e9a435f9cb03f/docs/explain/reference/documentation-style-guide.md)
to RAEShield.

## Choose one purpose

Use [Diátaxis](https://diataxis.fr/compass/) to match the page to the reader's need.

| Need | Form | Include |
| --- | --- | --- |
| Learn a skill | Tutorial | A safe exercise with a visible result |
| Complete a task | How-to guide | Prerequisites, steps, checks and recovery |
| Look up a fact | Reference | Exact terms, values, limits and errors |
| Understand a decision | Explanation | Reasons, alternatives and consequences |

Start with the task or main claim. Keep setup and detail on the page that
needs them. Use descriptive links on index pages. Keep existing addresses
and heading links stable. Test redirects when published pages move.

Follow the order used in [Stripe's documentation](https://docs.stripe.com/).
State the result, list prerequisites and give the steps. Explain each
placeholder at first use. Put the command, expected result and limits
together. End with the next task when one exists.

## Preserve meaning

- Use short sentences, active voice and one term per concept.
- Define unfamiliar terms at first use. Use sentence case for headings.
- Keep one topic per paragraph and at most six sentences per paragraph.
- Limit descriptions to 25 words per sentence. Aim for grade 9 or below.
- State conditions before the action. Give one instruction per sentence.
  Use the imperative and at most 20 words per instruction.
- Preserve units, quantities, conditions and the force of each obligation.
  Use [ASD-STE100](https://www.asd-ste100.org/) for definitive language rules.
- Preserve code, quotes, legal notices and historical records. Edit generated
  prose at its source.

## Support each claim

Use present tense for verified behavior. Check commands against the target
revision. Cite the source, test or specification that supports a claim.
Cite primary sources for external facts and borrowed terms. Label secondary
sources when no primary source exists.

Separate a user need from a design choice and a verified capability.
Use mandatory language only in rules, contracts and requirements.
Label examples of proposed behavior. State limits and uncertainty beside
the claim. Report conflicts between a specification and observed behavior.

Omit promotion, praise, predictions, schedules and unsupported claims.
Use a table only when it helps readers compare entries.

## Review the result

Run the [writing checks](https://github.com/OpenRAE/raeshield/blob/main/CONTRIBUTING.md#write-and-check-documentation)
on the changed paths. Review each finding in context. A clean report
cannot establish accuracy or full compliance with ASD-STE100.
Document any narrow exception and its reason in the pull request.

Check the rendered headings, links, examples and image descriptions.
Test keyboard navigation after navigation changes. Do not rely on color alone.
Record the source revision, checks, results and remaining limits in the
pull request.

[Documentation](../index.md)

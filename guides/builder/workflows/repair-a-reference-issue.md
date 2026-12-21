# Find and repair a page reference

When a page flow points to a missing destination, use Service issues to find the caller and repair the navigation.

## Before you start

- You need permission to edit the page and its client flow.
- Open the service in Designer and select the app containing the page and flow you can edit.

## Steps

1. Open Service issues and expand the finding under Missing reference.

   **You should see** The entry shows the missing page route and how many uses it has.

   ![Service issues showing an expanded Missing reference group and the Where Used control](images/repair-a-reference-issue-step-1-dd71fb5224ef.png)

2. Choose Where Used, then choose Open caller beside the affected Navigate step.

   **You should see** Designer opens the exact caller and selects the step to repair.

   ![Where Used showing one direct Navigate caller and its Open caller button](images/repair-a-reference-issue-step-2-e7e352cef328.png)

3. Replace the missing destination with the saved page route and choose Save flow.

   **Example input** If the Navigate step takes a pageName literal, use the published slug from the destination Preview address, such as request-details.

   **You should see** The flow shows the new destination.

4. Reopen Service issues and verify that the finding cleared. Then open Preview and use the control that runs the flow.

   **You should see** The action opens the intended page.

## Expected result

The original caller now references the saved destination, the missing-reference finding clears, and the Preview action opens the intended page.

## Troubleshooting

- **The finding is still listed after saving.** Use Where Used again to check for another caller or a second missing destination.
- **A deletion review becomes stale.** Refresh it and review the current uses before making a decision.

## Next steps

- [Configure a page flow](configure-a-page-flow.md)
- [Open a page in Preview](../pages/open-page-preview.md)
- [Browse guides](README.md)

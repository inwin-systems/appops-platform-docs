# Set a breakpoint override for an element variant

Adjust a style for one screen width in an editable app theme. Compare the result at another width and reset the override when you no longer need it.

## Before you start

- You need permission to edit the app theme and an existing element variant.
- In Designer, open Themes and select the current app theme. Open Element Variants and select your variant under its element type.

## Steps

1. Choose Desktop and note the current value of the style you want to change.

   **You should see** You have the base value for comparison.

2. Select Tablet. In Styles, change the value and leave the field to save it.

   **Example input** Set Font Size to 20 px.

   **You should see** The Tablet Styles panel shows the new value.

   ![Tablet selected with Font Size set to 20 px and Reset breakpoint overrides visible](images/set-a-variant-breakpoint-override-step-2-9a40fe6e0bfe.png)

3. Check the original value on Desktop. Refresh Designer, reopen the variant and select Tablet.

   **You should see** Desktop keeps its original value and Tablet shows the saved override.

4. To remove the Tablet changes, select Reset breakpoint overrides. Reopen Tablet and check the inherited value.

   **You should see** Tablet uses the inherited style again.

   ![Tablet selected after reset, showing the inherited 19 px font size](images/set-a-variant-breakpoint-override-step-4-94fe2a63201c.png)

## Expected result

The selected breakpoint has its own style while the override is active. Reset restores its inherited values.

## Troubleshooting

- **You cannot edit the theme.** Return to Themes and open the current app theme. Platform themes are read only.
- **Reset breakpoint overrides is unavailable.** Check the selected breakpoint. The control is available when that breakpoint has saved overrides.

## Next steps

- [Edit and reset an app theme variable](edit-app-theme-variables.md)
- [Check a page layout at different widths](../pages/check-layout-at-different-widths.md)
- [Browse guides](README.md)

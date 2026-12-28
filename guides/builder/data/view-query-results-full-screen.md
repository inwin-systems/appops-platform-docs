# View saved query results full screen

Expand the latest result when you need more space to compare the rows and columns of an entity query.

## Before you start

- Use an account that can open the service in Designer and run its saved queries.
- Open the service in Designer, select Entities, choose Queries and open a saved Visual query.

## Steps

1. Run the query once and note its title, column headings and returned row count.

   **Example input** Use a saved request query that returns quantity and title, such as two rows with quantities 2 and 5.

2. In Query Results, select Expand. The control may be labeled Open full-screen query results.

   **You should see** The expanded panel shows the same title, columns, count and rows.

   ![The expanded Query Results panel shows quantity and title columns and the Collapse control](images/view-query-results-full-screen-step-2-6a6c32459a2d.png)

3. Compare the returned values in the grid.

   **You should see** Selecting a cell keeps the results panel open.

4. Select Collapse or press Escape to return to the query editor.

   **You should see** The selected query and its existing result are still visible.

## Expected result

You can inspect the last result in a larger panel and return to the same query.

## Troubleshooting

- **The result is empty.** Return to the query, check the selected fields and filter values, then run it again.
- **You cannot find Expand.** Run the saved query and look in the Query Results header after the grid loads.

## Next steps

- [Save changes to entity records](save-entity-records.md)
- [Inspect owned data in DB Store](inspect-owned-data-in-db-store.md)
- [Browse guides](README.md)

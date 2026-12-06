# inventory_report

Aggregate a list of records into a grouped report.

The program stores each record in a class, groups records by category in
maps, and prints the totals.

The map groups records by category. The separate `order` list keeps categories
in the order they first appear. The report iterates that list so the output
stays in the same order.

> Sorting the category names is the obvious alternative, and `algorithm.sort`
> on a `list<string>` does work. First-seen order is chosen deliberately: it
> reports categories in the order the source data introduces them, which is
> usually what someone reading that data expects, and it needs no second pass.

```bash
mux run main.mux
```

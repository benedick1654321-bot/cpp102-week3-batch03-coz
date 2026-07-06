flowchart TD
    A([Online Shopping Cart Total]) --> B[Items]
    B --> C[/item1 = 100/] --> D[/item1 + item2 + item3/]
    B --> E[/item2 = 200/] --> D[/item1 + item2 + item3/]
    B --> F[/item3 = 80/] --> D[/item1 + item2 + item3/]
    D --> G[/Total Cost = 380/]
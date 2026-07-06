flowchart TD
    A([Elevation Reading Classification]) --> B[Expenses]
    B --> C[/fare = 200/] --> D[/fare + toll fee + fuel/]
    B --> E[/toll fee = 50/] --> D[/fare + toll fee + fuel/]
    B --> F[/fuel = 1000/] --> D[/fare + toll fee + fuel/]
    D --> G[/Total Cost = 1250/]
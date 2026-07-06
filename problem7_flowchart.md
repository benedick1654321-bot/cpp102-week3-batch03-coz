flowchart TD
    A([Semester Standing Computation]) --> B[Grades]
    B --> C[/Quiz = 10/10/] --> D[/Multiply by percentage 25%/] --> I[/Multiplied = 2.5/] --> L[/then add Quiz + Examination + Project/]
    B --> E[/Examination = 50/50/] --> F[/Multiply by percentage 45%/] --> J[/Multiplied = 22.5/] --> L[/then add Quiz + Examination + Project/]
    B --> G[/Project = 70/70/] --> H[/Multiply by percentage 30%/] --> K[/Multiplied = 21/] --> L[/then add Quiz + Examination + Project/]
    L --> M[/Total Grades = 46/]
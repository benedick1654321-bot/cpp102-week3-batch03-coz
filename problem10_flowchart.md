flowchart TD
    A([Bus Seat Number Check]) --> B[Seats]
    B --> C[/seat1 = 1/] --> D[/Odd/] --> I[/Divisible by 2 is "Even"/] 
    B --> E[/seat2 = 2/] --> F[/Even/] --> I[/Divisible by 2 is "Even"/]
    B --> G[/seat3 = 3/] --> H[/Odd/] --> I[/Divisible by 2 is "Even"/]
    I --> J[/Divisible by 2 is "Even"/] --> K[/Not Divisible by 2 is "Odd"/]
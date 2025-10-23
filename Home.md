<img src="https://github.com/melosso/trignis/raw/main/.github/images/screenshot.png?raw=true" alt="Screenshot" width="600" />

1. [What Is Trignis?](https://github.com/melosso/trignis/wiki/Home/_edit#what-is-trignis)
2. [What Is Trignis For?](https://github.com/melosso/trignis/wiki/Home/_edit#what-is-trignis-for)
3. [What Problem Does Trignis Solve?](https://github.com/melosso/trignis/wiki/Home/_edit#what-problem-does-trignis-solve) 
4. [What Design Principles Underlie Trignis?](https://github.com/melosso/trignis/wiki/Home/_edit#what-design-principles-underlie-trignis)
5. [How Does Trignis Accomplish Its Goals?](https://github.com/melosso/trignis/wiki/Home/_edit#how-does-trignis-accomplish-its-goals)

---

### What Is Trignis?

Trignis is a high-performance change tracking service for SQL Server databases. It monitors database changes in real-time, processes them efficiently, and exports data to either files or external APIs. This can be useful for data synchronization, audit trails, ETL processes, and integration scenarios where you need to track and propagate database changes reliably.

### What Is Trignis For?

Trignis helps you keep your data in sync across systems without the complexity. Whether you're building real-time dashboards, maintaining audit logs, feeding data warehouses, or integrating with third-party platforms, Trignis captures every database change and delivers it where you need it—automatically and reliably.

### What Problem Does Trignis Solve?

Tracking database changes shouldn't slow down your application or require custom code that's hard to maintain. Trignis eliminates the headaches of building change tracking from scratch—no more polling queries that hammer your database, no more missed updates, and no more fragile integration code that breaks when your schema changes.

### How Does Trignis Accomplish Its Goals?

Trignis taps directly into SQL Server's native change tracking capabilities, processing changes in efficient batches and delivering them to your chosen destination—whether that's local files for analytics or external APIs for real-time integrations. Smart retry logic ensures delivery even when downstream systems hiccup, while built-in monitoring keeps you informed without getting in your way.

Learn more about it in [How To Use](https://github.com/melosso/trignis/wiki/How-To-Use).
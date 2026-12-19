## 👋 Hi, I'm Nguyễn Gia Huy

I'm an Information Technology student at **Saigon University** in Ho Chi Minh City, Vietnam 🇻🇳. I'm looking for a **.NET Backend Developer Internship**.

I build APIs with C# and ASP.NET Core. Two problems I've worked on are keeping checkout safe when requests arrive twice and loading a social feed without querying the database for every post.

[LinkedIn](https://www.linkedin.com/in/nguyengiahuy512/) · [GitHub repositories](https://github.com/NguynGHuy?tab=repositories)

## 🛠️ Languages & tools

<img src="https://skillicons.dev/icons?i=cs,dotnet,mysql,js,ts,react,git,github,postman&perline=9" alt="C#, .NET, MySQL, JavaScript, TypeScript, React, Git, GitHub and Postman" />

| Area | Skills |
| --- | --- |
| Backend | C#, ASP.NET Core Web API, REST, SignalR, dependency injection, async/await |
| Data | SQL, SQL Server, MySQL, Entity Framework Core, LINQ |
| API security | JWT authentication, role-based authorization, resource ownership checks |
| Reliability & performance | Transactions, row locking, idempotency, query optimization |
| Frontend & tools | React, TypeScript, JavaScript, Git, GitHub, Postman |

## 🚀 Featured projects

### [Foodie](https://github.com/NguynGHuy/food-ordering-system) · Online food ordering

**Full-stack developer** · ASP.NET Core · EF Core · MySQL · SignalR · React · TypeScript

- Made checkout idempotent using transactions and row locks. In a local test, two simultaneous requests and one retry produced **one order and one simulated wallet debit**.
- Enforced role and ownership checks so customers could only access their own orders and restaurants could only manage orders assigned to them.
- Combined five restaurant dashboard metrics into a single EF Core query.

[Checkout idempotency code](https://github.com/NguynGHuy/food-ordering-system/blob/main/DatMonAnOnline.API/Services/IdempotencyStore.cs) · [Live demo](https://foodie-fawn-eta.vercel.app/)

### [InteractHub](https://github.com/NguynGHuy/InteractHub) · Social network for students

**Backend developer** · ASP.NET Core · EF Core · SQL Server · LINQ · SignalR

- Built REST endpoints for authentication, feeds, comments and likes.
- Removed N+1 queries for comment and share counts by grouping records by post ID and looking up the totals in dictionaries.
- Measured feed response times locally at **30–40 ms for 10 posts** and **about 130 ms for 500 posts**.

[Feed query code](https://github.com/NguynGHuy/InteractHub/blob/main/InteractHub.API/Controllers/PostsController.cs)

### More team projects

| Project | What it does | Technologies |
| --- | --- | --- |
| [Smart School Bus Tracking](https://github.com/NguynGHuy/Smart-Bus-Tracking-System) | Tracks school buses and manages routes, stops and schedules. | Node.js, Express, SQL Server, sessions |
| [University Admissions](https://github.com/NguynGHuy/QuanLyTuyenSinh) | Manages applicant records, program preferences and admission scores. | Java, Hibernate, MySQL, Maven |

<details>
<summary><strong>📊 GitHub activity & streak</strong></summary>

![Contribution streak](https://streak-stats.demolab.com/?user=NguynGHuy&theme=transparent&hide_border=true)

![Recent contributions](https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=NguynGHuy&theme=github-compact&hide_border=true&area=true)

</details>

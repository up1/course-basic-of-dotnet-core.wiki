Welcome to the course-basic-of-dotnet-core wiki!


```
public class Item
    { 
        public long Id { get; set; }
        public string Name { get; set; }
        public bool IsComplete { get; set; }
    }
```

```
public class TodoContext : DbContext
    {
        public TodoContext(DbContextOptions<TodoContext> options)
        : base(options)
        { }

        public DbSet<Item> Items { get; set; }
    }
```

## Startup.cs
```
public void ConfigureServices(IServiceCollection services)
        {
            services.AddDbContext<TodoContext>(options =>
                options.UseInMemoryDatabase("db")
                ) ;
            services.AddControllers();
        }
```
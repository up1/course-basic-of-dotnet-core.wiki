# Working with Entity Framework Core

### Item.cs
```
public class Item
    { 
        public long Id { get; set; }
        public string Name { get; set; }
        public bool IsComplete { get; set; }
    }
```
### TodoContext.cs
```
public class TodoContext : DbContext
    {
        public TodoContext(DbContextOptions<TodoContext> options)
        : base(options)
        { }

        public DbSet<Item> Items { get; set; }
    }
```

### Startup.cs
```
public void ConfigureServices(IServiceCollection services)
        {
            services.AddDbContext<TodoContext>(options =>
                options.UseInMemoryDatabase("db")
                ) ;
            services.AddControllers();
        }
```
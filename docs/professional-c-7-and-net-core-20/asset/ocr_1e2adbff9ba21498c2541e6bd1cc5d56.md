```
//...
modelBuilder.Entity<MenuCards>()
    .Property(c => c.MenuCardId)
    .ValueGeneratedOnAdd();

modelBuilder.Entity<MenuCards>()
    .Property(c => c.Title)
    .HasMaxLength(50);

//...

modelBuilder.Entity<Menu>()
    .Property(m => m.MenuId)
    .ValueGeneratedOnAdd();

modelBuilder.Entity<Menu>()
    .Property(m => m.Text)
    .HasMaxLength(120);

modelBuilder.Entity<Menu>()
    .Property(m => m.Price)
    .HasColumnType("Money");

//...
```

To define one-to-many mappings, the EntityTypeBuilder defines mapping methods. The method HasMany combined with WithOne defines a mapping of many menus with one menu card. HasMany needs to be chained with WithOne. The method HasOne needs a chain with WithOne or WithMany. Chaining HasOne with WithMany defines a one-to-many relationship, chaining HasOne with WithOne defines a one-to-one relationship.

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    //...
    modelBuilder.Entity<MenuCard>()
        .HasMany(c => c.Menus)
        .WithOne(m => m.MenuCard);

    modelBuilder.Entity<Menu>()
        .HasOne(m => m.MenuCard)
        .WithMany(c => c.Menus)
        .HasForeignKey(m => m.MenuCardId);
}
```

# Self-Contained Type Configuration

Having a more complex DbContext, the OnModelCreating method can become quite long. EF Core 2.0 gives a new option to define configuration classes for every type. To create a configuration class, the class needs to implement the interface IEntityTypeConfiguration with the method Configure. Creating MenuCardConfiguration for the MenuCard type, the configuration can be simplified as shown in the following code snippet (code file SampleApp/MenuCardConfiguration.cs):

```
public class MenuCardConfiguration : IEntityTypeConfiguration<MenuCard>
{
    public void Configure(EntityTypeBuilder<MenuCard> builder)
    {
        builder.ToTable("MenuCards");
        builder.HasKey(c => c.MenuCardId);
        builder.Property(c => c.MenuCardId)
            .ValueGeneratedOnAdd();
        builder.Property(c => c.Title)
            .HasMaxLength(50);
```
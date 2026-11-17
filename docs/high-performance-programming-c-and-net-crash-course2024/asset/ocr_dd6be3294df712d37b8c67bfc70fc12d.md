```
Task<IEnumerable<T>> GetAllAsync();
Task AddAsync(T entity);
Task UpdateAsync(T entity);
Task DeleteAsync(int id);
}

public class EntityRepository<T> : IRepository<T>
{
    // Implementation details omitted for brevity
    public Task<T> GetByIdAsync(int id)
    {
        // Implementation
    }
    public Task<IEnumerable<T>> GetAllAsync()
```
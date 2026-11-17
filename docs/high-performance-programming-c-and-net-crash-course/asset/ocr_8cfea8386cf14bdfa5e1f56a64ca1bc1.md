```
public OrdersController(IOrderService orderService)
{
    _orderService = orderService;
}

[HttpGet("{id}")]
public async Task<IActionResult> GetOrderById(int id)
{
    var order = await _orderService.GetOrderByIdAsync(id);
    if (order == null)
        return NotFound();

    return Ok(order);
}
```
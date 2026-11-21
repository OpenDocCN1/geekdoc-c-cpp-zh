```
struct promise_type {

std::string result;

auto get_return_object() {

    return AsyncRead{handle_type::from_promise(*this)};
}

std::suspend_always initial_suspend() { return {}; }

std::suspend_always final_suspend() noexcept { return {}; }

void return_value(std::string value) {

    result = std::move(value);
}

void unhandled_exception() {

    std::exit(1);
}
}
```
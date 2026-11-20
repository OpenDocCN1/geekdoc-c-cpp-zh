# # Other Perfect-Forwarding Examples

+   - `std::thread` constructor uses forwarding to pass through arguments to thread function

+   - `std::packaged_task` function-call operator uses forwarding to pass through arguments to associated function

+   - `std::async` uses forwarding to pass through arguments to specified callable entity

+   - `std::make_unique` forwards arguments to `std::unique_ptr` constructor

+   - `std::make_shared` forwards arguments to `std::shared_ptr` constructor

+   - `std::make_pair` forwards arguments to `std::pair` constructor

+   - `std::make_tuple` forwards arguments to `std::tuple` constructor
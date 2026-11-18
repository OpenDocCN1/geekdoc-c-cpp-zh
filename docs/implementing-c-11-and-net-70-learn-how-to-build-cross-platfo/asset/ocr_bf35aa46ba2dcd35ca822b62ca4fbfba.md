# Patterns supported by MAUI via third-party frameworks

Even though these patterns are not available in MAUI out-of-the-box, they can make the life of a MAUI developers a lot easier. Therefore, they are still worth going over.

# ReactiveUI

ReactiveUI pattern combines MVVM with reactive programming. So, if you, as a developer, have used MVVM before, you will see many familiar concepts, such as ViewModels and data binding. However, this pattern also adds many techniques for quick and efficient updates to the UI, so the UI will feel much more responsive than it would be otherwise.

On MAUI, the ReactiveUI pattern is available by installing ReactiveUI. Maui NuGet package. And its API documentation is available via the following URL.

```
https://www.reactiveui.net/api/reactiveui.maui/
```

# Model-View-Update

MVU pattern became popularized by Web development frameworks and libraries, such as React. Just like ReactiveUI, it is highly suitable for building responsive user interfaces. However, its structure is completely different.

As the name suggests, the pattern consists of three main components: View, Model, and Update.

View represents a user interface and all its data. So, it is analogous to both View and ViewModel from MVVM. Model represents the current state of the application. And Update is a function that creates a new copy of the application's state, that is, the Model.

The easiest way to enable MVU on MAUI is to use Comet library, which is represented by Clancy.Comet NuGet package. The code repository of the package can be found via the following link.

```
https://github.com/dotnet/Comet
```

Now, we will cover the process of running and publishing MAUI apps on specific platforms. We will start by covering the process of building desktop applications on Windows.
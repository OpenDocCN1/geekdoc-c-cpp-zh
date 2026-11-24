# # Chapter 4

# # Modules: The superior way of includes

Modules are one of the long-awaited features in C++. We could work with precompiled headers on some platforms, but they were never standardized. C++20 finally changed this by standardizing what modules are. In this chapter, I would like to give you a good idea about how modules work and will also show you how to introduce modules in a legacy system. Before I start, I want to start by explaining the world without modules, which leads naturally to why you want to use modules.

# ## 4.1 Background about the need for modules

In my experience, compilation speedup is one point that very often comes up when modules are being discussed. While this can be the case, other points make modules desirable.

# ### 4.1.1 The include hell

Let's start by considering the following header file <StrCat . h>, completely modules-free:
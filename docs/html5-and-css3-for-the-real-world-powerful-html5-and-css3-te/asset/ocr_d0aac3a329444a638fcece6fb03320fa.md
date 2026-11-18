```
else {
    localStorage.clear();
}
```

# Viewing Our Web Storage Values with Web Inspector

We can use the Safari or Chrome Web Inspector to look at or even change the values of our local storage. In Safari, we view the stored data under the Storage tab, as shown in Figure 11.6.

![](bbox=[0.132, 0.292, 0.846, 0.472])

Figure 11.6. Viewing the values stored in local and session storage

In Chrome, the data can be viewed through the Resources tab.

Since users own any data saved to their hard drive, they can actually modify the data in Web Storage should they choose to do so.

Let's try this ourselves. If you double-click on the email value in Web Inspector's Storage tab while viewing the register.html page, you can actually modify the value stored there, as Figure 11.7 shows.
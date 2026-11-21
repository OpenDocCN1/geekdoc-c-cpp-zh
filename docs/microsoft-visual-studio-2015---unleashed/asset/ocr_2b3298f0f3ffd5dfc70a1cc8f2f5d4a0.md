```
Dim e As Employee = New Employee()
Dim emp As XElement = <employee>
    <firstName><%= e.FirstName %></firstName>
    <lastName><%= e.LastName %></lastName>
    <title><%= e.Title %></title>
    <company><%= e.Company %></company>
    <location state="<%= e.Location.State %>">
        <%= e.Location.City %>
    </location>
</employee>
```
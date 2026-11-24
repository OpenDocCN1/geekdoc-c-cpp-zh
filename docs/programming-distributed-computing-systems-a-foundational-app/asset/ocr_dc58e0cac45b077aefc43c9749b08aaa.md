```
or friends(f) & wannaBe(w) & sendFriendReq(self,a) =
  (if contains f a eqAgent then
   begin
     print_endline ("Already friends with: " ^ (a.toString())) ;
     wannaBe(w)
   end
   else
   begin
     wannaBe(a:w) &
     (a.friendReq(a, self); 0)
   end
   &
   reply to sendFriendReq
```

```
or friends(f) & wannaBe(w) & friendReq(self,a) =
  (if contains f a eqAgent then
   begin
     print_endline ("Already friends with: " ^ (a.toString())) ;
     friends(f) & wannaBe(w)
   end
   else
   if contains w a eqAgent then
   begin
     wannaBe(remove w a eqAgent) &
     friends(a::f) &
     (a.friendReq(a,self); 0)
   end
   else
   begin
     friends(f) & wannaBe(w)
   end
   &
   reply to friendReq
```

Figure 11.15
Agent operations on friend relationship in JoCaml.
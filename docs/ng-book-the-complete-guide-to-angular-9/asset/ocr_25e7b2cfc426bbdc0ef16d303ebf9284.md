```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.ts

24   makeNewPin(): Pin {
25     return {
26       title: 'Steampunk Cat',
27       description: 'A cat wearing goggles',
28       user_name: 'me',
29       avatar_src: '/assets/images/avatars/me.jpg',
30       src: '/assets/images/pins/cat.jpg',
31       url: 'http://cats.com',
32       faved: false,
33       id: Math.floor(Math.random() * 10000).toString()
34     };
35   }
```

This looks a lot like how we defined it in ng1, only now we have the benefit of it being typed.

When the form is submitted, we call onSubmit. Let’s define that:

```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.ts

37   onSubmit(): void {
38     this.saving = true;
39     console.log('submitted', this.newPin);
40     setTimeout(() => {
41       this.pinService.addPin(this.newPin).then(() => {
42         this.newPin = this.makeNewPin();
43         this.saving = false;
44         this.uiState.go('home');
45       });
46     }, 2000);
47   }
```

Again, we’re using a timeout to simulate the effect of what would happen if we had to call out to a server to save this pin. Here, we’re using setTimeout. Compare that to how we defined this function in ng1:
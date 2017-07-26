import module in home.ts
```
import { LoadingController } from 'ionic-angular';
```

create reference for loading controller in your constructor function
```
constructor(public loadingCtrl: LoadingController) {
}
```

this code display loading in static timing 3seconds
```
let loader = this.loadingCtrl.create({
      content: "Please wait...",
      duration: 3000
    });
    loader.present();
```

if you want show and hide loading asynchronously 

```
let loader = this.loadingCtrl.create({
      content: "Please wait..."
    });
   loader.present(); //this call start your loading
```
if you dismiss your loading when particular condition satisfied 
```
if(something){
 loader.dismissAll() //this call end your loading
}
```
    

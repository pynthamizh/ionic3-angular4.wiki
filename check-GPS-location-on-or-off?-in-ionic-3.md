install cordova plugin
```
ionic cordova plugin add cordova.plugins.diagnostic
```

install ionic native plugin
```
npm install --save @ionic-native/diagnostic
```
import diagnostic plugin in your app.module.ts
```
import { Diagnostic } from '@ionic-native/diagnostic';
```
include that Diagnostic class in your provider in app.module.ts file
```
providers: [
 ....,
 Diagnostic
]
```
import Diagnostic plugin in your home.ts file
```
import { Diagnostic } from '@ionic-native/diagnostic'; // check gps on or off?
```
create a reference for Diagnostic in constructor function home.ts file
```
constructor(public navCtrl: NavController, private diagnostic: Diagnostic,) {
   this.diagnostic.isLocationEnabled().then(
      (isAvailable) => {
        console.log('Is available? ' + isAvailable);
        alert('Is available? ' + isAvailable);
      }).catch( (e) => {
      console.log(e);
      alert(JSON.stringify(e));
    });
}
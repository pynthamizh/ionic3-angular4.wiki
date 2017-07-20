navigate to your project directory
install cordova geolocation plugin
```
ionic cordova plugin add cordova-plugin-geolocation
```
followed by this command also
```
npm install --save @ionic-native/geolocation
```
to add ionic native to your app run this command
```
npm install @ionic-native/core --save
```
add this plugin in your app module(yourProject/src/app/app.module.ts)
import { Geolocation } from '@ionic-native/geolocation';

@NgModule({
  declarations: [
    MyApp,
    AboutPage,
    ContactPage,
    HomePage,
    TabsPage
  ],
  imports: [
    BrowserModule,
    IonicModule.forRoot(MyApp)
  ],
  bootstrap: [IonicApp],
  entryComponents: [
    MyApp,
    AboutPage,
    ContactPage,
    HomePage,
    TabsPage,
  ],
  providers: [
    StatusBar,
    SplashScreen,
    {provide: ErrorHandler, useClass: IonicErrorHandler},
    Geolocation // add this geolocation in provider part
  ]
})


edit home.ts file for find my gps coordinates

import { Component } from '@angular/core';
import { NavController } from 'ionic-angular';

//add this below two line for import geolocation and dependency plugin
import { Geolocation } from '@ionic-native/geolocation';
import { Platform } from 'ionic-angular';

@Component({
  selector: 'page-home',
  templateUrl: 'home.html'
})
export class HomePage {
  // inject this two plugin in your constructor function
  constructor(public navCtrl: NavController, private platform: Platform, private geolocation: Geolocation) {

  }

  getGeoLocation() {
    //this is the actual code for getting gps coordinate
    this.platform.ready().then(() => {
      this.geolocation.getCurrentPosition().then(pos => {
       alert('lat: ' + pos.coords.latitude + ' long ' + pos.coords.longitude);
      })
    })
  }
}

// when i call getGeoLocation function app give a alert message to show gps coordinate

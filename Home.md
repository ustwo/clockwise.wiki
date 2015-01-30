<!--- #<img src="https://media.licdn.com/media/p/4/005/02e/351/2f4017d.png" height="32" />&nbsp;Clockwise
 _ANDROID WEAR WATCH FACE FRAMEWORK_  -->

<img src="https://github.com/ustwo/watch-face-framework/wiki/images/ustwo_clockwise_framework_promo.jpg" width="100%" />

Clockwise is a watch face framework for Android Wear developed by ustwo. It extends the [Android Wear Watch Face API][1] and provides base classes and helpers for quickly and correctly developing watch faces. This includes properly handling the various modes of operation, hardware constraints, changes in date/time/time zone, access to data, and performance considerations.  

### Background  

ustwo worked with Google to develop the [first watch faces on the Android Wear platform][8], and in doing so, we learned a great deal and identified the benefit of extending the existing watch face API into an open source framework. The purpose of Clockwise is to help developers more easily consider the inherent nuances in developing watch faces on the Android Wear platform, including varying hardware specifications and battery life conservation. The goal is that by utilizing the Clockwise development framework in conjunction with the [Watch Face design guidelines][9] (also created by ustwo), developers can enhance the user's experience on Android Wear.

Here are links to the ustwo's existing watch faces in the Play Store, all built on top of Clockwise:

<img src="https://github.com/ustwo/watch-face-framework/wiki/images/watch_faces_icon.png" align="left" height="30" width="30" />&nbsp;&nbsp;&nbsp;&nbsp;[ustwo Watch Faces][6]  

<img src="https://github.com/ustwo/watch-face-framework/wiki/images/smart_watch_faces_icon.png" align="left" height="30" width="30" />&nbsp;&nbsp;&nbsp;&nbsp;[ustwo Smart Watch Faces][7]  

### What's Coming  

We are working diligently to bring the following functionality to Clockwise:

* 3rd party/phone data integration (e.g. weather, fitness, etc.)
 * you can currently utilize the ConnectedWatchFace to help achieve this, however we plan to completely manage the communication layer and allow developers to just focus on writing data update code (e.g. a weather web service) and reacting to it in a callback in the watch face.
* Custom watch face configuration
 * also currently possible (see our example watch face, Museum) utilizing ConnectedWatchFace, however we plan to extend and allow developers to focus on creating mobile and wearable configuration activities and leaving the persistence, syncing, etc. to Clockwise.

### Community  

ustwo plans to start accepting pull requests for this repo in the near future. In the meantime, please continue to utilize [GitHub Issues][4] and email us at [clockwise@ustwo.com][5] with any and all feedback. We would love to hear your thoughts on how we can improve Clockwise!  

<!-- 
use this in github io page?
<iframe src="https://ghbtns.com/github-btn.html?user=mitchctodd&repo=watch-face-framework&type=watch&count=true&size=large&v=2" frameborder="0" scrolling="0" width="160px" height="30px"></iframe>
-->

### About The Team
  
The ustwo Android Wear team is large and spans many backgrounds and perspectives. We all worked together over the course of many months to architect, contribute and iterate on Clockwise. Here are our profiles:

* [EMMA GUY][EMMA]
* [GERMAN BEJARANO][GERMAN]
* [MARK SHIPTON][MARK]
* [MAURO CAPPONI][MAURO]
* [MITCH TODD][MITCH]
* [TOFFER JAKOBSEN][TOFFER]
* [VASILIY DEYCH][VASILIY]

Please feel free to contact our dev team at any time with questions/comments/feedback either through GitHub or by using our contact email => [clockwise@ustwo.com][5]  

### License

     The MIT License (MIT)  
      
     Copyright (c) 2015 ustwo studio inc (www.ustwo.com)  
      
     Permission is hereby granted, free of charge, to any person obtaining a copy
     of this software and associated documentation files (the "Software"), to deal
     in the Software without restriction, including without limitation the rights
     to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
     copies of the Software, and to permit persons to whom the Software is
     furnished to do so, subject to the following conditions:  
     
     The above copyright notice and this permission notice shall be included in all
     copies or substantial portions of the Software.  
      
     THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
     IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
     FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
     AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
     LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
     OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
     SOFTWARE.  

[1]:https://developer.android.com/training/wearables/watch-faces/index.html
[2]:https://github.com/ustwo/Clockwise/wiki
[4]:https://github.com/ustwo/Clockwise/issues
[5]:mailto:clockwise@ustwo.com
[6]:https://play.google.com/store/apps/details?id=com.ustwo.watchfaces.basic
[7]:https://play.google.com/store/apps/details?id=com.ustwo.watchfaces.smart
[8]:http://wear.ustwo.com
[9]:https://developer.android.com/design/wear/watchfaces.html
[TOFFER]:https://www.linkedin.com/profile/view?id=102142020
[EMMA]:https://www.linkedin.com/profile/view?id=74481502
[GERMAN]:https://www.linkedin.com/profile/view?id=4487138
[MARK]:https://www.linkedin.com/profile/view?id=268762847
[MAURO]:https://www.linkedin.com/profile/view?id=11823286
[MITCH]:https://www.linkedin.com/profile/view?id=15243270
[VASILIY]:https://www.linkedin.com/profile/view?id=45988048

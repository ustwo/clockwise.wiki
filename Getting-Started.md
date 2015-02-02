### Setup Project  

To get your environment setup to start developing watch faces for Android Wear, first reference the [Create and Configure Your Project][1] section of the Wear documentation.

### Integrate Clockwise  

Once you have your environment setup to start developing watch faces, you can then use one of the following methods to integrate the Clockwise framework into your project:

#### Source Code  

Clone repository =>  

```
git clone https://github.com/ustwo/Clockwise.git
```  

#### Wearable Library  

Download Latest AAR => [clockwise-wearable.aar][2]  

Gradle =>  
```groovy
compile 'com.ustwo.android:clockwise-wearable:x.y.z'
```
Maven =>
```xml
<dependency>
  <groupId>com.ustwo.android</groupId>
  <artifactId>clockwise-wearable</artifactId>
  <version>x.y.z</version>
</dependency>
```
Binary History => [Maven Central Repository][3]

#### Mobile Library  

_Coming Soon…_  

[1]:https://developer.android.com/training/wearables/watch-faces/service.html#CreateProject
[2]:https://repository.sonatype.org/service/local/artifact/maven/redirect?r=central-proxy&g=com.ustwo.android&a=clockwise-wearable&p=aar&v=LATEST
[3]:http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.ustwo.android%22%20AND%20a%3A%22clockwise-wearable%22
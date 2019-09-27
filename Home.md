Welcome to the may.github.io wiki!

This my place to organize some guides and technical references about Android app development. 


# Android 

## Basics 

Very first, start with Google's Developer guide,  
[Android Developer Guide](https://developer.android.com/guide)


Programming language Kotlin,
[Kotlin programming language](https://developer.android.com/kotlin/learn)
 

Development environment Android Studio,  
[Android Studio](https://developer.android.com/studio)

The Android Studio build system is based on Gradle and provides Gradle plugin. 
[Gradle - Android build system](https://developer.android.com/studio/releases/gradle-plugin)


And, you can use Google's powerful services and APIs, 
[Google Play service](https://developer.android.com/distribute/play-services)

Additional components.
[Android Jetpack](https://developer.android.com/jetpack)
 
Keep up to date with news in the Android universe. 
[News](https://developer.android.com/news)




## Architectures and Design Patterns 

### Clean Architecture 
Good approach to make software robust, maintainable, testable and flexible!
Key ideas for this approach
- Independent of Frameworks 
- Testable 
- Independent of UI
- Independent of Database
- Independent of any external agency

Clean architecture deliver 

It has single-directional dependency like this. 
UI => Presenters => Use Cases => Entities

![Clean Architecture](https://fernandocejas.com/assets/images/clean_architecture_clean_way_01.png)


- Kotlin Coroutines for background operations
[Asynchronous programming ](https://kotlinlang.org/docs/reference/coroutines-overview.html)

- A single-activity architecture, using the Navigation component to manage fragment.
[Navigation component](https://developer.android.com/guide/navigation/navigation-getting-started)

- Reactive UI using LiveData and DataBinding



## Most used open source libraries
[Top 10 Android libraries] (https://infinum.co/the-capsized-eight/top-10-android-libraries-every-android-developer-should-know-about)

1. Retrofit 
- Type-safe Http client that allows you to define your REST API as an interface. 

2. Gson, Moshi 
- Converts JSON into Java and Kotlin models. Moshi is superior to GSON. 

3. Glide 
- Image loading

4. ThreeTen 
- Date and time handling 

5. RxJava 
- ReactiveX Api to chain asynchronous tasks and event into observable sequences. 

6. Android KTX
- A set of Kotlin extensions that wraps Android API
 
 

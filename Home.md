Welcome to the DashCoreGroupChallenge wiki!

The purpose of this project is to showcase the display of the exchange rates of different cryptocurrencies. The default cryptocurrency for whom we are to display the current exchange rates should be Bitcoin (BTC).

## Technology Stack

We worked under the assumption that the app needed to be shipped as soon as possible:

* Presentation layer: MVVM -> fast to set up, no need to reference the view in another class; google already provides the necessary architecture components to interact with the view. Moreover, we tried to decouple as much as possible our app to ease our tests and take into consideration any feature improvement

* Dependency injection: Hilt -> very easy to integrate, and prevents us from having to manually inject dependencies throughout our code, therefore making easy to set up up our tests

* Network/API calls: Retrofit 2, OkHttp3, Moshi

* Asynchronous operations: Kotlin coroutines -> as coroutines are written using standard Kotlin, this library is suitable as our project is also in kotlin; helps us write a compact code with no need for callbacks, an asynchronous code that may also run partially sequentially

## The Code Itself
* We have been provided with a limited sert of cryptocurrencies


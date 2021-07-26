Welcome to the DashCoreGroupChallenge wiki!

The purpose of this project is to showcase the display of the exchange rates of different cryptocurrencies. The default cryptocurrency for whom we are to display the current exchange rates should be Bitcoin (BTC).

## Technology Stack

We worked under the assumption that the app needed to be shipped as soon as possible:

* Presentation layer: MVVM -> fast to set up, no need to reference the view in another class; google already provides the necessary architecture components to interact with the view. Moreover, we tried to decouple as much as possible our app to ease our tests and take into consideration any feature improvement

* Dependency injection: Hilt -> very easy to integrate, and prevents us from having to manually inject dependencies throughout our code, therefore making easy to set up up our tests

* Network/API calls: Retrofit 2, OkHttp3, Moshi

* Asynchronous operations: Kotlin coroutines -> as coroutines are written using standard Kotlin, this library is suitable as our project is also in kotlin; helps us write a compact code with no need for callbacks, an asynchronous code that may also run partially sequentially

## The Code Itself
* we decided to have a `clean architecture approach`; decoupling our app this way can greatly help us in maintaining the app, updating the existing feature, or integrating a new one. We also needed our views to be as passive as possible; it should only be focused on "rendering", however we did had to leave the responsibility of creating the dialog that displays the list of crypto currencies to the `CryptoCurrencyFragment` class. This can definitely be improved

* We have been provided with a limited set of cryptocurrencies to work with. Our `CryptoCurrency` object will be composed of a code and a name. These data is provided as string resources so we will construct each crypto currency by fetching these values there. 

* The design requires us to load 2 views in an activity. The First view should display the current crypto currency and the second view the latest exchange rates for this crypto currency. By default, at app launch, Bitcoin (BTC) should be the currency displayed together with its latest exchange rates. The launching of the request to get the latest exchange rates is triggered after selecting a currency, so we decided to use a `shared view model` to get the provide to both views the current crypto currency

* The exchange rates are subject to changes, irrespective of the crypto currency, so we decided to have an offline first approach with `room` as our main local data source: whenever a request for exchange rates is triggered, once we get the response from the server, we either update the database and provide the new set of data or we provide the data present in the disk should there be a failure in the remote request. 
Each item in our table in the database consist of the crypto currency (name and code), together with its latest exchange rates; each row is uniquely identified by the crypto currency code


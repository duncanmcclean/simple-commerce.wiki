# API Documentation

**This documentation is currently a work in progress. Not all classes or methods in SC are documented here yet. We're intending to get this documentation completed for the launch of v2.1.**

You may come into situations where you need to interact with Simple Commerce. Either to extend its implementation, get data from it or just use some of the nice helper functions that it provides.

This wiki documents Simple Commerce APIs to make it easier to navigate and know how to use.

> If you're looking for Simple Commerce's normal documentation, [head over to our website](https://sc-docs.doublethree.digital).

## Repository pattern

Simple Commerce has a bunch of 'repositories', which are essentially classes that allow you to interact with resources, like Carts, Products and Coupons.

Each repository is behind a Facade and implements a Contract. Let's take the `CartRepository` for example: the default repository class for this repo lives in `src/Repositories/CartRepository.php`. It implements a contract which tells the class what methods it should have and what parameters each of those methods should accept. In order for you to access any of the repository methods, you can use a facade.

Facades are a feature in Laravel that allows you to use a class as if it had static methods. You could use the `find` method on the CartRepository by doing `Cart::find($id)`.

Behind the scenes, to attach each of the contracts to a repository class, we are binding them via Laravel's container. This means that if you needed to, you could override the class that deals with Carts and you could swap it out for a MySQL database. You'd just have to write the code to make each of the methods work the way they are intended to work.

## Documentation Index

**Data**
* [Address](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CAddress)
* [Countries](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CCountries)
* [Currencies](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CCurrencies)
* [Gateways\BaseGateway](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CGateways%5CBaseGateway)
* [Gateways\GatewayPrep](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CGateways%5CGatewayPrep)
* [Gateways\GatewayPurchase](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CGateways%5CGatewayPurchase)
* [Gateways\GatewayResponse](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CGateways%5CGatewayResponse)

**Events**
* [CartCompleted](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CCartCompleted)
* [CartSaved](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CCartSaved)
* [CartUpdated](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CCartUpdated)
* [CouponRedeemed](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CCouponRedeemed)
* [CustomerAddedToCart](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CCustomerAddedToCart)
* [PostCheckout](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CPostCheckout)
* [PreCheckout](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CPreCheckout)
* [StockRunningLow](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CStockRunningLow)
* [StockRunOut](https://github.com/doublethreedigital/simple-commerce/wiki/Events%5CStockRunOut)

**Facades**
* [Cart](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CCart)
* [Coupon](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CCoupon)
* [Currency](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CCurrency)
* [Customer](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CCustomer)
* [Gateway](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CGateway)
* [Product](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CProduct)
* [Shipping](https://github.com/doublethreedigital/simple-commerce/wiki/Facades%5CShipping)

**Repositories**

**Gateways**

**Shipping**

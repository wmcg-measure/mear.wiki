# Data Layer Specifications (for Web Developers)

These data layer specifications were created using Data Layer Doctor (http://datalayerdoctor.com). They are written in [Markdown](https://daringfireball.net/projects/markdown/). Open using a Markdown editor to view correct formatting.

## Table of Contents
----------------------------------------

  1. Home Page
    * Home
  2. All Pages
    * User Details
    * Internal Promotion Impression
    * Internal Promotion Click
  3. Basket Page
    * Basket
    * Remove from Cart
  4. Checkout Page
    * Checkout
  5. Product Page
    * Product Detail
    * Add to Cart
  6. Product Listing Page
    * Product Listing
    * Product Listing Click
  7. Search Page
    * Search
  8. Article Page
    * Article
  9. Sales Confirmation Page
    * Sales Confirmation

## 1. Home Page
----------------------------------------

The home page of the website.

### Home

The main page of the website

    var dataLayer = [{
      'page': {
        'type': 'home',	// This value must not change. Required
        'environment': 'production'	// This value must not change. Required
      }
    }];
    
## 2. All Pages
----------------------------------------

Represents code which should be triggered on all pages of the website.

### User Details

Track user details in data layer

    var dataLayer = [{
      'user': {
        'user_id': '001',
        'email': 'bob@mydomain.com',
        'username': 'misterbob',
        'has_transacted': true,
        'name': 'Jim Smith'
      }
    }];
    
### Internal Promotion Impression

Track views of promotional items like banners

    dataLayer.push({
      'ecommerce': {
        'promoView': {
          'promotions': [{
            'id': 'JUNE_PROMO',	// Required
            'name': 'June Sale',	// Required
            'creative': 'banner_skyscraper_1',
            'position': 1
          }]
        }
      }
    });
    
### Internal Promotion Click

Track clicks on promotional items like banners

    dataLayer.push({
      'event': 'promotionClick',	// Required
      'ecommerce': {
        'promoClick': {
          'promotions': [{
            'id': 'JUNE_PROMO',	// Required
            'name': 'June Sale',	// Required
            'creative': 'banner_skyscraper_1',
            'position': 1
          }]
        }
      }
    });
    
## 3. Basket Page
----------------------------------------

The page where a user can see the contents of their shopping basket.

### Basket

The basket page of the website

    var dataLayer = [{
      'page': {
        'type': 'basket',	// This value must not change. Required
        'environment': 'production'	// This value must not change. Required
      }
    }];
    
### Remove from Cart

Track items being removed from baskets

    dataLayer.push({
      'event': 'removeFromCart',	// This value must not change. Required
      'ecommerce': {
        'remove': {
          'products': [{
            'name': 'Widget A',	// Required
            'id': '1234',	// Required
            'brand': 'Acme',
            'variant': 'W001',
            'category': 'Widgets',
            'price': '9.99',
            'quantity': 1	// Required
          }]
        }
      }
    });
    
## 4. Checkout Page
----------------------------------------

Any page in the checkout funnel, excluding the basket and sales confirmation page. For example, the page where shipping details or payment details are entered.

### Checkout

A checkout page of the website

    var dataLayer = [{
      'page': {
        'type': 'checkout',	// This value must not change. Required
        'environment': 'production'	// This value must not change. Required
      }
    }];
    
## 5. Product Page
----------------------------------------

This is a project detail page, where a single product is listed.

### Product Detail

A page listing details of a single product

    var dataLayer = [{
      'ecommerce': {
        'detail': {
          'actionField': {
            'list': 'Top 10 Products'
          },
          'products': [{
            'id': '1234',	// Required
            'name': 'Widget A',	// Required
            'brand': 'Acme',
            'variant': 'W001',
            'category': 'Widgets',
            'price': '9.99'
          }]
        }
      },
      'page': {
        'type': 'product',	// This value must not change. Required
        'environment': 'production'	// This value must not change. Required
      }
    }];
    
### Add to Cart

Track items being added to baskets

    dataLayer.push({
      'event': 'addToCart',	// This value must not change. Required
      'ecommerce': {
        'currencyCode': 'GBP',	// Required
        'add': {
          'products': [{
            'name': 'Widget A',	// Required
            'id': '1234',	// Required
            'brand': 'Acme',
            'variant': 'W001',
            'category': 'Widgets',
            'price': '9.99',
            'quantity': 1	// Required
          }]
        }
      }
    });
    
## 6. Product Listing Page
----------------------------------------

A page where multiple products are shown, for example a product category page on an ecommerce site.

### Product Listing

A category page, typically containing lists of products

    dataLayer.push({
      'ecommerce': {
        'currencyCode': 'GBP',
        'impressions': [{
          'name': 'Widget A',	// Required
          'id': '1234',	// Required
          'brand': 'Acme',
          'variant': 'W001',
          'category': 'Widgets',
          'list': 'Top 10 Products',
          'position': 1,
          'price': '9.99'
        }]
      }
    });
    
    var dataLayer = [{
      'page': {
        'type': 'category',	// This value must not change. Required
        'environment': 'production'	// This value must not change. Required
      }
    }];
    
### Product Listing Click

When someone clicks a product listing

    dataLayer.push({
      'event': 'productClick',	// This value must not change. Required
      'ecommerce': {
        'click': {
          'actionField': {
            'list': 'Top 10 Products'
          },
          'products': [{
            'id': '1234',	// Required
            'name': 'Widget A',	// Required
            'brand': 'Acme',
            'variant': 'W001',
            'category': 'Widgets',
            'price': '9.99'
          }]
        }
      },
      'eventCallback': 'yourFunctionName'
    });
    
## 7. Search Page
----------------------------------------

A page where a search can be performed.

### Search

The page where a search is performed

    
## 8. Article Page
----------------------------------------

A page where the full article is visible.

### Article

An article page

    
## 9. Sales Confirmation Page
----------------------------------------

The page shown after an order has been placed.

### Sales Confirmation

An sales confirmation page, following a transaction

    dataLayer.push({
      'ecommerce': {
        'purchase': {
          'actionField': {
            'id': 'T1234',	// Required
            'affiliation': 'Online Store',
            'revenue': '35.42',	// Required
            'tax': '4.90',
            'shipping': '5.99',
            'coupon': 'SUMMER_SALE'
          },
          'products': [{
            'name': 'Widget A',	// Required
            'id': '1234',	// Required
            'price': '9.99',
            'brand': 'Acme',
            'category': 'Widgets',
            'variant': 'W001',
            'quantity': 1,
            'coupon': '10_OFF'
          }]
        }
      }
    });
    
    var dataLayer = [{
      'page': {
        'type': 'confirmation',	// This value must not change. Required
        'environment': 'production'	// This value must not change. Required
      }
    }];
    

  
Log in to your WordPress dashboard and go to the Offer page that you created earlier to render all the items of a selected offer of a store.

Read the [Pages](https://github.com/www-getstorify-com/getStorifyOffersProPlugin/wiki/Pages) wiki page on how to create and register the offer page.

### Setup

Let's say the name of the page is **Offer** and the page link is **https://example.com/offer**.

Now in the body of the offer page add the following shortcode.

```
[getstorifyoffersplugin_shortcode view="store_offer_items" columns="4" item_per_page="18"]
```

Note! The `columns` attribute is set to 3 which means the items will be listed in four columns. And the `item_per_page` attribute is set to 18 which means per page will show max 18 items.


### Attribute

#### columns

Use the `columns` attribute to control the number of columns you want in a page.

The `columns` attribute takes integer values 1, 2, 3 and 4 for one, two, three and four columns respectively.

#### item_per_page

Use the `item_per_page` attribute to control the number of items you want to show per page.

The `item_per_page` attribute takes integer values.

By default, 10 items will be shown per page and max value that can be set for `item_per_page` is 20.

### How this page works?

First you create and register your offer page let's say **https://example.com/offer** having slug **offer** in the **getStorify Offers Pro Plugin Configurations** page.

Whenever your website visitors click on any of your offers to check the items they are directed to the offer page and the offer id is appended in the URL.

#### Example

If you select any offer having id `gsOffer1` then the URL of your offer page will become **https://example.com/offer/gsOffer1** and it will render the content of the offer and its items.
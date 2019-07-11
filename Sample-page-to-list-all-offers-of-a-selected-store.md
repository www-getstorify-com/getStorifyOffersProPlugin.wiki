Log in to your WordPress dashboard and go to the Store page that you created earlier to render all the offers of a selected store.

Read the [Pages](https://github.com/www-getstorify-com/getStorifyOffersProPlugin/wiki/Pages) wiki page on how to create and register the store page.

### Setup

Let's say the name of the page is **Store** and the page link is **https://example.com/store**.

Now in the body of the store page add the following shortcode.

```
[getstorifyoffersplugin_shortcode view="store_offers" columns="3" offer_per_page="18"]
```

Note! The `columns` attribute is set to 3 which means the offers will be listed in three columns. And the `offer_per_page` attribute is set to 18 which means per page will show max 18 offers.


### Attribute

#### columns

Use the `columns` attribute to control the number of columns you want in a page.

The `columns` attribute takes integer values 1, 2, 3 and 4 for one, two, three and four columns respectively.

#### offer_per_page

Use the `offer_per_page` attribute to control the number of offers you want to show per page.

The `offer_per_page` attribute takes integer values.

By default, 10 offers will be shown per page and max value that can be set for `offer_per_page` is 20.

### How this page works?

First you create and register your store page let's say **https://example.com/store** having slug **store** in the **getStorify Offers Pro Plugin Configurations** page.

Whenever your website visitors click on any of your store to check the offers they are directed to the store page and the store id is appended in the URL.

#### Example

If you select any store having id `gsStore1` then the URL of your store page will become **https://example.com/store/gsStore1** and it will render the content of the store and its offers.
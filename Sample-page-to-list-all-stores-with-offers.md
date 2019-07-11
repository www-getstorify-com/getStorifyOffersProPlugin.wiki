Log in to your WordPress dashboard and create a new page were you want to list all your stores with offers.

Let's say the name of the page is **My Stores With Offers** and the page link is **https://example.com/my-stores-with-offers**.

Now in the body of the page add the following shortcode.

```
[getstorifyoffersplugin_shortcode view="stores_with_offers" columns="3" store_per_page="18"]
```

Note! The `columns` attribute is set to 3 which means the stores will be listed in three columns. And the `store_per_page` attribute is set to 18 which means per page will show max 18 stores.


### Attribute

#### columns

Use the `columns` attribute to control the number of columns you want in a page.

The `columns` attribute takes integer values 1, 2, 3 and 4 for one, two, three and four columns respectively.

#### store_per_page

Use the `store_per_page` attribute to control the number of stores you want to show per page.

The `store_per_page` attribute takes integer values.

By default, 10 stores will be shown per page and max value that can be set for `store_per_page` is 20.
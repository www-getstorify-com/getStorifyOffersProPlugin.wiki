Log in to your WordPress dashboard and create a new page were you want to list all your offers.

Let's say the name of the page is **My Offers** and the page link is **https://example.com/my-offers**.

Now in the body of the page add the following shortcode.

```
[getstorifyoffersplugin_shortcode view="offers" columns="4" offer_per_page="18"]
```

Note! The `columns` attribute is set to 4 which means the offers will be listed in four columns. And the `offer_per_page` attribute is set to 18 which means per page will show max 18 offers.


### Attribute

#### columns

Use the `columns` attribute to control the number of columns you want in a page.

The `columns` attribute takes integer values 1, 2, 3 and 4 for one, two, three and four columns respectively.

#### offer_per_page

Use the `offer_per_page` attribute to control the number of offers you want to show per page.

The `offer_per_page` attribute takes integer values.

By default, 10 offers will be shown per page and max value that can be set for `offer_per_page` is 20.
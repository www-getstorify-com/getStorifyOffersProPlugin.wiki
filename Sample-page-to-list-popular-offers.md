Log in to your WordPress dashboard and create a new page were you want to list all your popular offers.

Let's say the name of the page is **My Popular Offers** and the page link is **https://example.com/my-popular-offers**.

Now in the body of the page add the following shortcode.

```
[getstorifyoffersplugin_shortcode view="offers_popular" columns="3"]
```

Note! The `columns` attribute is set to 3 which means the offers will be listed in three columns.


### Attribute

#### columns

Use the `columns` attribute to control the number of columns you want in a page.

The `columns` attribute takes integer values 1, 2, 3 and 4 for one, two, three and four columns respectively.
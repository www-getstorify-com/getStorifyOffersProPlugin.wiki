Log in to your WordPress dashboard and create a new page were you want to list all your offers.

Let's say the name of the page is **My Offers** and the page link is **https://example.com/my-offers**.

Now in the body of the page add the following shortcode.

```
[getstorifyoffersplugin_shortcode view="offers" columns="4" offer_per_page="18"]
```

Note! The `columns` attribute is set to 4 which means the offers will be listed in four columns. And the `offer_per_page` attribute is set to 18 which means per page will show max 18 offers.
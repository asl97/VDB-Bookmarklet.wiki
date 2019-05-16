pixiv.js bookmarklet usage
----

This bookmarklet is to simplify downloading image set

Make sure you are logged in to pixiv before starting.

Then select the first image and open it so that your browser url is something like

```https://i.pximg.net/img-original/img/2019/05/17/00/06/33/74759896_p0.jpg```

Click the bookmarklet and it should just work.

Make sure you click the bookmarklet on a direct image, clicking it elsewhere might not work as expected.

Note
----

[Pixiv.js was originally](scratchpad/pixiv.js) implemented using the api, however there was an issue with CORS.

It was reimplemented using the 'poke' method where it send a `GET request` and see if it's successful.

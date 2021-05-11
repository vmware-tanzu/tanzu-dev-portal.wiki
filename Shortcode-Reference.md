Since the Tanzu Dev Center is built with Hugo, all [standard Markdown](https://www.markdownguide.org/cheat-sheet/) is supported. There’s some additional [shortcodes](https://gohugo.io/content-management/shortcodes/) to leverage, as well.

## Image

```
![Alt Text](/path/to/image.png)
```

Store all your images under the `static/images` directory, in a subdirectory for your content. 

For example, If you’re writing a guide for the “Spring” topic, called “Building Spring Apps”, you would store your images under `static/images/guides/spring/building-spring-apps`.

You can also add a white border around your image by adding them to a “diagrams” subdirectory in that location. Using the above example, any image added to `static/images/guides/spring/building-spring-apps/diagrams` will receive a border. 

## YouTube
```
{{< youtube id="YOUR_VIDEO_ID" class="youtube-video-shortcode" >}}
```

## Twitter
```
{{< tweet YOUR_TWEET_ID >}}
```

## Callout
```
{{% callout %}} CALLOUT TEXT HERE {{% /callout %}}
```
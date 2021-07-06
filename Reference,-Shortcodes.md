Since the Tanzu Dev Center is built with Hugo, all [standard Markdown](https://www.markdownguide.org/cheat-sheet/) is supported. There’s some additional [shortcodes](https://gohugo.io/content-management/shortcodes/) to leverage, as well.

## Images

Store your "standard" images under the `static/images` directory, in a subdirectory for your content. For example, if you’re writing a `guide` for the `Spring` topic called `Building Spring Apps`, you would store your images under `static/images/guides/spring/building-spring-apps/image-1.png`.

You can also add a white border around your image by adding them to a `diagrams` subdirectory in that same location. Using the above example, any image added to `static/images/guides/spring/building-spring-apps/diagrams/` will receive a border. 

The same goes for screenshots. To add a screenshot to your content, using the above example again, you would place the images in `static/images/guides/spring/building-spring-apps/screenshots/`

To add these images to your blog or guide, use the following shortcode example in your markdown file:

```
![Alt Text](static/images/guides/spring/building-spring-apps/image-1.png)
```

## YouTube Videos

To add an embedded YouTube video to your content, use the following shortcode:

```
{{< youtube id="YOUR_VIDEO_ID" class="youtube-video-shortcode" >}}
```

## Twitter

To add an embedded tweet to your content, use the following shortcode:

```
{{< tweet YOUR_TWEET_ID >}}
```

## Callout

To add a callout to your content, sue the following shortcode:

```
{{% callout %}} CALLOUT TEXT HERE {{% /callout %}}
```
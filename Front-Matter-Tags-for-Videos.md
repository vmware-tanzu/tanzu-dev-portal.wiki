The document to include videos on the Dev Center is **_only_ front matter**. Many of the keys are shared with guides and blogs, with the addition of the `youtube_id` key. [Example](https://raw.githubusercontent.com/vmware-tanzu/tanzu-dev-portal/main/content/videos/kubeapps-gs.md).

|Tag|Description|
|---|---|
|Title|The title of the video. Displays automatically at the top of the page. For optimal SEO, the title should be 50 characters, or less.|
|Description|A description of the video. For optimal search engine optimization, it is recommended that the description be 150 characters, or less.|
|Topics (array)|A list of topics this video falls under. Requires at least one but can be more, must be an existing topic.|
|Tags|One or more tags to attach to the video that are useful for both search results and grouping similar content. Can be an existing tag or a new one.|
|Patterns (array)|The pattern this video falls under. Must be an existing pattern.|
|Team (array)|A list of authors by name. For example, “Jane Doe”.  Author names are displayed under the title, and links to a Bio page if one exists with a matching name.|
|Youtube_id|The ID of the YouTube video. For example, if the link to the video is https://www.youtube.com/watch?v=9HsWsoDd1fM, then the ID is “9HsWsoDd1fM”.|
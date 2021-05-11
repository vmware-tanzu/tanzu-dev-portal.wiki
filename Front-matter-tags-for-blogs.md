Much like guides, blogs contain a collection of front matter, some shared with guides and some specific to blogs. [Example](https://raw.githubusercontent.com/vmware-tanzu/tanzu-dev-portal/main/content/blog/the-hate-for-yaml.md).

|Tag|Description|
|---|---|
|Title|The title of the blog. Displays automatically at the top of the page. For optimal SEO, the title should be 50 characters, or less.|
|Featured (boolean) [optional]|Use only if the blog is selected as a featured piece on the Dev Center homepage. Otherwise, set this value to “false”.|
|Weight [optional]|By default, all blogs are sorted alphabetically in the left-side navigation. The “weight” value can override where it’s sorted in that list.|
|Description|A description of the blog. For optimal search engine optimization, it is recommended that the description be 150 characters, or less.|
|Date|The publish date of the blog post. If this date is in the future, the blog post won't appear on the Dev Center until that date is reached. (Ex. “2020-05-29”, year-month-day).|
|Aliases (array) [optional]|Paths that should redirect to this piece. Useful if a blog is relocated. (Example: “/guides/kubernetes/myguide”).|
|Topics (array)|A list of topics this blog falls under. Requires at least one topic, but there can be more.|
|Tags (array)|One or more tags to attach to the blog. Useful for both search results and grouping similar content. Can be an existing tag or a new one.|
|Patterns (array)|The pattern this blog falls under. Must be an existing pattern.|
|Team (array)|A list of authors by name. For example, “Jane Doe”.. Author names are displayed under the title, and links to a Bio page if one exists with a matching name.|

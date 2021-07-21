This guide is meant for the review team on the Tanzu Developer Center. When content is submitted, this process will walk you through all essential activities to ensure content is a good fit for the Tanzu Developer Center, that published content has a similar look and feel throughout, and that content is promoted on social media.

There are two primary methods for submitting content to the Tanzu Developer Center: via a [GitHub pull request](https://github.com/vmware-tanzu/tanzu-dev-portal/wiki/Contribution,-Start-Here-(GitHub-Method)), or via a [Google Doc](https://github.com/vmware-tanzu/tanzu-dev-portal/wiki/Contribution,-Start-Here-(Google-Docs-Method)). The review process for each of these will have many similarities; however, the Google Docs submission method requires more collaboration and additional process on behalf of the reviewer since they will still need to open the pull request, and do all of the GitHub activities in addition to the review processes.

This process is provided on the public Wiki in the spirit of openness and collaboration.


## Contributions made via GitHub

* [ ] There is a GitHub issue created for the piece of content, and that card has been added to the [content backlog project](https://github.com/vmware-tanzu/tanzu-dev-portal/projects/7) appropriately. 
  * We like to track the content being released on the Tanzu Developer Center for many reasons, including our commitment to openness in the development process, our need to openly review content, and for the purposes of future content planning. Please ensure that a card has been added, has relevant tags, placed in the proper project, has assignees as necessary, the issue is attached to the pull request, etc. 

* [ ] Ensure with the author (via the conversations tab in the pull request) that the content has been reviewed for technical accuracy.
  * This is necessary even if the author themselves is the topic's subject matter expert. For example, with how-to guides, it is common for "simple" steps to be assumed and skipped, while readers who are trying to learn the topic may not know that is a necessary step. 

* [ ] Ensure with the author that the content has been through copy editing.
  * Copy Editing is a formal process and is different from the author's colleagues reviewing the content. There are a few Copy Editors on staff at VMware. If you need help finding a copy editor, ask another Tanzu Developer Center Admin. For content submitted via GitHub, this will require the author to move or copy their content to a sharable format where changes can be tracked, typically a Google Doc.

* [ ] If applicable, ensure with the author that the content has been through Legal review.
  * This is not applicable for most content in the Tanzu Developer Center. Typically product announcements, particularly those with forward looking statements, will need this kind of review. 

* [ ] Review if the content is a good fit for the Tanzu Developer Center. 
  * Check the [Is my content a good fit for the Tanzu Developer Center](https://github.com/vmware-tanzu/tanzu-dev-portal/wiki/Contribution,-Prewriting-Ideation-(GitHub-and-Google-Docs-Method)#is-my-content-a-good-fit-for-the-tanzu-developer-center). It is okay to offer feedback on how to modify the content so that it would be a good fit. It is also okay to suggest other content targets where the content might be a better fit. 

* [ ] Review fit with the [Tanzu Developer Center Style Guide](https://github.com/vmware-tanzu/tanzu-dev-portal/wiki/Reference,-Style-Guide) and the [VMware Style Guide](https://www.vmware.com/content/dam/brand/photography-only/guidelines/writing-and-naming/editorial-style-guide/marketing-editorial-style-guide.pdf). 
  * We want all content on the Tanzu Developer Center to have a similar look and feel. Adhering to our style guides is a good way to do that, while not being too heavy handed on the actual content. 

* [ ] Ensure the front matter is filled out correctly and completely.
  * For most types of content, the required fields will be `title`, `date`, `description`, `topics`, `tags`, and `team`. If you think additional information is needed, collaborate with the author.

* [ ] If applicable, review additions to `custom_dict.txt`.
  * Things that typically belong in `custom_dict.txt` are typically proper names of people, tools, companies and the like. Also established or well-known abbreviations or acronyms. Things that typically don't belong are library names, function names, API methods, and the like. For these items, in accordance with the Style Guide, they should be wrapped using in-line code formatting, or in a code block. In either case the spell checker will ignore these.

* [ ] Ensure with the author they have reviewed the staging site for correctness. The reviewer should review this too.
  * The final test when creating a pull request is for Netlify to create a staging site. Ensure with the author that everything looks as they intended. As the reviewer, make sure that nothing looks out of place or obviously incorrect.

* [ ] If applicable, review any new Team pages.
  * If this is the author's first submission to the Tanzu Developer Center, they should create a new Team page. The process for creating one can be found [here](https://github.com/vmware-tanzu/tanzu-dev-portal/wiki/Contribution,-Next-Steps#this-is-my-first-time-contributing-to-the-tanzu-developer-center-so-i-need-to-create-an-author-page). Ensure that all necessary fields have been filled out correctly and completely. Typically this includes `name`, `description` (the author's role or position), `photo` (linked properly), `skills` (optional), `location` (City, State/Provenance/Country), and links to any social media the author would like to promote.

* [ ] If applicable, the author has provided copy for Social Media distribution.
  * If the author would like to have the opportunity to have their content push through the Tanzu Social Media team accounts, they need to provide some sample copy to the Social Media team. They can do this directly through their [submission form](https://docs.google.com/forms/d/e/1FAIpQLSfyWYEL6XvDRfMRW1GBfYKV4Aq3Li2EzBz0HY8fE37Y2tSoRw/viewform), or by providing copy to the reviewer. I the latter case the reviewer would fill out the same form on behalf of the author.

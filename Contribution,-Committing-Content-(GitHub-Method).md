# TDC Contribution Guide - Committing Content to be Published

After your content piece has been [drafted](gh3-drafting-content.md), [edited](gh4-editing-content.md), and [tested locally](gh5-testing-content.md), it's time to commit your content and open a pull request back to the Tanzu Developer Center GitHub repository. 


## I need a checklist to ensure my content is ready, prior to opening a pull request

1. [ ] I have added a card to the [GitHub Content Backlog](https://github.com/vmware-tanzu/tanzu-dev-portal/projects/7) and/or moved it to the proper column. (See [Content Prewriting and Ideation](Contribution,-Prewriting-Ideation-(GitHub-Method))
2. [ ] I have kept the Tanzu Developer Center Team in the loop via [Slack](https://vmware.slack.com/archives/C011DRHHDTL) or email.
3. [ ] My content is drafted in accordance with existing style guides and best practices. See [Drafting Content](Contribution,-Drafting-Content-(GitHub-Method)) 
4. [ ] The front matter (metadata) is filled out completely (e.g. description, topics, tags, author, etc - as appropriate for the content type). See [Drafting Content](Contribution,-Drafting-Content-(GitHub-Method))
5. [ ] My content has been reviewed by my team for technical accuracy. See [Editing Content](Contribution,-Editing-Content-(GitHub-Method))
6. [ ] My content has beed reviewed and edited by a copy editor. See [Editing Content](Contribution,-Editing-Content-(GitHub-Method))
7. [ ] If applicable, my content has gone through a legal review. See [Editing Content](Contribution,-Editing-Content-(GitHub-Method))
8. [ ] I have tested my content locally and everything passes. See [Testing Content](Contribution,-Testing-Content-(GitHub-Method))

**Congratulations! You are ready to open a pull request!**


## I need to commit and push my code back to my branch, and open a pull request

1. **`add`, `commit`, and `push` your content to your branch**. If you are following this guide, it is assumed you know how to do this part. 

2. **Open the pull request**. Again, if you are following this guide, it is assumed you know how to do this part.

    **NOTE**: Adding a `[WIP]` to your pull request title will let the team know not to merge your PR yet, and that you are just looking for reviews or comments. Please add additional comments to your PR if using this tag detailing what you are looking for.

    **NOTE**: If you are updating an existing topic on the Dev Center with new content, make sure to add a link to the new existing in your pull request. 

3. **Here's what to expect next**. Once you open the pull request, a few things are going to happen:
   1. **Automated tests are run** - Just like the tests you ran locally, the tests will run again once you open the pull request. These will take a few minutes to run.
   2. **A deployment preview is generated** - At the end of the list of tests in the pull request, there is one called `netlify/tanzu-dev-portal/deploy-preview — Deploy Preview ready!` along with a `Details` link. Clinking that link will take you to a deploy preview of the site with your changes. Use this as a last review of your content to make sure it all looks like you expect.
   3. **A team review** - Once all tests are passed, someone from the team will review your pull request and files changed to ensure everything looks okay. Once the review is complete, the reviewer will either merge your content into the `main` branch where it will be published, or provide additional comments or questions in the PR conversation. 

4. **Review your published content**. Upon being merged, within a few minutes the site will rebuild, and your content will be live. Review it again just to make sure it looks as you expect.

---

| Previous Step | Next Step |
| ------------- | --------- |
| **[Editing content](Contribution,-Editing-Content-(GitHub-Method))** | **[Creating an Author page](Contribution,-Creating-Author-Page-(GitHub-Method))** (If you have not yet done it)(**TODO**)|
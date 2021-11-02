# Introduction
This **Sandbox** Wiki is a place for me to play with GitHub Wiki. I find it to be an odd beast. I've opted to limit my experimentation to markdown (`.md`) files. You may have different results using other supported file formats. 
  - :+1: My interest is in determining what is involved in migrating select pages and their artifacts (mostly images) from an **Azure DevOps Wiki** to GitHub Wiki.

Unless you do something out of the ordinary to change it, the Wiki has no hierarchy. It's just a flat pool of content (files) in an underlying git repository. That doesn't bother me. It's in keeping with [Wiki's Unified Design Principle](http://wiki.c2.com/?WikiDesignPrinciples).

However, the flat `Pages` widget listing **EVERY page** does bother me. For all but a simple Wiki this seems problematic. So, I setup the following to _play with_ my options, i.e. [[Sidebar(s)]]. Sadly I've been unable to make the work (reliably). See the [[Sidebar(s)]] page.

- ![An Image](.attachments/InitialWikiSetup.png)

## Reference
1. [About \[GitHub\] wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis).
1. [Wiki Design Principles](http://wiki.c2.com/?WikiDesignPrinciples).

## Notes
1. Azure DevOps Wiki stores all images in a singular, top-level `.attachments` folder. I was able to do the same here.
1. In GitHub Wiki the final pound sign (\#) preceding a heading or subheading must be followed by a space. I am not in the habit of doing this in Azure DevOps Wiki. That will have to be converted.

# Editing Wiki Content
- [Editing Wiki Content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content).

## Add an image
This seemed to be surprisingly troublesome. No doubt due to my refusal to use full-blown URLs that I'd have to first figure out. Wiki needs to be quick and easy. Futzing with these URLs, as the documentation directs, does not seem quick and easy. 

- [Embedding images inside a GitHub wiki (gollum) repository?](https://stackoverflow.com/questions/10045517/embedding-images-inside-a-github-wiki-gollum-repository) gave me the ideas yielding the following, mostly-working, solution.

I had success as follows but it's apparently non-standard.
1. Cloning the Wiki's underlying repository.
1. Adding an `images` folder to which I added my `programming.png` image.
1. Adding, committing, and pushing the changes back to "_origin_."
1. Editing the page and adding the `![An Image](images/programming.png)` below.
   - **WARNING** The image does not display within the page editor's `Preview` tab. Had to save the page and view it '_normally_' to see the image. 
      - Strangely, adding ` ![An Image](../images/programming.png)` instead has the reverse result, i.e. I was then able to preview the image but it did not render correctly in the saved page. 

- ![An Image](.attachments/programming.png)

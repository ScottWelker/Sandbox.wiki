This **Sandbox** wiki is a place for me to play with GitHub Wiki. I find it to be an odd beast. I've opted to limit my experimentation to markdown (`.md`) files. You may have different results using other supported file formats. 
  - :+1: My interest is in determining what is involved in migrating some pages from an **Azure DevOps Wiki**.

Unless you do something out of the ordinary to change it, the Wiki has no hierarchy. It's just a flat pool of content (files) in an underlying git repository. That doesn't bother me. It's in keeping with [Wiki's Unified Design Principle](http://wiki.c2.com/?WikiDesignPrinciples). 

# An Image (1.)
This seemed surprisingly troublesome, see [Embedding images inside a GitHub wiki (gollum) repository?](https://stackoverflow.com/questions/10045517/embedding-images-inside-a-github-wiki-gollum-repository) I had success:
1. Cloning the Wiki's underlying repository.
1. Adding an `images` folder to which I added my `programming.png` image.
1. Adding, committing, and pushing the changes back to "_origin_."
1. Editing the page and adding the `![An Image](images/programming.png)` below.
   - **WARNING** The image does not display within the page editor's `Preview` tab. Had to save the page and view it '_normally_' to see the image. 
      - Strangely, adding ` ![An Image](../images/programming.png)` instead has the reverse result, i.e. I was then able to preview the image but it did not render correctly in the saved page. 

- ![An Image](images/programming.png)

## Sub Heading (1.1)

### Sub Heading (1.1.1)

# Heading (2.)

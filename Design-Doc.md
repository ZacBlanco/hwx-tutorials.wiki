<a id="h.at2gx9xf1q7i" name="h.at2gx9xf1q7i"></a>Writing and Designing Tutorials With GitHub

* * *



1.  [Designing the Repository](#h.e9uzs3u9j3ei)
  1.  [Repository Structure](#h.np1i7d5h5mxc)
1.  [Working with Git and GitHub](#h.bdnez19idlu7)
 1.  [The GitHub Client](#h.lve0omxu4jy3)
 2.  [Working with Issues](#h.kg9uxh6e24nm)
 3.  [Working with Pull Requests](#h.g2lul63ldh87)
 4.  [Workflows](#h.d5ja86eg1ce0)
 5.  [GitHub Pages (Optional)](#h.3ejpemqagbua)
1.  [Writing Tutorials](#h.wt8h1njkncf)
 1.  [Format](#h.l226och2aqnh)
 2.  [Modules/Labs](#h.vfgrfr6149yr)
 3.  [Tools](#h.emgpx6kmq4la)
 4.  [Data](#h.dbqdh38a5l5z)

# <a id="h.e9uzs3u9j3ei" name="h.e9uzs3u9j3ei"></a>Designing the Repository

We want to use GitHub because it provides us with a clean and centralized way to collaborate on tutorials together.

The repository has one "master" branch - this branch will simply just hold the utilities (import, export, etc..) that we can use to move tutorials around.

There will then be two other branches

- hdp
- hdf

These branches will hold the latest tutorials which are working with the latest supported version of HDP/HDF respectively. When the time comes for a new release, a branch for the older version should be created. That is if HDP 2.4 is released, and HDP 2.3 doesn't already have a branch made for it, then the HDP 2.3 branch should be created. All tutorial updates which have to do with HDP 2.3 should now be on this new branch

Any tutorials which become deprecated by a new release should be deleted from the main HDP/HDF branches.

The location in the root directory will contain information about the most current HDP version which we have tutorials for, the rest of the HDP versions that are supported, and possibly a list of tutorials for the HDP version. The README that goes alongside each tutorials directory should contain information about each tutorial that is contained inside the directory.

#### Partners and Community Tutorials

Another thing that we can consider is adding sections specifically for partners/community so that we users know which one we have made, and possible ones that other users have contributed as well. So under each HDP version folder we could have 3 different folder - hortonworks, partners, community.

#### HDP vs. HDF

After putting thought into this issue, I feel it is best suited to leave this repository organized by HDP release. Tutorials that utilize HDF should mention the version of HDF with which a tutorial is compatible. I feel it will keep the repository simpler. I would also like to believe that certain version of HDF will be released near or around HDP releases - so that each HDP release will at least coincide with one or more  HDF releases


Tutorials will be contained within their own directories that correspond to the name of the tutorial. I.e tutorial name = “social media analytics”, then the tutorial must be contained within the directory /tutorials/hortonworks/social-media-analytics/. Inside of the tutorial’s directory there should be a single file or set of files with a numbered suffix. The file(s) should follow a naming scheme of tutorial-0, tutorial-1, etc... Thus in our example we would call it tutorial-0.md. Any successive sections should be labeled accordingly in the file name

The assets folder will contain all media (images, videos, files, etc...) that will be included and referenced from within the tutorial.

That being said, tutorials will be written in [Markdown](https://www.google.com/url?q=https://daringfireball.net/projects/markdown/&sa=D&ust=1452531853765000&usg=AFQjCNHSecP_CktQ4lwYBAL8fOWhN5hVtg). Markdown will make formatting much easier. It is very easy to learn and provides a quick way of creating content. This also explains the .md file extension from above.

Also in the name of directory structuring and usability, I think that every semi-major release  (i.e. HDP 2.0, 2.1, 2.2, and 2.3 would all generally be considered semi-major releases) we should create a directory in the archives for it. We should copy all of the current tutorials to the one in the archives directory. Then from there determine which tutorials should be updated or not, and only after it is determined they will be updated, or do not need to be updated, will copy them once again back to the current directory

Consider a few things and discuss

*   Will the repository be public or private? Best way to encourage users to contribute?
*   We should encourage users to use HW site - but GitHub makes contributions very, very convenient.
*   Do we recycle the “hortonworks/hadoop-tutorials” repository?
*   Or should we start fresh and leave that one in-tact...thinking “hortonworks/tutorials” instead maybe?
*   Other thoughts/ideas?

* * *

# <a id="h.bdnez19idlu7" name="h.bdnez19idlu7"></a>Working with Git and GitHub

GitHub makes working with Git easier than ever before. We should take advantage of the features that each repository has and put them to good use.

### <a id="h.lve0omxu4jy3" name="h.lve0omxu4jy3"></a>The GitHub Client

First off, I should propose that, while not completely necessary, each person should use the GitHub client to work with the repository. It makes everything a breeze; including seeing old commit history, finding which files to add/ignore, committing, and syncing with the remote branch.

![](https://lh5.googleusercontent.com/VdXZGhedD6OWCN_97ywXQ2vJrIOQM_rzCu1HLSso2j5kNr2p2P0vVNoxP2kse2AUcT886zegxl4_UrY8IV0a4wBl6FAvT07IyuoEU576Qu6Q3uVZ10-rpL28RLsqxzF5l3GVSS4t)

A screenshot of the client where we can see many of the features that the GitHub client provides

### <a id="h.kg9uxh6e24nm" name="h.kg9uxh6e24nm"></a>Working with Issues

Next, I believe that we should keep track of the work that we, and others do with the repository. So I think we should take advantage of the Issues feature that each repository has. We can bring up issues with certain tutorials which can be assigned as tasks to other individuals and can make managing work very easy.

![](https://lh4.googleusercontent.com/3O66-B2vSTVXJke_8fjQeAS4NZw1xJkxqg1swg9Ee0Zf1mkTATQAzYiyhtdJZYAPMxa292hFILg8LoB91L3EWNS_neOnJLc-UN6ePTUHw12RNYvgpeJueXDbeYbZn7cQiuSsgkh7)

A screenshot of the Issues page of each repository.

![](https://lh3.googleusercontent.com/vJ3WEYkimjQLvTmhjWZD22cgq58tsogc_4tidxu83XWI917CXs3LV03tuEVncS9E3S6vbhmvntcGaR1tU0XOhlcRUtryxgHzckM-H2AMfiwux94vBjKb-iiHRXUmW-Dcz0OZJJht)

Here is an example issue that I was about to create. Note that I was able to set assignee’s, labels, and create a title+description.

Every commit should be focused around resolving an issue. So whenever a person adds content or updates a tutorial in a repository they need to reference and issue number in the commit message. I think this is good practice and helps to keep better track of where each commit ends up.

Thus for each commit a message might look something like:  

*   #5 Resolving out of date diagrams
*   #122 Updating UI images for Ambari

 I also think it would be useful if we made assignees for the tutorials so people know who is working on which issues.

### <a id="h.g2lul63ldh87" name="h.g2lul63ldh87"></a>Working with Pull Requests

Next I think we should also utilize pull requests. First off, we shouldn’t frivolously give people complete access to the repository. However we should encourage contributions to the repository via pull requests. That is a GitHub user should create a fork of the repository. Make whatever changes or updates they want. We then review the changes. If it passes by the reviewers discretion then we can merge the pull request. This process should remain the same for all contributions, no matter the source.

I also think that we should come up with an idea for a “review” process before merging changes.

![](https://lh6.googleusercontent.com/SkkbzHVsaQIA0Cw4mIjFrL3hPwN4xILH6huIqvqpMGZeH9fn4xrNBG1Pi9EUhurwO9uvD2l_YCSCthp4auRjfLz9ofGWPz1L2jxCT3BaUp-F_j-x94j5zhqHAsO8F8YMflURTwlL)

The pull requests page for each repository.

### <a id="h.d5ja86eg1ce0" name="h.d5ja86eg1ce0"></a>Workflows

There are many different types of workflows that people can create using git. I think that we need to discuss before deciding whether we should keep everything in (master) or whether we want to attempt branch-merge based workflows. I think there are pros and cons to both and we should discuss this before coming to a conclusion.

### <a id="h.3ejpemqagbua" name="h.3ejpemqagbua"></a>GitHub Pages (Optional)

One cool option we have when using GitHub is that we can get a free project web page hosted by them. If our repository name was hdp-tutorials, then our project page would then be hortonworks.github.io/hdp-tutorials. I think this would be cool if we utilized this because it would make pushing content to the web much much easier. We can also embed analytics in the pages to track users as well.

We can still work with WordPress and just migrate our content to WordPress after we publish it in the GitHub repository. But I just thought it would be neat to use GitHub pages for it.

Another thing you can do with GitHub pages is change the domain that the project site lies on. That is if we had the domain hortonworks.github.io/hdp-tutorials from before. Because we own the hortonworks.com domain we can change the page to be pointed at something like tutorials.hortonworks.com.

Utilizing this would slightly change how we would write our tutorials and some of the format of the repository, but we can worry about how it would change later.

![](https://lh5.googleusercontent.com/z8hmOM3c4i5h-Q5cYRCSqnXLzfolNmOGumUNab1BqJA9uKX4W7Gj3d98Oo1V9hE1__H6YONdpBACFOWYGS2y7GZByyY20c46pTU27x-blEbc4Ppn0J9NmvefcwYHAGhFl_882Cgi)

Example page web page I threw together. Notice the domain.

Again, this is not required, but would be something cool to have - similar to the Hortonworks-Gallery. Let me know what you think on this.

* * *

# <a id="h.wt8h1njkncf" name="h.wt8h1njkncf"></a>Writing Tutorials

Tutorials should be written using the same guidelines outlined in the doc found [here](https://www.google.com/url?q=https://docs.google.com/document/d/1nZeb7rrWmTbVfqiAALYGIp6kSknOgSljVthmWQahfJw/edit&sa=D&ust=1452531853781000&usg=AFQjCNGTgLRyazQPDRLp-5kw93K9Ful81g)

### <a id="h.l226och2aqnh" name="h.l226och2aqnh"></a>Format

Basically each - new - tutorial should have at least five main parts to it:

*   Introduction
*   Pre-Requisites
*   Concepts
*   Procedure
*   Appendices

I think we should create some sort of “checklist” to review commits and tutorials when they are finished to make sure that they contain all parts for the tutorials found in the link above.

### <a id="h.vfgrfr6149yr" name="h.vfgrfr6149yr"></a>Modules/Labs

One thing that I believe might be useful is instead of having everything on a single markdown file - to split it up into different “modules” or “labs”. This could also play well in breaking up tutorials and tracking how far some users get. We could then label tutorials with suffixes (noted above)

### <a id="h.emgpx6kmq4la" name="h.emgpx6kmq4la"></a>Tools

Personally, I enjoy using [Brackets](https://www.google.com/url?q=http://brackets.io/&sa=D&ust=1452531853785000&usg=AFQjCNFsN5GPUpiFZW4rWNJf0Bg9FgcP8A) to edit markdown files because it’s very basic, but provides a lot of functionality. It also has a Markdown-preview plugin which comes in very handy. There are a bunch of other editors that offer similar functionality like [Atom](https://www.google.com/url?q=https://atom.io/&sa=D&ust=1452531853785000&usg=AFQjCNGHkICE-z8V-F3Y_jzHNdfAVvCKbw) or [Sublime](https://www.google.com/url?q=http://www.sublimetext.com/&sa=D&ust=1452531853786000&usg=AFQjCNHubXuRDU2YwaW5tzKiwd_QgUf4tg).

![](https://lh4.googleusercontent.com/c-MjX9tt-wzWc1c_cSN0sZzTu-XWyBRRnn5ZJSxwprm38V13yju70LEdBfpM0AjEeNRng0J-Te3JprXNPrR1Ic3YZmo8NDKiE7TN5zxCiQWZcT7l5d9GdOpgxgKnLlPDeRMrnidM)

Above is a screenshot of Brackets with the Markdown-Preview extension showing.

SnagIt is also another useful tool (Although not free!) for taking screenshots. Another option if you have a MacBook, or anything running OS X is to use the built-in screenshot functionality using the shortcuts Cmd+Shift+4. However the problem with using the built in OS X function is that we cannot annotate images as easily as in SnagIt.

I also wanted to note in terms of images - that we should come up with a simple naming scheme for the images used in tutorials that lie within the assets folder at the root of the project repository. I figured that the easiest thing would be to just keep track of the images in the order they are used, followed by a title for the images with spaces as underscores.

Thus for example, the 15th image of tutorial that might be working with the zeppelin ambari view would be titled 15_ambari_zeppelin_view.png or something similar as such.

### <a id="h.dbqdh38a5l5z" name="h.dbqdh38a5l5z"></a>Data

We can also use this repository to curate datasets for our users to sift through and upload to their sandbox. This can be useful for providing a one-stop place for users to really get started with Hadoop.

#### Ideas

We can attempt to upload smaller datasets to the repo so that they are “just there”. But another option would be to use some S3 storage space (or something similar) to host datasets. Then using the repository we can just link all datasets there and users can browse and search through them.
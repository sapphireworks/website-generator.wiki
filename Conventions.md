![](http://jarederickson.com/wp-content/uploads/2012/01/love-the-process-jared-erickson.jpg)
#Conventions :heart: 
Please follow up those conventions while contributing to our repo , Thank you ;)

##Git 

###Commit messages

* Please use present tense messages (i.e Adds/Adding ...)
* When you are working on an issue you **MUST** reference it in your commit message

**Example** 
you are working on issue #15 , you are fixing it in 3 commits , each one should include the issue number in it , if the commit is fixing it then write that this is the commit that fixes it

sample commit messages : 

`#15 : Adding image-col to the main image group`  

`#15 : Adding new Bandicoot to cover more wumpa`  

`Fixes # 15 : Clearing Wupma Fruits`  

###Branching

> All the merges are done using **pull requests** , please don't merge through the terminal's merge command

Till now we have the following main branches : 

**master** -default-  

development  

front-end  

back-end  


development branch is used to merge any features that are **needed** to be shared between the **front-end** and **back-end** branches _Or any other main branches added later_ but not fully completed to be deployed on master

It's also used to fix merging conflicts if any was appeared during merging

While you are working on one of the **main branches** you are free to branch whenever you are fixing an issue , adding a new feature or fixing a bug ... merge back to the main branch whenever you finish your work ... please do **NOT** push your commits directly to the main branch

**The branching procedure : **

* checkout the main branch that you want to branch from
* pull the latest updates and sync it with remote
* branch from it giving a descriptive name
* merge back **using pull requests** whenever it's done and reviewed

###Issues

Dealing with issues is somehow ... [cute](http://geniusbeauty.com/wp-content/uploads/2007/10/very_cute_little_squirrel.jpg)

The main issues are the main stories/features in the projects however sub issues can spawn referencing the main issue [ fixing a bug , enhancement , sub-feature , ... etc ] 

To target an issue we have 2 approaches 

1. if you are going to fix the issue in a short way [ 1-3 commit(s) max] then you could reference it from the commit messages directly

2. if the issue seems to be solved in 3 or more commits then _please_ use normal commit messages and when you finish fixing the issue try to **reference the issue in your last commit** , then when you create the pull request you **MUST** reference the issue there , hence the pull request contains all the info about the fix and it's mentioned in the issue for later referencing .

***

## Code conventions 

> Please Do **NOT** Use GEdit to edit the files , if you really want to use it search how to [disable](http://askubuntu.com/questions/83026/prevent-gedit-from-creating-files-with-the-tilde-suffix) it’s Auto-saving functionality , OR delete the files that it generates after finishing and before committing ' the files that ends with ~ '

**HTML , CSS , JS :**

> Indent size = 2 spaces in all of the following ? what about making your tab size = 2 ;)

###HTML

**config**

* End the file with a blank line
* Do NOT indent `<head>` and `<body>`   

 > For `.erb` files there is no body/head tags , do not to indent the root tags - and all the tags in their same level  
* indent size : 2
* indent character : space
* If asked … max preserve new lines ⇒ 10
* If needed in config … [ a,sub,sup,b,i,u ] are not formatted
* line length ⇒ 250

**Code**

Comment the end of the **main** divs , sections , … etc with the name of it’s class(es)

Comment the beginning of each element in the main element , specially if there is a repeating snippet that represents the core of the element(s)

**Example** :

    <section class='article-section'>
      <div class='container sapphired'>

        <!-- Shiny article with paragraph-->
        <div class="col-md-6">
          <div class="shiny-text">
            //some divs and tags representing a box,article or whatever
          </div>
        </div>

        <!-- Shiny article with paragraph-->
        <div class="col-md-6">
          <div class="shiny-text">
            //some divs and tags representing a box,article or whatever
          </div>
        </div>

      </div>
      <!-- end of container sapphired -->
    </section>
    <!-- end of article-section -->


###CSS

**config**

* New line between rules
* Multiple selectors in one rule ? seperate on new lines
Example :

        h1,
        h2,
        h3 {
         // styling here
         // more styling
        }
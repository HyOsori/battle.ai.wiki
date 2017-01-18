# How to write Wiki in Battle.ai

 It is description page of **'How to write wiki for battle.ai'**. this page includes template for this wiki page and simple tips for write wiki.

* [Wiki template for Battle.ai](# Wiki template for Battle.ai)

* [Simple tips for writing wiki](# Simple tips for writing wiki)

## Wiki template for Battle.ai

start from here!!

# Big Title or Page Name

* [chapter 1](#chapter1)
* [chapter 2](#chapter2)
* [chapter 3](#chapter3)
    * inner chapter 1(optional)
    * inner chapter 2(optional)
* [chapter 4](#chapter4)

```markdown
# Big Title or Page Name

* [chapter 1](#chapter1)
* [chapter 2](#chapter2)
* [chapter 3](#chapter3)
    * inner chapter 1(optional)
    * inner chapter 2(optional)
* [chapter 4](#chapter4)
```

## chapter1

### inner chapter 1-1

description about something ...

abcdefghijklmnok aaaaa   ddfdf  sdf asddf  `code related variable` or `filename` must write like this. and if you need to put your code here do this code

```markdown
## chapter1

### inner chapter 1-1

description about something ...

abcdefghijklmnok aaaaa   ddfdf  sdf asddf  `code related variable` or `filename` must write like this. and if you need to put your code here do this code
```

```c++
int main(void) {
    printf("Hello World!\n");
}
```
> If you have something to tell about code additionally, write them in here

```markdown
> If you have something to tell about code additionally, write them in here
```

### inner chapter 1-2

something that you want to write. .......

**filename**

```markdown
### inner chapter 1-2

something that you want to write. .......

**filename**
```

```python
l = [1, 2, 3]
for i in l:
    print(i)
```
>**IMPORTANT**: if you want to emphasize something, do like this

---
```markdown
>**IMPORTANT**: if you want to emphasize something, do like this

---
```

## chapter2

---
## chapter3

---
## chapter4

---






end of template


## Simple tips for writing wiki

 I think you know about the basic markdown syntax and I'll tell you what you need to write markdown.

+ **Build table** in markdown
+ **Insert image** in markdown
+ **Use variable** in markdown

### Build table
```
|Header |Col 0 | Col 1 | Col 2  | 
|:--- |:---- |:----:| ----:|
|Row0| is | is | is  |
|Row1| left | nicely | right  | 
```

|Header |Col 0 | Col 1 | Col 2  | 
|:--- |:---- |:----:| ----:|
|Row0| is | is | is  |
|Row1| left | nicely | right  | 

### Insert image

First, clone the wiki repository on local

[[/img/wiki_clone.png|alt=clone the wiki]]

```
$ git clone https://github.com/HyOsori/battle.ai.wiki.git
Cloning into 'battle.ai.wiki'...
remote: Counting objects: 67, done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 67 (delta 2), reused 0 (delta 0), pack-reused 61
Unpacking objects: 100% (67/67), done.
Checking connectivity... done.
```

Next, if you look in the cloned wiki's repository, you'll see your pages as markdown files:
```
$ cd battle.ai.wiki/

$ ls
Back_end-&-GameLogic-간의-프로토콜-정의.md
Backend.md
Be-on-trouble-when-you-write-your-wiki.md
Frontend.md
GameLogic.md
Home.md
Overall-Description-about-implementation.md
Web-page-&-Back-end-사이의-프로토콜-정의.md
```

Create a new directory called 'img'(it doesn't matter what you call it):
```
$mkdir img
```

Then copy your picture(s) into the 'img' directory
And commit your changes and push back to GitHub:
```
$ git add .
```

```
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   GameSeqDiagram.png

```

```
$ git commit -m "Added seq diagram image"
[master d7eef32] Added seq diagram image
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 img/GameSeqDiagram.png
```

```
$ git push
Counting objects: 4, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 85.41 KiB | 0 bytes/s, done.
Total 4 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local objects.
To https://github.com/HyOsori/battle.ai.wiki.git
   cc82e70..d7eef32  master -> master
```



Now we can put a link to our image in edit page:
[[/img/edit_image.png|width=500px]]
> 
> Just the photo.
> [[/img/imagename.png]]
> 
> With alt
> [[/img/imagename.png|alt=Image Description]]
>
> With frame and caption
> [[/img/imagename.png|frame|alt=.....]]
>
> Align left, center or right
> [[/img/imagename.png|align=left(or centor or right)]]
>
> Set width
> [[/img/imagename.png|width=100px]]
>
> Set height
> [[/img/imagename.png|height=100px]]

Save and there's your image for all to see:
[[/img/showing_img.png|width=500px]]



# Wiki HowTo


## Adding an image to a page

This is not straigthforward from the GitHub interface. 

Remember however that the Wiki is a git repository. So the best way is to do 
this on a local clone and eventually push the change into the 
remote repository.

* Clone the Wiki repository

* You will find a folder named `images`. Put you images 
in it. 
* Then in a given page refer to an image named `image_name.png` 
using the syntax:

       ![image tag](images/image_name.png)
       
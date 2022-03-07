# After the rework to remove the two comment tables & multiple comment pages, the commenting system was reduced to these two methods of creating comments:

### 1.

     through the comment feed component in vue, this method requires some lines of code in the target's resource file such as these:

     ![image](https://user-images.githubusercontent.com/85237231/157123861-2ff07e90-c190-4715-99c6-b86fda489b03.png)

This image shows the code behind an "Info Card" which can be customized to carry the information and show it as needed for the page.
The info card is completely optional and if not sent along within the resource, it will not be drawn in the comment component

     ![image](https://user-images.githubusercontent.com/85237231/157124013-7bd6cb36-1a5b-4d3b-9890-db02ff887051.png)

This image shows the more important info to make sure the comment component works, this is how it would look in the front end:

     ![image](https://user-images.githubusercontent.com/85237231/157124948-d2ad725f-2ca0-4b1e-88b7-63e6e57d7705.png)

Commentable_type is to separate comments between different pages and modules (if a production order has the same ID as a hplc request, thanks to commentable_type they will be differenciable)

comment_detail may be any piece of information which could be relevant to the comment, (which sample are they talking about, which part of the process was this comment made at, etc)

comment_count is to show how many comments are from that particular item (I will demonstrate how to add the button)

when using custom Table it can be as simple as this:

![image](https://user-images.githubusercontent.com/85237231/157125682-669dfa4b-acca-4704-b13d-18613ab8a473.png)

otherwise, you may need a different method like:

![image](https://user-images.githubusercontent.com/85237231/157125970-0cdfaeda-d285-47aa-8f6a-0c8b9c534b82.png)
![image](https://user-images.githubusercontent.com/85237231/157126053-1e839d25-67a7-48d8-b96b-fe91aa537f4d.png)
![image](https://user-images.githubusercontent.com/85237231/157126084-f4f3256f-53b0-4a79-9b62-0f2e7483d1d6.png)

there are minor options to the component such as allowing deleting of comments, but it's self explanatory.

### 2.

The second method:
Adding a comment through the repository of the target manually, & having a custom method to submit the comment in the front end:

![image](https://user-images.githubusercontent.com/85237231/157126696-92af17c3-acfe-443e-aa91-093b7e6f3b5a.png)

Front end:

![image](https://user-images.githubusercontent.com/85237231/157127252-2aec7cd6-4b79-4eb8-8188-989797c30f90.png)


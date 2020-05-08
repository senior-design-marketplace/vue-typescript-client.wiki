# Basics
The [applications](../blob/master/src/views/Applications.vue) view provides a place for users to view their applications that they sent in addition to applications they need to respond to.

Contains the following components:
* [Apps For Approval](../wiki/Apps-For-Approval-Component)
* [My Applications](../wiki/My-Applications-Component)

![](https://i.imgur.com/zhtRlQn.png)  

# Toolbar
The view has a toolbar at the top of the page that shows/hides the lists of applications. Both can be selected at the same time, but a list only appears if it is not empty. By default, the toolbar only shows the section that has more applications contained in it. The amount of applications in each category is displayed as a badge on its corresponding button.    

![](https://i.imgur.com/OpPY1lt.png)  
* Crown - applications that need to responded to by the user
* Outgoing - applications that were sent by the user

# Logic behind filtering
There is one array (`applications`) in the [store](../wiki/Store) that contains all of the applications for the user. To divide the applications into two usable arrays, one for sent applications and one for applications to respond to, we need to filter them. This is done in the computed arrays `myApps` and `forApproval` respectively.
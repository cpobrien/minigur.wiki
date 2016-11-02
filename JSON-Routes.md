## /user
### **Post** _{username, password}_:

_Requirements_: No user is logged in, an account with this username does not exist.

Creates a user

### /user/{username} **Get** :  

Creates a user

### /user/{username} **Delete**:

_Requirements_: The user logged in is either an admin or the owner of the account.

Deletes the user and all of their images, comments, and ratings.

## /
### **Post** _{imagefile, title}_:

_Requirements_: User logged in

Uploads an image (maybe redirect to the url location?)

### /{imageUrl} **Get**:  

Gets image information

### /{imageUrl} **Delete**:

_Requirements_: The user logged in is either an admin or the owner of the image.

Deletes the image

## /{imageUrl}/comment
### **Post** _{text}_:

_Requirements_: User logged in

Posts a comment

### /{imageUrl}/{commentId} **Get**:  

Gets comment information

### /{imageUrl/{commentId} **Delete**:

_Requirements_: The user logged in is either an admin or the owner of the image.

Deletes the comment
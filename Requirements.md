
This is a  requirement analysis of content builder application in which every content may have its own posts those could be created by the users and they are under the contents which are already created by the content builders. Contents may be different or similar subjects but they may have their own specific features, all posts inside a content will follow the same features as the content has. Users can create posts and add some media or additional information according to the content type.

Functional Requirements
## 1. User & Account Requirements
* All types of users shall sign up providing email, password, first name, and surname information.
* User shall login to the system with their email and password.
* User shall redirected to the home page after login.
* Users can delete their account and all related info about them will be deleted.
* An account shall be one of three types: Admin, Content Builder or Basic User.
* Admin: Have all rights read,write,delete and giving rights to other users.
* Content Builder: Can create contents, specify the data types, create and delete posts.
* Basic User: Can create and delete posts.
* One user always sign up as a basic user then it may be converted to the content builder by admin.

## 2. Content Requirements
* Contents shall be only created by content builders. Basic users and content builders shall create posts under it.
* All contents are unique and there could be more than one content which is about same topic.
* Contents will be active and posts could be added under it unless they are deleted by the content builder.
* Contents ingredients and data types created and they remain same after its creation.
* Contents shall only be deleted by the content builder.
* **New data types could be created by the content builder! They should be included in all posts under that content.**
* Every content has its specific data types so system should provide all possible data type definitions which could be added by content builder.

## 3. Post Requirements
* Posts shall be created only under specific topic.
* Post types are specified by the content data types, which shall be determined in the creation phase of the content.
* Posts shall be commented by creating another post.
* Post shall include text, image, video, coordinates.

## 4. Search Requirements
* User shall search about a topic within the contents.
* User shall search from the home page.
* User shall find the best matches according to his/her search.
* System shall show list of matching result beginning best match to least match.

## 5. Homepage Requirements
* User shall see the search field, best voted contents and also create post option.
* User shall redirected to homepage after login.
* Homepage shall show the listing the best voted contents, if votes are same voted, they will be listed according to newest one.
* Content builder shall choose create content section from the homepage.



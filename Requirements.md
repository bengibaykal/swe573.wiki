
This is a  requirement analysis of content builder application in which every content may have its own posts those could be created by the users and they are under the contents which are already created by the content builders. Contents may be different or similar subjects but they may have their own specific features, all posts inside a content will follow the same features as the content has. Users can create posts and add some media or additional information according to the content type.

Functional Requirements
## 1. User Types & Account Features
* Users login to the system with their email and password.
* Users can sign up providing necessary account data in addition to email, password, first name, and last name
* Users can delete their account
* Email address is the unique key for the users.
* An account could be one of three types: Admin, Content Builder or Basic User.
* Admin: Have all rights read,write,delete and giving rights to other users.
* Content Builder: Can create contents, specify the data types, create and delete posts.
* Basic User: Can create and delete posts.

## 2. Content Features
* Contents could be only created by content builders. Basic users and content builders can create posts under it.
* All contents are unique and there could be more than one content which is about same topic.
* Contents will be active unless they are deleted by the content builder.
* Contents ingredients created and they remain same after its creation.
* Contents could be deleted but not archived.

## 3. Post features
* Posts can be created only under specific content by entering information according to the content type.
* Post types are specified by the content type, which is determined in the creation phase of the content.


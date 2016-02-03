# API Documentation

**All calls must be made using HTTP BASIC Authentication.**

| Method | URL | Description |
|---|---|---|
||  **Authentication**  ||
| POST | [/api/v1/auth](API/auth) | Test a login/password |
||  **BodyType**  ||
| GET | [/api/v1/bodyType](API/bodyType) | Gets all body types |
| GET | [/api/v1/bodyType/${id}](API/bodyType) | Gets a body type by its Id|
||  **Country**  ||
| GET | [/api/v1/country](API/country) | Gets all countries |
| GET | [/api/v1/country/${id}](API/country) | Gets a country by its Id |
||  **FashionStyle**  ||
| GET | [/api/v1/fashionStyle](API/fashionStyle) | Gets all fashion styles |
| GET | [/api/v1/fashionStyle/${id}](API/fashionStyle) | Gets a fashion style by its Id|
||  **Gender**  ||
| GET | [/api/v1/gender](API/gender) | Gets all genders |
| GET | [/api/v1/gender/${id}](API/gender) | Gets a gender by its Id |
||  **Image**  ||
| GET | [/api/v1/image/${id}](API/image) |  by its Id |
| POST | [/api/v1/image](API/image) | Creates a new image |
| PUT | [/api/v1/image/${id}](API/image) | Updates an image |
| DELETE | [/api/v1/image/${id}](API/image) | Deletes an image |
| GET | [/api/v1/image/${id}/data](API/image) | Gets an image data by its Id|
||  **ImageType**  ||
| GET | [/api/v1/imageType]() | Gets all image types |
| GET | [/api/v1/imageType/${id}]() | Gets an image type by its Id |
||  **Language**  ||
| GET | [/api/v1/language]() | Gets all languages |
| GET | [/api/v1/language/${id}]() | Gets a language by its Id |
||  **Message**  ||
| POST | [/api/v1/message]() | Creates a new message |
| GET | [/api/v1/message/${id}]() | Gets a message by its Id |
| PUT | [/api/v1/message/${id}]() | Updates a message |
| DELETE | [/api/v1/message/${id}]() | Deletes a message |
||  **Post**  ||
| POST | [/api/v1/post]() | Creates a new post |
| GET | [/api/v1/post/${id}]() | Gets a post by its Id |
| PUT | [/api/v1/post/${id}]() | Updates a post |
| DELETE | [/api/v1/post/${id}]() | Deletes a post |
| GET | [/api/v1/post/${id}/comments]() | Gets comments on a post |
| POST | [/api/v1/post/${id}/comments]() | Creates a new comment on a post |
| GET | [/api/v1/post/${id}/votes]() | Gets votes on a post |
| GET | [/api/v1/post/help]() | Gets posts needing help and votes |
| GET | [/api/v1/post/featured]() | Gets all featured posts |
||  **PostComment**  ||
| GET | [/api/v1/postComment/${id}]() | Gets a comment by its Id |
| PUT | [/api/v1/postComment/${id}]() | Updates a comment |
| DELETE | [/api/v1/postComment/${id}]() | Deletes a comment |
| GET | [/api/v1/postComment/${id}/votes]() | Gets votes on a comment |
||  **PostType**  ||
| GET | [/api/v1/postType]() | Gets all post types |
| GET | [/api/v1/postType/${id}]() | Gets a post type by its Id |
||  **State**  ||
| GET | [/api/v1/state]() | Gets all states |
| GET | [/api/v1/state/${id}]() | Gets a state by its Id |
||  **User**  ||
| POST | [/api/v1/user]() | Creates a new user |
| GET | [/api/v1/user/${id}]() | Gets a user by its Id |
| PUT | [/api/v1/user/${id}]() | Updates a user |
| DELETE | [/api/v1/user/${id}]() | Deletes a user |
| GET | [/api/v1/user/${id}/incomingMessages]() | Gets incoming messages for a user |
| GET | [/api/v1/user/${id}/outgoingMessages]() | Gets outgoing messages for a user |
| GET | [/api/v1/user/${id}/posts]() | Gets all posts created by this user |
| GET | [/api/v1/user/${id}/followers]() | Gets all user's followers |
| GET | [/api/v1/user/${id}/following]() | Gets all users this user is following |
||  **Visibility**  ||
| GET | [/api/v1/visibility]() | Gets all visibilities |
| GET | [/api/v1/visibility/${id}]() | Gets a visibility by its Id |
||  **VoteReason**  ||
| GET | [/api/v1/voteReason]() | Gets all vote reasons |
| GET | [/api/v1/voteReason/${id}]() | Gets a vote reason by its Id |
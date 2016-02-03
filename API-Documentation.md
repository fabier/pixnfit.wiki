# API Documentation

**All calls must be made using HTTP BASIC Authentication.**

| Method | URL | Description |
|---|---|---|
||  **Authentication**  ||
| POST | [/api/v1/auth]() | Test a login/password |
||  **BodyType**  ||
| GET | [/api/v1/bodyType]() | Gets all body types |
| GET | [/api/v1/bodyType/${id}]() | Gets a body type by its Id|
||  **Country**  ||
| GET | [/api/v1/country]() | Gets all countries |
| GET | [/api/v1/country/${id}]() | Gets a country by its Id |
||  **FashionStyle**  ||
| GET | [/api/v1/fashionStyle]() | Gets all fashion styles |
| GET | [/api/v1/fashionStyle/${id}]() | Gets a fashion style by its Id|
||  **Gender**  ||
| GET | [/api/v1/gender]() | Gets all genders |
| GET | [/api/v1/gender/${id}]() | Gets a gender by its Id |
||  **Image**  ||
| GET | [/api/v1/image/${id}]() |  by its Id |
| POST | [/api/v1/image]() | Creates a new image |
| GET | [/api/v1/image/${id}/data]() | Gets an image data by its Id|
| PUT | [/api/v1/image/${id}]() | |
| DELETE | [/api/v1/image/${id}]() | |
||  **ImageType**  ||
| GET | [/api/v1/imageType]() | |
| GET | [/api/v1/imageType/${id}]() |  by its Id |
||  **Language**  ||
| GET | [/api/v1/language]() | |
| GET | [/api/v1/language/${id}]() |  by its Id |
||  **Message**  ||
| GET | [/api/v1/message]() | |
| POST | [/api/v1/message]() | |
| GET | [/api/v1/message/${id}]() |  by its Id |
| PUT | [/api/v1/message/${id}]() | |
| DELETE | [/api/v1/message/${id}]() | |
||  **Post**  ||
| GET | [/api/v1/post/${id}/comments]() | |
| GET | [/api/v1/post/${id}/votes]() | |
| POST | [/api/v1/post]() | |
| GET | [/api/v1/post/${id}]() |  by its Id |
| PUT | [/api/v1/post/${id}]() | |
| DELETE | [/api/v1/post/${id}]() | |
| GET | [/api/v1/post/help]() | |
| GET | [/api/v1/post/featured]() | |
||  **PostComment**  ||
| GET | [/api/v1/postComment/${id}/votes]() | |
| GET | [/api/v1/postComment]() | |
| POST | [/api/v1/postComment]() | |
| GET | [/api/v1/postComment/${id}]() | |
| PUT | [/api/v1/postComment/${id}]() | |
| DELETE | [/api/v1/postComment/${id}]() | |
||  **PostType**  ||
| GET | [/api/v1/postType]() | |
| GET | [/api/v1/postType/${id}]() |  by its Id |
||  **State**  ||
| GET | [/api/v1/state]() | |
| GET | [/api/v1/state/${id}]() |  by its Id |
||  **User**  ||
| POST | [/api/v1/user]() | |
| GET | [/api/v1/user/${id}]() |  by its Id |
| PUT | [/api/v1/user/${id}]() | |
| DELETE | [/api/v1/user/${id}]() | |
| GET | [/api/v1/user/${id}/incomingMessages]() | |
| GET | [/api/v1/user/${id}/outgoingMessages]() | |
| GET | [/api/v1/user/${id}/posts]() | |
| GET | [/api/v1/user/${id}/followers]() | |
| GET | [/api/v1/user/${id}/following]() | |
||  **Visibility**  ||
| GET | [/api/v1/visibility]() | |
| GET | [/api/v1/visibility/${id}]() |  by its Id |
||  **VoteReason**  ||
| GET | [/api/v1/voteReason]() | |
| GET | [/api/v1/voteReason/${id}]() |  by its Id |
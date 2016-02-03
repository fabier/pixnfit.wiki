Welcome to the pixnfit wiki!

# API Documentation

Controller: authRest
 |   POST   | /api/v1/auth                                              | Action: checkCredentials                            |

Controller: bodyTypeRest
 |   GET    | /api/v1/bodyType                                          | Action: index                                       |
 |   GET    | /api/v1/bodyType/${id}                                    | Action: show                                        |

Controller: countryRest
 |   GET    | /api/v1/country                                           | Action: index                                       |
 |   GET    | /api/v1/country/${id}                                     | Action: show                                        |

Controller: dbdoc
 |    *     | /dbdoc/${section}?/${filename}?/${table}?/${column}?      | Action: (default action)                            |

Controller: fashionStyleRest
 |   GET    | /api/v1/fashionStyle                                      | Action: index                                       |
 |   GET    | /api/v1/fashionStyle/${id}                                | Action: show                                        |

Controller: genderRest
 |   GET    | /api/v1/gender                                            | Action: index                                       |
 |   GET    | /api/v1/gender/${id}                                      | Action: show                                        |

Controller: imageRest
 |    *     | /api/v1/image/${imageRestId}/data                         | Action: [GET:data]                                  |
 |   POST   | /api/v1/image                                             | Action: save                                        |
 |   GET    | /api/v1/image/${id}                                       | Action: show                                        |
 |   PUT    | /api/v1/image/${id}                                       | Action: update                                      |
 |  DELETE  | /api/v1/image/${id}                                       | Action: delete                                      |

Controller: imageTypeRest
 |   GET    | /api/v1/imageType                                         | Action: index                                       |
 |   GET    | /api/v1/imageType/${id}                                   | Action: show                                        |

Controller: languageRest
 |   GET    | /api/v1/language                                          | Action: index                                       |
 |   GET    | /api/v1/language/${id}                                    | Action: show                                        |

Controller: messageRest
 |   GET    | /api/v1/message                                           | Action: index                                       |
 |   POST   | /api/v1/message                                           | Action: save                                        |
 |   GET    | /api/v1/message/${id}                                     | Action: show                                        |
 |   PUT    | /api/v1/message/${id}                                     | Action: update                                      |
 |  DELETE  | /api/v1/message/${id}                                     | Action: delete                                      |

Controller: postCommentRest
 |    *     | /api/v1/postComment/${postCommentRestId}/votes            | Action: [GET:votes, POST:addVote]                   |
 |   GET    | /api/v1/postComment                                       | Action: index                                       |
 |   POST   | /api/v1/postComment                                       | Action: save                                        |
 |   GET    | /api/v1/postComment/${id}                                 | Action: show                                        |
 |   PUT    | /api/v1/postComment/${id}                                 | Action: update                                      |
 |  DELETE  | /api/v1/postComment/${id}                                 | Action: delete                                      |

Controller: postRest
 |    *     | /api/v1/post/${postRestId}/comments                       | Action: [GET:comments, POST:addComment]             |
 |    *     | /api/v1/post/${postRestId}/votes                          | Action: [GET:votes, POST:addVote]                   |
 |   POST   | /api/v1/post                                              | Action: save                                        |
 |   GET    | /api/v1/post/${id}                                        | Action: show                                        |
 |   PUT    | /api/v1/post/${id}                                        | Action: update                                      |
 |  DELETE  | /api/v1/post/${id}                                        | Action: delete                                      |
 |   GET    | /api/v1/post/help                                         | Action: help                                        |
 |   GET    | /api/v1/post/featured                                     | Action: featured                                    |

Controller: postTypeRest
 |   GET    | /api/v1/postType                                          | Action: index                                       |
 |   GET    | /api/v1/postType/${id}                                    | Action: show                                        |

Controller: public
 |    *     | /                                                         | Action: (default action)                            |

Controller: stateRest
 |   GET    | /api/v1/state                                             | Action: index                                       |
 |   GET    | /api/v1/state/${id}                                       | Action: show                                        |

Controller: userRest
 |    *     | /api/v1/user/${userRestId}/incomingMessages               | Action: [GET:incomingMe copyessages]                |
 |    *     | /api/v1/user/${userRestId}/outgoingMessages               | Action: [GET:outgoingMessages]                      |
 |    *     | /api/v1/user/${userRestId}/posts                          | Action: [GET:posts, POST:addPost]                   |
 |    *     | /api/v1/user/${userRestId}/followers                      | Action: [GET:followers, POST:addFollower]           |
 |    *     | /api/v1/user/${userRestId}/following                      | Action: [GET:following]                             |
 |   POST   | /api/v1/user                                              | Action: save                                        |
 |   GET    | /api/v1/user/${id}                                        | Action: show                                        |
 |   PUT    | /api/v1/user/${id}                                        | Action: update                                      |
 |  DELETE  | /api/v1/user/${id}                                        | Action: delete                                      |

Controller: visibilityRest
 |   GET    | /api/v1/visibility                                        | Action: index                                       |
 |   GET    | /api/v1/visibility/${id}                                  | Action: show                                        |

Controller: voteReasonRest
 |   GET    | /api/v1/voteReason                                        | Action: index                                       |
 |   GET    | /api/v1/voteReason/${id}                                  | Action: show                                        |


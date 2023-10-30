## Session

```
session: {
  user: {
        id
        firstName
        lastName
        email
        username
  }
}
```

## Spots

```
spots : {
  id: {
    id
    ownerId
    address
    city
    state
    country
    lat
    lng
    name
    description
    price
    createdAt
    updatedAt
    avgRating
    previewImage
    SpotImages : {
      id: {
        id
        url
        previewImage
      }
    }
    Owner: {
      id
      firstName
      lastName
    }
  }
}
```

## Reviews

```
reviews: {
  id: {
    id
    userId
    spotId
    review
    stars
    createdAt
    updatedAt
    User: {
      id
      firstName
      lastName
    }
    ReviewImages: [{
      id
      url
    }, ...]
  }
}
```


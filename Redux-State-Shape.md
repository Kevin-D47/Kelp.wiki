```store = {
  session: {
    user: {
      id, firstName, lastName, username, profileImageUrl, email, password
    },
  },
  businesses: {
    allBusinesses: [
      [businessId]: {
        id, userId, address, city, state, country, zip, name, phone, description, price, previewImageUrl, created_at, updated_at   
      },
    ],
    businessDetails: {
      id, userId, address, city, state, country, zip, name, phone, description, price, previewImageUrl, created_at, updated_at
      Owner: { id, firstName, lastName, profileImageUrl },
    },
  },
  reviews: {
    business: {
      [reviewId]: {
        id, businessId, userId, review, stars, created_at, updated_at
        User: { id, firstName, lastName, profileImageUrl },
      },
    },
  },
};
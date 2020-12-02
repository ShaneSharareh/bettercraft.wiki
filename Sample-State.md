```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "alberto2020",
        email: "alb@gmail.com",
        products: [4,5]
      },
      2: {
        id: 2,
        username: "coolweave",
        email: "weaves@gmail.com",
        products: [6]
      },
      3: {
        id: 3,
        username: "shocktodd",
        email: "shocka@yahoo.com",
        products: [7,8]
      }
    },
    products: {
      4: {
         id: 4,
        name: "engraved charm necklace",
        img_url : "assets/images/charm-necklace "
        description: "customizable gold necklace with users initials,
        price: "$20.00"  
        auth_id: 1
     
      },
      5: {
        id: 5,
        name: "oven safe pie pan with lovers hand written recipe",
        img_url : "assets/images/oven-safe-pan.jpeg "
        description: "customized a pie pan with a recipe for your lover this christmas!!",
        price: "$40.00"  
        auth_id: 1
      },

      6: {
        id: 6,
        name: "personalized moon and stars",
        img_url : "assets/images/cust-moon.jpeg"
        description: "handcraft some moon and stars from the following designs in the dropdown list!!",
        price: "$10.00"  
        auth_id: 2
       }
    },

   Reviews: {
      10: {
        id: 10,
        body: "I bought this necklace for my boyfriend and he LOVED it",
        product_id: 4 
        author_Id: 2,

        },
      11: {
        id: 11,
        body: "Bought this for my daughter in Alaska, now every time she looks at the moon, she remembers me",
        product_id: 6, 
        author_Id: 1,
      },
      12: {
        id: 12,
        body: "Not a fan, the minute we put this in the oven sparks were everywhere",
        product_id: 5, 
        author_Id: 2,
      }
      },
  },

  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["fill in all valid fields"],
  },
  session: { currentUserId: 2 }
}```
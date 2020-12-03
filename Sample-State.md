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
        imgUrl : "assets/images/charm-necklace "
        description: "customizable gold necklace with users initials,
        price: "$20.00"  
        sellerId: 1
        buyerId: 2

     
      },
      5: {
        id: 5,
        name: "oven safe pie pan with lovers hand written recipe",
        imgUrl : "assets/images/oven-safe-pan.jpeg "
        description: "customized a pie pan with a recipe for your lover this christmas!!",
        price: "$40.00"  
        sellerId: 1
        buyerId: 3
      },

      6: {
        id: 6,
        name: "personalized moon and stars",
        imgUrl : "assets/images/cust-moon.jpeg"
        description: "handcraft some moon and stars from the following designs in the dropdown list!!",
        price: "$10.00"  
        sellerId: 2
        buyerId: 1
       }
 7: {
        id: 7,
        name: "Superhero Comic Book Personalized",
        imgUrl : "assets/images/comic-personalized.jpeg"
        description: "Personalized super comic book of you and your significant other, or even a best friend",
        price: "$90.00"  
        sellerId: 3
        buyerId: 2
       }

  8: {
        id: 8,
        name: "Personalized Pop Art Mug",
        imgUrl : "assets/images/pop-goes-the-world.jpeg"
        description: "A classy mug honoring pop culture and diversities",
        price: "$15.00"  
        authId: 3
       }
    },

   Reviews: {
      10: {
        id: 10,
        body: "I bought this necklace for my boyfriend and he LOVED it",
        productId: 4 
        reviewerId: 2,

        },
      11: {
        id: 11,
        body: "Bought this for my daughter in Alaska, now every time she looks at the moon, she remembers me",
        productId: 6, 
        reviewerId: 1,
      },
      12: {
        id: 12,
        body: "Not a fan, the minute we put this in the oven sparks were everywhere",
        productId: 5, 
        reviewerId: 2,
      },

     13: {
        id: 13,
        body: "Bought this for my significant other and I's anniversary. A little cheesy, but definitely brought laughs and tears",
        productId: 7, 
        reviewerId: 1,
        },

     14: {
        id: 14,
        body: "The creativity behind this is great; however, when I bought this I saw a piece of gum on it. Definitely not impressed",
        productId: 8, 
        reviewerId: 2,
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
}
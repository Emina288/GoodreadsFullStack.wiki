{ 
   ### entities: {
   #### users: {
      1: {
        id: 1,
        name: "John",
        email: "john.jonny@yahoo.com",
      },
      2: {
        id: 2,
        name: "Anna Smith",
        email: "annys@yahoo.com",  
      },
      3: {
        id: 3,
        name: "Emily Jones",
        email: "jonese@yahoo.com",
      }
    },
    #### books: {
      1: {
        id: 1,
        title: "Hideaway",
        description: "Caitlyn Sullivan, a daughter of Hollywood royalty, was already a star at ten,but still loved to play 
                     hide-and-seek with her cousins at the family home in Big Sur. It was during one of those games that 
                     she disappeared.",
        author_id: 4, 
      },
      2: {
         id: 2,
        title: "Vision in White",
        description: "After years of throwing make-believe weddings in the backyard, flowers, photography, desserts, and 
                     details are what these women do best: a guaranteed perfect, beautiful day full of memories to last 
                     the rest of your life.",
        author_id: 4, 
      }
      3: {
       id: 3,
       title: "Simon the Fiddler", 
       description: "In March 1865, the long and bitter War between the States is winding down. Till now, twenty-three- 
                    year-old Simon Boudlin has evaded military duty thanks to his slight stature, youthful appearance, and 
                    utter lack of compunction about bending the truth. But following a barroom brawl in Victoria, Texas, 
                    Simon finds himself conscripted, however belatedly, into the Confederate Army. Luckily his talent with 
                    a fiddle gets him a comparatively easy position in a regimental band.",
       author_id: 5 
     }
   },
    #### bookshelves: {
        8: {
         id: 8
         title: "Sad",
         user_id: 1,
        },
         9: {
          id: 9
          title: "Romantic",
          user_id: 2,
         },
         10: {
          id: 10
          title: "Mysterious",
          user_id: 2,
         }
   },
   #### reviews_and_ratings: {
          15: {
            id: 15,
            book_id: 1,
            user_id: 3,
            body: "The best book I have read in years, it keep mine attending all the way!",
            rating: 5,
          },
          16: {
            id: 16,
            book_id: 3, 
            user_id: 2,
            body: "I was expecting so much more, it's really unlike her."
            rating: 2,
          },
           17: {
            id: 17,
            book_id: 2, 
            user_id: 3,
            body: "Not bad, I feel like the ending was kinda cheesy but definitely worth your while.",
            rating: 4,
          }
   },

   #### authors: {
         78: {
           id: 78,
           name: Paulette Jiles,
           bio: "Paulette Jiles is an American poet and novelist. Born in Salem, Missouri, she was educated at the 
                University of Missouri with a degree in Romance Lanugages. Jiles lives in the Texas Hill Country on a 
                small ranch.",
          },
         79: {
           id: 79,
           name: Nora Roberts,
           bio: "Nora Roberts is the #1 New York Times bestselling author of more than 200 novels, including Come Sundown, 
                The Obsession, The Liar, and coming in December 2017, Year One -- the first book in The Chronicles of The 
                One.",
          },
          80: {
           id: 80,
           name: Natalie Jenner,
           bio: "Natalie Jenner was born in England and emigrated to Canada as a young child. She obtained her B.A.and her 
                LL.B. from the University of Toronto, where she was the 1990 Gold Medalist in English Literature at St. 
                Michael's College, and was Called to the Bar of Ontario in 1995.",
          }
   }
},
 ###  ui: {
    loading: true
  },
 ###  errors: {
          loggin: ["Sorry, that email or password isn't right. You can reset your password."]
  },
  ### session:
           session: { currentUser: 1 }
}


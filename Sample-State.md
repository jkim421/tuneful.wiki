# Sample State
```javascript
{
  entities: {
    artists: {
      13: {
        id: 13,
        user_id: 1,
        name: "The Bleating Edge",
        bio: "Hailing from the frothy northern coast of Scotland, The Bleating Edge delivers a synth-based softcore post-punk acoustic apocalypse.",
        location: "Scotland",
        picture_url: "assets/the_bleating_edge.png",
        album_ids: [26, 27, 35]
      }
    },
    albums: {
      26: {
        id: 26,
        name: "Haggard Days",
        genres: [ 1, 12 ],
        release_date: "April 10, 2018",
        description: "A new sound inspired by a dream about Stonehenge",
        cover_url: "assets/haggard_days.png",
        downloadable: true,
        song_ids: [78, 79, 80, 81]
      },
      27: {
        id: 27,
        name: "Glass Gao",
        release_date: "December 5, 2016",
        cover_url: "assets/glass_gao.png"
      },
      35: {
        id: 35,
        name: "BlackBeanSoup at 3AM",
        release_date: "August 30, 2013",
        cover_url: "assets/blackbeansoup_at_3am.png"
      }
    },
    songs: {
      78: {
        id: 78,
        name: "Petrichor",
        track_number: 1,
        stream_url: "aws/petrichor_tbe.mp3"
      },
      79: {
        id: 79,
        name: "An Idiot at Dawn",
        track_number: 2,
        stream_url: "aws/an-idiot-at-dawn_tbe.mp3"
      },
      80: {
        id: 80,
        name: "Hot Dog Juice",
        track_number: 3,
        stream_url: "aws/hot-dog-juice_tbe.mp3"
      },
      81: {
        id: 81,
        name: "Last Minute Hero",
        track_number: 4,
        stream_url: "aws/last-minute-hero_tbe.mp3"
      }
    },
    users: {
      1: {
        id: 1,
        username: "jkim21",
        followed_artist_ids: [2, 17, 23],
        collection_album_ids: [4, 21, 19]
      },
      7: {
        id: 7,
        username: "tbd1991",
        followed_artist_ids: [13, 8, 26, 17],
        collection_album_ids: [26, 35, 15]
      },
      13: {
        id: 13,
        username: "ricksteves",
        followed_artist_ids: [13, 21, 2, 30],
        collection_album_ids: [26, 18, 15]
      }
    },
    album_comments: {
      51: {
        id: 51,
        user_id: 7,
        body: "good stuff"
      },
      37: {
        id: 37,
        user_id: 13,
        body: "reminds me of my trip to glasgow"
      }
    }
  },
  ui: {
    loading: false
  },
  errors: {
    login: ["Incorrect login credentials"],
    album_comment: ["Body can't be empty"]
  },
  session: { currentUserId: 1 }
}
```

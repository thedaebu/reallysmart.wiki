<pre>
{
  entities: {
     users: {
      1: {
        id: 1,
        username: "thedaebu", 
      },
      2: {
        id: 2,
        username: "reallysmart", 
      }, 
    },
    tracks: {
      1: {
        id: 1,
        title: "El Chapo",
        lyrics: "Skrillex           
                 Bangladesh
                 I am the God (God, God, God)
                 (God, God, God, God)...",
        artist: "The Game",
        artwork_url: "www.thegame.com/elchapo.jpg",
      },
      2: {    
        id: 2,
        title: "Selene",
        lyrics: "She's taken over
                She's making me want your body closer
                Having a little trouble staying sober
                And she's got us all under her trance...",
        artist: "Niki",
        artwork_url: "www.niki.com/selene.jpg",
        annotations: {
          1: {
            id: 1,
            body: "This means that there is something going on with Selene", 
            upvote_count: 2,            
            annotator_id: 1,
            track_id: 2,
            start_index: 5,
            end_index: 10,
            upvotedByCurrentUser: true,
            comments: {
              1: {
                id: 1,
                body: "this is really smart", 
                upvote_count: 0,
                commenter_id: 2,
                commentable_id: 1,
                commentable_type: 'annotation',
                upvotedByCurrentUser: false,
              },
            },
          },
        },
        comments: {
          1: {
            id: 2,
            body: "I love this song!"
            upvote_count: 1,
            commenter_id: 1,
            commentable_id: 2,
            commentable_type: 'track',
            upvotedByCurrentUser: true,
          },
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    annotationForm: ["Annotation body cannot be blank"],
    commentForm: {"Comment body cannot be blank"],
  },
  session: { currentUserId: 3 }
}
</pre>
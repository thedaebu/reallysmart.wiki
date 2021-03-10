<pre>
{
  entities: {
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
      },
    },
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
    annotations: {
      1: {
        id: 1,
        body: "This means that there is something going on with Selene", 
        annotator_id: 1,
        track_id: 2,
      },
    },
    comments: {
      1: {
        id: 1,
        body: "this is really smart", 
        commenter_id: 2,
        annotation_id: 1,
        track_id: "",
      },
    },
    upvotes: {
      1: {
        id: 1,
        upvoter_id: 1, 
        comment_id: 1,
        track_id: "",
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
    commentForm: {"Comment body cannot be black"],
  },
  session: { currentUserId: 16 }
}
</pre>
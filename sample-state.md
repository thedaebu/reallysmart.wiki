<pre>
{
  entities: {
     users: {
      1: {
        id: 1,
        username: "reallysmart", 
      },
      2: {
        id: 2,
        username: "notsosmart", 
      }, 
    },
    tracks: {
      1: {
        id: 1,
        title: "Blue",
        body: "[Chorus: Gaeko & Crush]
              하늘은 blue (oh yeah yeah)..."
        artist: "Dynamic Duo",
        artwork_url: "www.dynamicduo.com/blue.jpg",
        annotation_ids: [],
        comment_ids: []
      },
      2: {    
        id: 2,
        title: "Selene",
        body: "She's taken over
              She's making me want your body closer...",
        artist: "Niki",
        artwork_url: "www.niki.com/selene.jpg",
        annotation_ids: [1],
        comment_ids: [1]
      },
    },
    annotations: {
      1: {
        id: 1,
        body: "This means that there is something going on with Selene",            
        annotator_id: 1,
        annotator: "reallysmart"
        track_id: 2,
        start_index: 5,
        end_index: 10,
        comment_ids: [1],
        upvote_count: 2, 
        upvotedByCurrentUser: true,
    },
    comments: {
      1: {
        id: 1,
        body: "this is really smart", 
        upvote_count: 0,
        commenter_id: 1,
        commenter: "thedaebu"
        commentable_id: 1,
        upvotedByCurrentUser: false,
      },
      2: {
        id: 2,
        body: "I love this song!"
        upvote_count: 1,
        commenter_id: 1,
        commenter: "reallysmart"
        commentable_id: 2,
        upvotedByCurrentUser: true,
      },
    },
  },
  modal: true/false
  errors: {
    sessionErrors: ["Incorrect username/password combination"],
    annotationErrors: ["Annotation body cannot be blank"],
    commentErrors: {"Comment body cannot be blank"],
  },
  session: { id: 3 }
}
</pre>
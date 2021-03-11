<h1>Backend Routes</h1>
<h3><code>users</code></h3>
  <ul>
    <li><code>POST /api/users</code> - sign up route</li>
  </ul>
<h3><code>session</code></h3>
  <ul>
    <li><code>GET /api/session</code> - log in route</li>
    <li><code>POST /api/session</code> - log out route</li>
  </ul>
<h3><code>tracks</code></h3>
  <ul>
    <li><code>GET /api/tracks</code> - tracks index route/home page</li>
    <li><code>GET /api/tracks/:id</code> - individual track show route</li>
  </ul>
<h3><code>annotations</code></h3>
  <ul>
    <li><code>GET /api/annotations/:id</code> - individual annotation show route</li>
    <li><code>POST /api/annotations</code> - annotation create route</li>
    <li><code>DELETE /api/annotations/:id</code> - individual annotation destroy route</li>
  </ul>
<h3><code>comments</code></h3>
  <ul>
    <li><code>GET /api/comments/:id</code> - individual comment show route</li>
    <li><code>POST /api/comments</code> - comment create route</li>
    <li><code>DELETE /api/comments/:id</code> - individual comment destroy route</li>
  </ul>
<h3><code>upvotes</code></h3>
  <ul>
    <li><code>GET /api/upvotes/:id</code> - individual upvote show route</li>
    <li><code>POST /api/upvotes</code> - upvote create route</li>
    <li><code>DELETE /api/upvotes/:id</code> - individual upvote destroy route</li>
  <ul>
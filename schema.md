<h1>Postgres Database Schema</h1>
<h2>users</h2>

|   column name   | date type | details                            |
|:---------------:|-----------|------------------------------------|
|        id       | integer   | null: false, primary key           |
|     username    | string    | null: false, unique: true, indexed |
| password_digest | string    | null: false                        |
|  session_token  | string    | null: false, unique: true, indexed |
|    created_at   | datetime  | null: false                        |
|    updated_at   | datetime  | null: false                        |

<ul>
  <li>index on <code>:username, unique: true</code></li>
  <li>index on <code>:session_token, unique: true</code></li>
</ul>


<h2>tracks</h2>

| column name | date type | details                  |
|:-----------:|-----------|--------------------------|
|      id     | integer   | null: false, primary key |
|    title    | string    | null: false              |
|    lyrics   | text      | null: false              |
|    artist   | string    | null: false              |
| artwork_path| string    | null: false              |
|  created_at | datetime  | null: false              |
|  updated_at | datetime  | null: false              |

<h2>annotations</h2>

|  column name | date type | details                           |
|:------------:|-----------|-----------------------------------|
|      id      | integer   | null: false, primary key          |
|     body     | text      | null: false                       |
| annotator_id | integer   | null: false, indexed, foreign key |
|   track_id   | integer   | null: false, indexed, foreign key |
|  start_index | integer   | null: false                       |
|  end_index   | integer   | null: false                       |
|  created_at  | datetime  | null: false                       |
|  updated_at  | datetime  | null: false                       |

<ul>
  <li><code>annotator_id</code> references the <code>users</code> table</li>
  <li><code>track_id</code> references the <code>tracks</code> table</li>
  <li>index on <code>annotator_id</code></li>
  <li>index on <code>track_id</code></li>
</ul>

<h2>comments</h2>

|  column name   | date type | details                           |
|:--------------:|-----------|-----------------------------------|
|       id       | integer   | null: false, primary key          |
|      body      | text      | null: false                       |
|  commenter_id  | integer   | null: false, indexed, foreign key |
| commentable_id | integer   | null: false, indexed, foreign key |
|commentable_type| string    | null: false,                      |
|   created_at   | datetime  | null: false                       |
|   updated_at   | datetime  | null: false                       |

<ul>
  <li><code>commenter_id</code> references the <code>users</code> table</li>
  <li><code>commentable_id</code> references the <code>tracks</code> table or the <code>comments</code> table from polymorphic associations</li>
  <li>index on <code>commenter_id</code></li>
  <li>index on <code>commentable_id</code></li>
</ul>

<h2>upvotes</h2>

|  column name  | date type | details                           |
|:-------------:|-----------|-----------------------------------|
|       id      | integer   | null: false, primary key          |
|   upvoter_id  | integer   | null: false, indexed, foreign key |
| upvoteable_id | integer   | null: false, indexed, foreign key |
|upvoteable_type| string    | null: false                       |
|   created_at  | datetime  | null: false                       |
|   updated_at  | datetime  | null: false                       |

<ul>
  <li><code>upvoter_id</code> references the <code>users</code> table</li>
  <li><code>upvotable_id</code> references the <code>annotations</code> table or the <code>comments</code> table from polymorphic associations</li>
  <li>index on <code>upvotable_type, inclusion: ['annotation', comment']</code></li>
  <li>index on <code>[upvoteable_id, upvoter_id], unique: true</code></li>
</ul>

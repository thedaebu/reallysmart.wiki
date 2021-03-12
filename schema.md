<h1>Postgres Database Schema</h1>
<h2>users</h2>

notes: maybe have 2 joins tables for annotation comments and track comments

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
</ul>


<h2>tracks</h2>

| column name | date type | details                  |
|:-----------:|-----------|--------------------------|
|      id     | integer   | null: false, primary key |
|    title    | string    | null: false              |
|    lyrics   | text      | null: false              |
|    artist   | string    | null: false              |
| artwork_url | string    | null: false              |
|  created_at | datetime  | null: false              |
|  updated_at | datetime  | null: false              |

<h2>annotations</h2>

|  column name | date type | details                  |
|:------------:|-----------|--------------------------|
|      id      | integer   | null: false, primary key |
|     body     | string    | null: false              |
| annotator_id | integer   | null: false              |
|   track_id   | integer   | null: false              |
|  created_at  | datetime  | null: false              |
|  updated_at  | datetime  | null: false              |

<h2>comments</h2>

|  column name  | date type | details                  |
|:-------------:|-----------|--------------------------|
|       id      | integer   | null: false, primary key |
|      body     | text      | null: false              |
|  commenter_id | integer   | null: false              |
| annotation_id | integer   |                          |
|    track_id   | integer   |                          |
|   created_at  | datetime  | null: false              |
|   updated_at  | datetime  | null: false              |

<h2>upvotes</h2>

|  column name  | date type | details                  |
|:-------------:|-----------|--------------------------|
|       id      | integer   | null: false, primary key |
|   upvoter_id  | integer   | null: false, foreign key |
|    track_id   | integer   |                          |
| annotation_id | integer   |                          |
|   created_at  | datetime  | null: false              |
|   updated_at  | datetime  | null: false              |

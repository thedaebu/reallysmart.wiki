<h1>Postgres Database Schema</h1>
<h2>users</h2>

|   column name   | date type | details                            |
|:---------------:|-----------|------------------------------------|
|        id       | integer   | null: false, primary key           |
|     username    | string    | null: false, unique: true, indexed |
| password_digest | string    | null :false                        |
|  session_token  | string    | null :false, unique: true, indexed |
|    created_at   | datetime  | null :false                        |
|    updated_at   | datetime  | null :false                        |

<ul>
  <li>index on <code>:username, unique: true</code></li>
<ul>

## How would you simplify/refactor following component?

```tsx
import React, { useState, useEffect, useMemo } from "react";
import UserCard from "./UserCard";
import { fetchUsers } from "./api";

type User = {
  id: number;
  name: string;
  email: string;
  birthDate?: string;
};

const UserList: React.FC = () => {
  const [users, setUsers] = useState<User[]>([]);
  const [searchTerm, setSearchTerm] = useState("");
  const [filteredUsers, setFilteredUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    setLoading(true);
    fetchUsers()
      .then((data) => {
        setUsers(data);
        setFilteredUsers(data);
      })
      .catch((error) => console.error("Error fetching users:", error));
  }, []);

  useEffect(() => {
    setFilteredUsers(
      users.filter((user) =>
        user.name.toLowerCase().includes(searchTerm.toLowerCase())
      )
    );
  }, [searchTerm, users]);

  return (
    <div>
      <h1>User List</h1>
      <input
        type="text"
        placeholder="Search users..."
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
      />
      {loading ? (
        <p>Loading...</p>
      ) : (
        <ul>
          {filteredUsers.map((user) => (
            <UserCard key={user.id} user={user} />
          ))}
        </ul>
      )}
    </div>
  );
};

export default UserList;
```

## React

- What are the use cases for the context? (when to use/avoid)?
- What useMemo/useCallback serves for and when to apply?
- Let's imagine we have pretty bit component nesting (5 levels)
  - what techniques would you use to pass the data from the level 1 component to the 5th level-nesting component

## Apollo Client/Graphql

- What benefits/disadvantages can you think when working with graphql compared to classic REST approach
- Have you worked with Apollo Client? What do you like/dislike it for?
- What fragments are and their purpose?
- What `__typename` field serve for?
- How Apollo Client cache works?
- Could you share any best practices?

## System design

How would you implement the following UI.
What potential issues/bottlenecks can you identify with these components
How would you solve these issues.

#### List View

![List View](./public/list-view.png)

#### Kanban View

![Kanban View](./public/kanban.png)

https://excalidraw.com/

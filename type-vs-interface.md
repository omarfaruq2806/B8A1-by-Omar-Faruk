# Type vs Interface in TypeScript

In TypeScript, there are two options for defining types:

1. `type`
2. `interface`

When do we use `type` or `interface`?

The answer is: It depends on the cases and advantages.

The `type` keyword is used to define the shape of data like string, boolean, number, or other types in TypeScript.

Type aliases don't define new types; they provide an alternative name for existing types. Type aliases are created using the `type` keyword.

## Interface

In TypeScript, an interface is used for defining the shape of objects. Example:

```ts
interface Client {
  name: string;
  address: string;
}
```

We can also use `type` instead of `interface`, like:

```ts
type Client = {
  name: string;
  address: string;
};
```

## Core Differences Between Types and Interfaces

Normally, we can use either `type` or `interface`. But there are differences between these two keywords. For example:

```ts
type Name = string;

interface Name {
  name: string;
}
```

Using `type`, we can create the shape of objects, unions, intersections, primitives, and tuples. But `interface` is designed specifically for defining object shapes.

```ts
type User = {
  age: number;
  name: string;
  phone: number;
};
```

```ts
interface User {
  age: number;
  name: string;
  phone: number;
}
```

An interface can extend and inherit from other interfaces by using the `extends` keyword. But `type` uses `&` to combine multiple types.

```ts
interface User {
  name: string;
}

interface User {
  age: number; // Automatically merges with the User interface above
}

interface Admin extends User {
  role: "admin" | "editor";
}
```

`interface` supports declaring multiple interfaces with the same name and automatically merges them into one, but `type` aliases don't support this.

**Example:**

```ts
interface User {
  name: string;
}

interface User {
  age: number;
}

const user: User = {
  name: "Rahim",
  age: 25,
};
```

Both interfaces are automatically merged into one.

But `type` aliases don't support declaration merging.

```ts
type User = {
  name: string;
};

// Error: Duplicate identifier 'User'

type User = {
  age: number;
};
```

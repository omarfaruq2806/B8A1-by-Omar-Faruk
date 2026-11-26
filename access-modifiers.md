# Access Modifiers in TypeScript

In TypeScript, access modifiers control the accessibility of class members. They define how class members can be accessed from outside the class and its subclasses.

TypeScript provides 4 main access modifiers:

### 1. Readonly

By using this, a variable or property in TypeScript can only be assigned a value during initialization or within the constructor of a class.

**Example:**

```ts
class User {
  readonly name: string;

  constructor(name: string) {
    this.name = name;
  }
}

const user = new User("Omar");

console.log(user.name); // Omar

// user.name = "Rahim"; // Error: Cannot assign to readonly property
```

### 2. Public

It is the default modifier. It can be accessed from anywhere.

**Example:**

```ts
class User {
  public name: string;

  constructor(name: string) {
    this.name = name;
  }
}

const user = new User("Omar");

console.log(user.name); // Omar
```

### 3. Private

It can only be accessed inside the class where it is defined.

**Example:**

```ts
class User {
  private password: string = "12345";

  getPassword() {
    return this.password;
  }
}

const user = new User();

console.log(user.getPassword()); // 12345

// console.log(user.password); // Error: Private property
```

### 4. Protected

It can be accessed inside the class and its subclasses.

**Example:**

```ts
class User {
  protected name: string = "Omar";
}

class Admin extends User {
  getName() {
    return this.name;
  }
}

const admin = new Admin();

console.log(admin.getName()); // Omar

// console.log(admin.name); // Error: Protected property
```

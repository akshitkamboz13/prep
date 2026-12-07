# Technical Skills (Detailed Interview Prep)

---

## 1. Languages

### **JavaScript & TypeScript (In-Depth & Simple)**

#### 1. JavaScript vs TypeScript
Think of **JavaScript** as driving a car with no dashboard warnings—you only find out something is broken when the car crashes (at runtime). **TypeScript** adds a dashboard that warns you *before* you even start driving (at compile time).

| Concept | JavaScript | TypeScript |
| :--- | :--- | :--- |
| **Typing** | Dynamic (types checked when code runs) | Static (types checked before code runs) |
| **Errors** | Found at runtime (by users/tests) | Found in your editor while typing |
| **Compiles?** | Runs directly in browser/Node | Compiles down to plain JavaScript |
| **Use Case** | Quick scripts, browser extensions (`No CC`) | Production apps (`Si4k AI`, `Si4k Search`) |

---

#### 2. Variables: `var` vs `let` vs `const`
| Keyword | Scope | Can Reassign? | Hoisted? |
| :--- | :--- | :--- | :--- |
| `var` | Function-scoped | Yes | Yes (initialized as `undefined`) |
| `let` | Block-scoped (`{ }`) | Yes | Yes, but in **TDZ** (throws error if used early) |
| `const` | Block-scoped (`{ }`) | No (reference is fixed) | Yes, but in **TDZ** |

- **Hoisting:** JS moves declarations to the top of their scope before running code.
- **TDZ (Temporal Dead Zone):** The time between entering a block and the `let`/`const` line. Accessing it there throws a `ReferenceError`.
- **Rule of thumb:** Always use `const` by default; use `let` only if you need to reassign; never use `var`.

---

#### 3. Data Types, `==` vs `===`, and References
- **Primitives (copied by value):** `string`, `number`, `boolean`, `undefined`, `null`, `symbol`, `bigint`.
- **Objects / Arrays (copied by reference):** `{ a: 1 }`, `[1, 2]`. If `b = a`, changing `b.a` also changes `a.a`! Use spread `{ ...a }` for a shallow copy.
- **`==` vs `===`:**
  - `==` (Loose): Converts types first (`"5" == 5` → `true`). Avoid it.
  - `===` (Strict): Checks **value AND type** (`"5" === 5` → `false`). Always use this.
- **Falsy values (only 6 in JS):** `false`, `0`, `""` (empty string), `null`, `undefined`, `NaN`. Everything else is truthy.

---

#### 4. Functions, Arrow Functions & `this`
- **Normal function:** Has its own `this` based on *who called it* (`user.sayHi()` → `this` is `user`).
- **Arrow function (`() => {}`):** Does **not** have its own `this`—it borrows `this` from the surrounding code. Great for callbacks and React, bad for object methods.

---

#### 5. Closures (Super Simple)
A **closure** is when an inner function remembers variables from its outer function, *even after the outer function has finished running*.
```js
function makeCounter() {
  let count = 0; // remembered by the inner function
  return function () {
    count++;
    return count;
  };
}
const counter = makeCounter();
counter(); // 1
counter(); // 2
```
**Why it matters:** Used for private variables, factory functions, and React hooks (`useState`).

---

#### 6. Async JS: Promises, `async/await` & Event Loop
JS is **single-threaded** (does one thing at a time). To avoid freezing the page during slow tasks (API calls, timers), it delegates them and uses the **Event Loop**:

```text
Call Stack (sync code runs first)
   │
   ▼ (async call like fetch / setTimeout)
Web APIs / Node APIs (runs in background)
   │
   ├──► Microtask Queue (Promises, async/await)  ──► Runs FIRST after Call Stack is empty
   │
   └──► Macrotask Queue (setTimeout, setInterval) ──► Runs AFTER Microtasks
```
- **Promise States:** `pending` → `fulfilled` (`.then()`) or `rejected` (`.catch()`).
- **`async/await`:** Cleaner syntax over Promises. Always wrap `await` in `try { ... } catch (err) { ... }` to handle errors.

---

#### 7. Must-Know Array Methods
| Method | What It Does | Returns |
| :--- | :--- | :--- |
| `.map(fn)` | Transforms every item | New array (same length) |
| `.filter(fn)` | Keeps items that pass a condition | New array (smaller/equal) |
| `.reduce(fn, init)` | Combines all items into one value (sum, object, etc.) | Single value |
| `.find(fn)` | Finds the **first** matching item | Item or `undefined` |

---

#### 8. Debounce vs Throttle (Used in `No CC`)
| Technique | How It Works | Example |
| :--- | :--- | :--- |
| **Debounce** | Waits until user/DOM stops triggering for `X` ms, then runs once | Search bar autocomplete, `MutationObserver` |
| **Throttle** | Runs at most once every `X` ms, even if triggered continuously | Scroll events, window resize |

---

#### 9. TypeScript Deep Dive
- **`interface` vs `type`:**
  | Feature | `interface` | `type` |
  | :--- | :--- | :--- |
  | **Object shapes** | Yes (primary use) | Yes |
  | **Unions / Primitives** | No | Yes (`type ID = string \| number`) |
  | **Extending** | `extends` | `&` (intersection) |
  | **Declaration merging** | Yes | No |

- **`any` vs `unknown` vs `never`:**
  - `any`: Turns off TypeScript completely (unsafe).
  - `unknown`: Safe version of `any`—you must check the type (`if (typeof x === "string")`) before using it.
  - `never`: A function that never returns (e.g., always throws an error or infinite loop).

- **Generics (`<T>`):** Reusable type placeholders so a function works with *any* type while staying type-safe:
  ```ts
  function wrap<T>(value: T): T[] { return [value]; }
  wrap<string>("hi"); // string[]
  ```

- **Utility Types (Interview Favorites):**
  - `Partial<User>`: Makes all fields optional (great for `PATCH` updates).
  - `Required<User>`: Makes all fields required.
  - `Pick<User, "id" | "name">`: Keeps only selected fields.
  - `Omit<User, "password">`: Removes sensitive/unwanted fields.
  - `Record<string, number>`: An object with `string` keys and `number` values.

---

### **Python (In-Depth & Beginner-Friendly)**
Python is loved for its clean, English-like syntax. It is dynamically typed, interpreted, and used heavily in **AI/ML, data analysis (`Data_Analyst_App` with Pandas), and backends (Flask/FastAPI)**.

#### 1. Virtual Environments (`venv`) & `pip`
- **`venv`:** An isolated folder for a project's packages so Project A's library versions don't break Project B.
- **Workflow:** `python -m venv .venv` → activate it → `pip install -r requirements.txt`.

#### 2. Core Data Structures (Must-Know)
| Data Structure | Syntax | Ordered? | Mutable (Editable)? | Duplicates? | Lookup Speed | When to Use |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`list`** | `[1, 2, 3]` | Yes | Yes | Yes | $O(n)$ | Ordered collection that changes |
| **`tuple`** | `(1, 2, 3)` | Yes | **No** | Yes | $O(n)$ | Fixed data (coordinates, config) |
| **`set`** | `{1, 2, 3}` | No | Yes | **No** | $O(1)$ | Remove duplicates, fast membership check (`x in s`) |
| **`dict`** | `{"a": 1}` | Yes (3.7+) | Yes | Keys: **No** | $O(1)$ | Key-value pairs (JSON-like) |

#### 3. List & Dict Comprehensions (1-Line Loops)
```python
# List comprehension
squares = [x * x for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0] # [0, 2, 4, 6, 8]

# Dict comprehension
word_len = {w: len(w) for w in ["hi", "cat"]} # {"hi": 2, "cat": 3}
```

#### 4. Functions: `*args`, `**kwargs`, and `lambda`
- **`*args`:** Accepts any number of positional arguments as a `tuple`.
- **`**kwargs`:** Accepts any number of keyword arguments (`key=val`) as a `dict`.
- **`lambda`:** A small 1-line anonymous function: `add = lambda a, b: a + b`.

#### 5. Generators (`yield`) — Memory Saver
Instead of building and storing 1 million items in RAM at once, `yield` produces **one item at a time** on demand:
```python
def count_up(n):
    for i in range(n):
        yield i  # pauses here and returns i, resumes next time
```

#### 6. Decorators (`@app.route`)
A **decorator** is a function that wraps another function to add extra behavior (logging, auth checks, URL routing) without modifying the original function's code.

#### 7. OOP in Python (`class`, `__init__`, `self`)
- **`__init__`:** Constructor method that runs automatically when you create an object.
- **`self`:** Refers to the current object instance (like `this` in JS/Java).
```python
class User:
    def __init__(self, name):
        self.name = name
    def greet(self):
        return f"Hi, {self.name}"
```

#### 8. Error Handling (`try / except / finally`)
- `try`: Code that might fail.
- `except Exception as e`: Runs if an error happens.
- `finally`: **Always** runs (great for closing files or DB connections).

#### 9. Shallow vs Deep Copy
- `copy.copy(obj)`: Copies only the outer list/dict (nested items still share references with the original).
- `copy.deepcopy(obj)`: Copies everything recursively (100% independent).

#### 10. GIL (Global Interpreter Lock)
Only **one thread** executes Python bytecode at a time per process.
- **CPU-bound tasks** (heavy math/data crunching) → use **`multiprocessing`** (multiple processes).
- **I/O-bound tasks** (waiting on APIs, DBs, files) → use **`asyncio`** or **threads**.

---

### **Java (In-Depth & Beginner-Friendly)**
Java is a strictly typed, object-oriented language: *"Write once, run anywhere"*—meaning your compiled code runs on Windows, Mac, or Linux without rewriting it.

#### 1. How Java Runs & JDK vs JRE vs JVM
```text
Your Code (.java) ──► javac (Compiler) ──► Bytecode (.class) ──► JVM (Runs on any OS)
```
| Component | What It Is | Who Needs It? |
| :--- | :--- | :--- |
| **JVM** (Java Virtual Machine) | Engine that runs `.class` bytecode & handles Garbage Collection | Everyone running Java |
| **JRE** (Java Runtime Env) | JVM + standard libraries (`java.util`, etc.) | Users just *running* Java apps |
| **JDK** (Java Dev Kit) | JRE + compiler (`javac`) + debugger | Developers *writing* Java code |

---

#### 2. Data Types & `==` vs `.equals()`
- **Primitives (8 total, stored directly in stack):** `int`, `long`, `double`, `float`, `boolean`, `char`, `byte`, `short`.
- **Objects (stored in heap):** `String`, `ArrayList`, custom classes.
- **`==` vs `.equals()` (Classic Interview Question):**
  - `==` compares **memory addresses** (do they point to the exact same object?).
  - `.equals()` compares **actual values** (do both `String`s say `"Akshit"`?). Always use `.equals()` for Strings!

---

#### 3. The 4 Pillars of OOP (With Simple Examples)
1. **Encapsulation (Data Hiding):** Keep fields `private` and control access via `public` getters/setters.
2. **Inheritance (Code Reuse):** A child class inherits from a parent class using `extends` (`class Dog extends Animal`).
3. **Polymorphism (Many Forms):**
   - **Overloading (Compile-time):** Same method name, different parameters (`add(int a, int b)` vs `add(double a, double b)`).
   - **Overriding (Runtime):** Child class replaces parent's method (`@Override void sound()`).
4. **Abstraction (Hide Complexity):** Show *what* an object does, hide *how* it does it (`abstract class` or `interface`).

#### `abstract class` vs `interface`
| Feature | `abstract class` | `interface` |
| :--- | :--- | :--- |
| **Constructors & State** | Can have constructors & normal fields | No constructors; constants (`public static final`) only |
| **Inheritance** | A class can `extends` only **1** abstract class | A class can `implements` **many** interfaces |
| **When to Use** | "is-a" base template (e.g., `Animal`) | "can-do" capability (e.g., `Flyable`, `Serializable`) |

---

#### 4. `String` vs `StringBuilder` vs `StringBuffer`
| Class | Mutable (Editable)? | Thread-Safe? | Best For |
| :--- | :--- | :--- | :--- |
| **`String`** | **No** (creates new object on `+`) | Yes | Normal text, constants |
| **`StringBuilder`** | **Yes** | No (faster) | Building strings inside loops |
| **`StringBuffer`** | **Yes** | **Yes** (synchronized) | Multi-threaded string building |

---

#### 5. Collections Framework (Must-Know)
| Collection | Order? | Duplicates? | Lookup Speed | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **`ArrayList`** | Insertion order | Yes | $O(1)$ by index | Fast reading, dynamic array |
| **`LinkedList`** | Insertion order | Yes | $O(n)$ | Frequent insert/delete at ends |
| **`HashSet`** | No | **No** | $O(1)$ | Unique items only |
| **`HashMap`** | No | Keys: **No** | $O(1)$ | Key-value pairs (`userId -> User`) |

---

#### 6. Exception Handling (`try / catch / finally`)
- **Checked Exceptions** (e.g., `IOException`): Compiler *forces* you to handle them (`try/catch` or `throws`).
- **Unchecked Exceptions** (e.g., `NullPointerException`, `ArithmeticException`): Happen at runtime due to bugs.
- **`finally` block:** Always runs (even if an exception occurs)—used to close files or DB connections.

---

#### 7. Quick Keywords Cheat Sheet
- **`static`:** Belongs to the *class* itself, not an instance (e.g., `Math.max()`, `public static void main`).
- **`final`:** Constant variable (cannot reassign), method cannot be overridden, class cannot be inherited.
- **`this` vs `super`:** `this` refers to the current object; `super` refers to the parent class.

---

### **SQL (In-Depth & Beginner-Friendly)**
SQL (Structured Query Language) talks to **relational databases**—think of them as Excel spreadsheets (tables) linked together by IDs.

#### 1. Keys (How Tables Connect)
| Key Type | What It Does | Example |
| :--- | :--- | :--- |
| **Primary Key (PK)** | Uniquely identifies every row (cannot be `NULL` or duplicate) | `user_id` in `Users` |
| **Foreign Key (FK)** | Links a row in one table to a Primary Key in another | `user_id` in `Orders` |
| **Unique Key** | Ensures all values in a column are different (allows 1 `NULL`) | `email` |

---

#### 2. SQL Command Categories
| Category | Purpose | Commands |
| :--- | :--- | :--- |
| **DDL** (Definition) | Change table structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** (Manipulation) | Read/edit data inside tables | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **TCL** (Transaction) | Manage transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

---

#### 3. Query Execution Order (Interview Favorite)
Even though you write `SELECT` first, the database runs your query in this order:
```text
FROM / JOIN  ──►  WHERE  ──►  GROUP BY  ──►  HAVING  ──►  SELECT  ──►  ORDER BY  ──►  LIMIT
```
- **`WHERE` vs `HAVING`:**
  - `WHERE` filters **individual rows** *before* grouping (`WHERE age > 18`).
  - `HAVING` filters **groups** *after* `GROUP BY` (`HAVING COUNT(*) > 5`).

---

#### 4. SQL JOINs (Combining Tables)
| Join Type | What It Returns |
| :--- | :--- |
| **`INNER JOIN`** | Only rows that match in **both** tables |
| **`LEFT JOIN`** | **All** rows from left table + matching from right (`NULL` if no match) |
| **`RIGHT JOIN`** | **All** rows from right table + matching from left |
| **`FULL JOIN`** | All rows from both tables (`NULL` where there's no match) |

---

#### 5. Aggregations & `GROUP BY`
- **Aggregate Functions:** `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.
- **Example:**
  ```sql
  SELECT department, COUNT(*) AS emp_count
  FROM employees
  WHERE active = true
  GROUP BY department
  HAVING COUNT(*) > 3;
  ```

---

#### 6. Subqueries vs CTEs (`WITH`)
- **Subquery:** A query nested inside another query (`WHERE id IN (SELECT ...)`).
- **CTE (Common Table Expression):** A cleaner, named temporary result using `WITH`:
  ```sql
  WITH high_earners AS (
    SELECT * FROM employees WHERE salary > 100000
  )
  SELECT name FROM high_earners;
  ```

---

#### 7. ACID Properties (Bank Transfer Analogy)
- **A**tomicity: All steps succeed, or none do (if debit succeeds and credit fails, roll back).
- **C**onsistency: Data always follows rules/constraints (no negative balance if forbidden).
- **I**solation: Two users running transactions at the same time don't corrupt each other.
- **D**urability: Once `COMMIT`ted, data survives power loss/crashes.

---

#### 8. Normalization (Removing Duplicate Data)
- **1NF:** Every cell holds a single atomic value (no comma-separated lists in one cell).
- **2NF:** 1NF + no partial dependency on a composite primary key.
- **3NF:** 2NF + no transitive dependency (non-key columns shouldn't depend on other non-key columns).

---

#### 9. Indexing & Optimization (Shadow Fox Internship)
- **Index (B-Tree):** Works like a book's index—makes `SELECT` / `WHERE` / `JOIN` super fast ($O(\log n)$ instead of scanning every row), at the cost of slightly slower `INSERT`/`UPDATE`.
- **`EXPLAIN ANALYZE`:** Shows the exact execution plan so you can spot slow **Sequential Scans** and add indexes.
- **Avoid `N+1` Queries:** Don't run 1 query for 100 users and then 100 separate queries for their orders—use a single `JOIN`!

---

### **Bash (Linux Command Line)**
| Command | What It Does | Example |
| :--- | :--- | :--- |
| `grep -rn` | Search for text inside files | `grep -rn "TODO" src/` |
| `find` | Find files by name or type | `find . -name "*.ts"` |
| `chmod` | Change file permissions (`755` = executable) | `chmod +x deploy.sh` |
| `ps aux \| grep` | See running background processes | `ps aux \| grep node` |
| `>` vs `>>` | `>` overwrites file; `>>` appends to end | `echo "hi" >> log.txt` |

---

## 2. Frameworks & Web

### **React.js (In-Depth & Beginner-Friendly)**
React builds UIs out of reusable **components** (like LEGO blocks). You write **JSX** (HTML-like syntax inside JavaScript).

#### 1. Props vs State (Classic Interview Question)
| Feature | Props | State |
| :--- | :--- | :--- |
| **Who owns it?** | Parent component passes it down | Component owns & manages it |
| **Can it change inside?** | **No** (read-only / immutable) | **Yes** (via `setState` / `useState`) |
| **Analogy** | Function arguments | Local variables inside a function |

---

#### 2. How React Updates the Screen (Virtual DOM Workflow)
Updating the real browser DOM is slow. React uses a lightweight copy called the **Virtual DOM**:
```text
State/Props Change ──► New Virtual DOM created ──► Diffing (compare old vs new) ──► Update ONLY changed real DOM nodes
```
- **Reconciliation:** The name of React's diffing process.
- **Keys in Lists (`key={item.id}`):** Help React track which item was added, moved, or deleted. Never use array `index` if the list can reorder or filter.

---

#### 3. Core Hooks (With Simple Examples)
| Hook | What It Does | Triggers Re-render? |
| :--- | :--- | :--- |
| **`useState`** | Stores local component data | **Yes** |
| **`useEffect`** | Runs side effects (API calls, timers, DOM listeners) | No (runs *after* render) |
| **`useRef`** | Holds a mutable value or DOM element | **No** |
| **`useMemo`** | Caches a slow calculated **value** | No |
| **`useCallback`** | Caches a **function** reference | No |
| **`useContext`** | Reads global data (theme, auth) without prop drilling | Yes (when context changes) |

#### `useEffect` Dependency Array Cheat Sheet
| Syntax | When It Runs |
| :--- | :--- |
| `useEffect(fn)` | After **every** render |
| `useEffect(fn, [])` | **Once** when component mounts (great for initial API fetch) |
| `useEffect(fn, [count])` | On mount + whenever `count` changes |
| `return () => clearInterval(id)` | **Cleanup:** Runs before unmount (prevents memory leaks) |

---

#### 4. Controlled vs Uncontrolled Inputs
- **Controlled (Recommended):** React `useState` controls the input (`<input value={name} onChange={e => setName(e.target.value)} />`).
- **Uncontrolled:** The browser DOM holds the value, and you read it with `useRef` when needed.

---

#### 5. Props Drilling vs Context API
- **Props Drilling:** Passing data through 4–5 middle components that don't even need it just to reach a deep child.
- **Fix:** Use **Context API** (`createContext` + `useContext`) for global state like Auth User or Dark Mode.

---

#### 6. Common React Mistakes (Interview Traps)
- **Mutating state directly:** Never do `items.push(x); setItems(items)`—React won't detect the change! Always create a new copy: `setItems([...items, x])`.
- **Infinite `useEffect` loop:** Calling `setCount(count + 1)` inside `useEffect` with `[count]` in dependencies.

---

### **Next.js (App Router — In-Depth & Beginner-Friendly)**
Plain React runs only in the browser (bad for SEO and initial load speed). **Next.js** is a full-stack React framework that adds **file-based routing, server rendering, and backend API routes** out of the box (used in `Si4k AI` / `si4k.online`).

#### 1. File-Based Routing (`app/` Directory)
Every folder inside `app/` becomes a URL route automatically:
| File | What It Does | Example URL |
| :--- | :--- | :--- |
| `app/page.tsx` | Home page UI | `/` |
| `app/ai/page.tsx` | Si4k AI page UI | `/ai` |
| `app/projects/[id]/page.tsx` | Dynamic route (reads `params.id`) | `/projects/no-cc` |
| `app/layout.tsx` | Shared wrapper (Navbar, Footer, Fonts) | Wraps all child pages |
| `app/api/chat/route.ts` | Backend API endpoint (`GET`, `POST`) | `/api/chat` |

---

#### 2. Rendering Modes (CSR vs SSR vs SSG vs ISR)
| Mode | Where & When HTML Is Built | Best For |
| :--- | :--- | :--- |
| **CSR** (Client-Side) | In the user's browser via JS | Interactive dashboards, private tools |
| **SSR** (Server-Side) | On the server on **every** request | User-specific pages, live data, SEO |
| **SSG** (Static) | Once at **build time** (`npm run build`) | Blogs, docs, landing pages (fastest) |
| **ISR** (Incremental Static) | Built statically, re-built in background every `X` sec | E-commerce product pages |

---

#### 3. Server Components vs Client Components
| Feature | Server Component (Default) | Client Component (`'use client'`) |
| :--- | :--- | :--- |
| **Where it runs** | Server only | Server (pre-render) + Browser |
| **JS sent to browser** | **Zero** (smaller bundle, faster) | Sends component JS |
| **Can use `useState` / `onClick`?** | **No** | **Yes** |
| **Can query DB / read `.env` secrets?** | **Yes** (safe) | **No** (never expose secrets to browser) |

**Rule of thumb:** Keep components as Server Components by default; add `'use client'` only at the leaves where you need interactivity.

---

#### 4. Route Handlers (`app/api/.../route.ts`) & Middleware
- **Route Handlers:** Let you write backend REST APIs (`export async function POST(req: Request)`) right inside Next.js—no separate Express server needed.
- **`middleware.ts`:** Runs *before* a request reaches a page or API (great for checking JWT auth, redirects, or rate limiting).
- **Built-in Optimizations:** `<Image />` (auto-resizes & lazy-loads images), `next/font` (zero layout shift), and automatic code splitting per route.

---

### **Node.js & Express.js (In-Depth & Beginner-Friendly)**
**Node.js** is a runtime (built on Chrome's **V8** JS engine + **libuv**) that lets you run JavaScript on the server. **Express.js** is a minimal framework on top of Node for building APIs and web servers.

#### 1. Why Node.js Is Fast (Non-Blocking I/O)
Node.js is **single-threaded**, but it doesn't wait around for slow tasks (DB queries, file reads, API calls). It hands them off to **libuv** in the background and keeps serving other users—making it great for I/O-heavy apps (chat, streaming, REST APIs), though not ideal for heavy CPU math.

---

#### 2. `package.json` vs `package-lock.json` & Modules
| File / Concept | What It Does |
| :--- | :--- |
| **`package.json`** | Lists your project's dependencies (`^1.2.0`), scripts (`dev`, `build`), and metadata |
| **`package-lock.json`** | Locks the **exact** installed versions so everyone on the team gets identical builds |
| **CommonJS** | Older Node syntax: `const express = require('express')` |
| **ES Modules (ESM)** | Modern JS syntax: `import express from 'express'` (set `"type": "module"` in `package.json`) |

---

#### 3. Express.js Request & Middleware Workflow
**Middleware** is a function that runs *between* receiving a request and sending a response. It can modify `req`/`res`, check auth, or call `next()` to pass control forward.
```text
Client Request
   │
   ▼
Middleware 1: cors(), express.json() (parses JSON body)
   │  next()
   ▼
Middleware 2: JWT Auth / Rate Limiter
   │  next()
   ▼
Route Handler: app.get('/users/:id', ...) ──► DB Query
   │
   ▼
Error Middleware: (err, req, res, next) ──► JSON Response
```

#### Reading Data in Express
| Property | Where It Comes From | Example URL / Request |
| :--- | :--- | :--- |
| **`req.params`** | URL path parameter | `/users/42` → `req.params.id === "42"` |
| **`req.query`** | URL query string | `/search?q=linux` → `req.query.q === "linux"` |
| **`req.body`** | JSON payload (`POST`/`PUT`) | `{ "name": "Akshit" }` (needs `express.json()`) |

---

#### 4. CORS, `.env`, and Streaming (SSE)
- **CORS (Cross-Origin Resource Sharing):** Browser security rule that blocks `localhost:3000` (React) from calling `localhost:5000` (Express) unless the server sends `Access-Control-Allow-Origin` headers (via `cors()`).
- **`.env` (`dotenv`):** Stores secrets (API keys, DB URLs) outside your code—never commit `.env` to Git!
- **Streams & SSE (`Si4k Search`):** Instead of buffering a huge response in RAM, Node streams chunks as they arrive (`res.write(...)` with `text/event-stream`).

---

### **REST APIs & Auth**
| Method | Purpose | Idempotent (Same result if repeated)? |
| :--- | :--- | :--- |
| `GET` | Read data | Yes |
| `POST` | Create new resource | No (creates duplicates) |
| `PUT` | Replace entire resource | Yes |
| `PATCH` | Partial update | Yes |
| `DELETE` | Remove resource | Yes |

- **Key Status Codes:** `200` OK, `201` Created, `400` Bad Request, `401` Unauthorized (not logged in), `403` Forbidden (logged in, no permission), `404` Not Found, `429` Too Many Requests (rate limit), `500` Server Error.
- **JWT vs Session Auth:**
  - **JWT (Stateless):** Server signs a token and gives it to the client; client sends it on every request. Easy to scale, hard to revoke early.
  - **Sessions (Stateful):** Server stores session in memory/Redis and gives the client a cookie ID. Easy to revoke (logout immediately).

---

### **Electron & Tailwind CSS**
- **Electron:** Builds desktop apps (VS Code, Discord) using web tech: **Main Process** (Node.js/OS access) ↔ IPC (`ipcMain`/`ipcRenderer`) ↔ **Renderer Process** (Chromium UI).
- **Tailwind CSS:** Utility-first classes (`flex`, `p-4`, `md:grid-cols-2`). Unused classes are removed at build time, keeping the CSS file tiny.

---

## 3. AI & LLM Engineering

### **RAG (Retrieval-Augmented Generation) Workflow**
LLMs can hallucinate (make things up). **RAG** fixes this by giving the LLM your real data right before it answers:
```text
User Query ──► Search & retrieve relevant docs (Portfolio / DB)
                    │
                    ▼
           Inject context into System Prompt
                    │
                    ▼
           LLM generates grounded answer (No hallucination)
```

### **Multi-LLM Failover (`Si4k AI`)**
| Provider | Role | Why |
| :--- | :--- | :--- |
| **Groq API** | Primary | Ultra-low-latency token generation |
| **Gemini API** | Fallback | High reliability when Groq hits `429` / quota limits |
| **Ollama** | Local / Offline | Runs open-weight models locally with zero cloud cost |

- **Token Optimization (`Data_Analyst_App`):** Send **schema + top-5 rows** instead of the full dataset → **95%+ token reduction** + deterministic Pandas execution.
- **Generative UI (`Si4k AI`):** Deterministic Markdown-to-UI parser turns structured LLM Markdown into interactive P0–P3 checklists, schedules, and workflows safely.

---

## 4. Databases, DevOps & Security

### **PostgreSQL vs MongoDB vs SQLite (Deep Interview Prep)**

| Feature | PostgreSQL | MongoDB | SQLite |
| :--- | :--- | :--- | :--- |
| **Type** | Relational (SQL) | Document (NoSQL / BSON) | Embedded SQL (single `.db` file) |
| **Architecture** | Client-Server (separate DB process) | Client-Server (separate DB process) | Serverless (runs inside your app) |
| **Schema** | Strict (predefined tables & types) | Flexible (JSON-like documents) | Strict |
| **Scaling** | Vertical + Read Replicas + Partitioning | Horizontal (**Sharding** across servers) | Single machine only |
| **Best For** | Banking, SaaS, complex joins, ACID | Content/catalogs, fast-changing schemas | Mobile apps, CLI tools, prototypes |

---

#### 1. PostgreSQL — Key Interview Topics
- **MVCC (Multi-Version Concurrency Control):** Readers never block writers and writers never block readers. Instead of locking the whole table, Postgres keeps multiple row versions so concurrent users see a consistent snapshot.
- **WAL (Write-Ahead Logging):** Before changing actual table data, Postgres writes the change to a sequential log file. If the server crashes, it replays the WAL to recover without data loss (guarantees **Durability** in ACID).
- **Index Types:**
  - **B-Tree (Default):** Best for `=`, `<`, `>`, `BETWEEN`, `ORDER BY`.
  - **GIN (Generalized Inverted Index):** Best for `JSONB`, arrays, and full-text search.
  - **Hash:** Only for exact `=` comparisons.
- **Primary Keys (`SERIAL` vs `UUID`):** `SERIAL`/`BIGSERIAL` (auto-incrementing integers) are smaller and faster for indexes; `UUID`s are globally unique (safe for distributed systems, don't leak user counts).
- **Connection Pooling (`PgBouncer`):** Every Postgres connection uses ~5–10 MB RAM. Pooling reuses open connections across thousands of API requests.

---

#### 2. MongoDB — Key Interview Topics
- **Collections, Documents & BSON:** Stores JSON-like documents in **BSON** (Binary JSON), which supports extra types like `Date`, `ObjectId`, and binary data.
- **Embedding vs Referencing (Schema Design):**
  - **Embed** (`user.addresses = [...]`): 1-query read, atomic single-document update. Use when child data is small and belongs only to that parent.
  - **Reference** (`order.userId = ObjectId(...)`): Avoids 16 MB document size limit and data duplication when data is shared or grows unbounded.
- **Aggregation Pipeline:** Processes data in stages like a Unix pipe:
  `[$match (filter)] ──► [$group (sum/count)] ──► [$sort] ──► [$lookup (SQL-like join)]`
- **Replica Sets (High Availability):** 1 **Primary** node (handles writes) + multiple **Secondary** nodes (replicate data). If Primary crashes, Secondaries automatically elect a new Primary.
- **Sharding (Horizontal Scaling):** Splits huge collections across multiple servers using a **Shard Key** (e.g., `userId` or `region`).
- **Mongoose (`Si4k.online`, VProTech):** ODM that adds schemas, validation, and middleware hooks (`pre('save')`) on top of MongoDB.

---

#### 3. SQLite — Key Interview Topics
- **Serverless & Zero-Config:** Runs directly inside your application process and stores everything in a single `.db` file (`sales_data.db` in `Data_Analyst_App`), or `:memory:` for ultra-fast unit tests.
- **WAL Mode (`PRAGMA journal_mode=WAL`):** By default, SQLite locks the whole file during writes. Enabling **WAL mode** lets multiple readers read concurrently while 1 writer writes.
- **FTS5 (Full-Text Search):** Built-in extension for fast keyword search inside text columns without needing Elasticsearch.
- **When NOT to use SQLite:** High-concurrency multi-user writes (e.g., thousands of concurrent `POST`s/sec) or when you need multiple app servers sharing one database.

---

#### 4. Interview Decision Workflow ("Which DB would you choose?")
```text
Need complex JOINs / strict transactions (payments, orders)?  ──► PostgreSQL
Need flexible/nested JSON or massive horizontal scale?         ──► MongoDB
Building a local/offline tool, CLI, or quick prototype?        ──► SQLite
```

---

### **Docker, Git & CI/CD (In-Depth & Beginner-Friendly)**

#### 1. Docker (Containers)
Docker packages your app + its exact dependencies (Node, Python, OS libraries) into a portable box so **"it works on my machine" = it works everywhere**.

| Concept | What It Is (Simple) |
| :--- | :--- |
| **Image** | A read-only **blueprint / recipe** (built from a `Dockerfile`) |
| **Container** | A **running instance** of an image (you can run 5 containers from 1 image) |
| **Volume** | Persistent storage so DB data survives when a container restarts |
| **Docker Compose** | Runs multiple containers together (`Si4k Search` + `Kiwix` in 1 command: `docker compose up -d`) |

| VM (Virtual Machine) | Docker Container |
| :--- | :--- |
| Virtualizes full OS + kernel (heavy, GBs) | Shares host OS kernel (lightweight, MBs) |
| Slow boot (minutes) | Instant boot (seconds) |

- **Key `Dockerfile` Instructions:** `FROM` (base OS/runtime) → `WORKDIR` → `COPY package*.json` → `RUN npm install` → `COPY . .` → `EXPOSE 3000` → `CMD ["node", "dist/index.js"]`.
- **Multi-Stage Builds:** Build TypeScript/React in Stage 1 (heavy), then copy *only* the `dist/` folder into a tiny Alpine Linux image in Stage 2 (cuts image size by 80%+).

#### Basic Docker Syntax (CLI & `Dockerfile`)
```dockerfile
# Example Dockerfile
FROM node:20-alpine          # 1. Base image
WORKDIR /app                 # 2. Set working folder inside container
COPY package*.json ./        # 3. Copy dependency files first (for caching)
RUN npm install              # 4. Install packages
COPY . .                     # 5. Copy rest of your code
EXPOSE 3000                  # 6. Document the port
CMD ["node", "server.js"]    # 7. Command to run when container starts
```

| Command | What It Does |
| :--- | :--- |
| `docker build -t my-app .` | Build an image named `my-app` from `Dockerfile` |
| `docker run -p 3000:3000 -d my-app` | Run container in background (`-d`), map port `3000` |
| `docker ps` / `docker ps -a` | List running containers / all containers |
| `docker logs <container_id>` | View console logs from a container |
| `docker stop <container_id>` | Stop a running container |
| `docker compose up -d` | Start all services in `docker-compose.yml` |
| `docker compose down` | Stop and remove compose containers |

---

#### 2. Git (Version Control)
| Command | What It Does |
| :--- | :--- |
| **`git merge`** | Combines branches and keeps full history with a merge commit |
| **`git rebase`** | Replays your commits cleanly on top of `main` for a straight-line history |
| **`git revert`** | Creates a **new** commit that undoes an old commit (safe for shared branches) |
| **`git reset`** | Moves branch pointer backward (rewrites history—only use locally) |
| **`git stash`** | Temporarily saves uncommitted changes so you can switch branches |

---

#### 3. CI/CD & GitHub Actions (VProTech Digital)
- **CI (Continuous Integration):** Automatically test & build code on every push/PR so bugs never reach `main`.
- **CD (Continuous Deployment):** Automatically deploy passing builds to production.

```text
git push ──► GitHub Actions (.github/workflows/deploy.yml)
                │
                ├──► 1. Checkout code (actions/checkout)
                ├──► 2. Install & Lint (npm ci && npm run lint)
                ├──► 3. Run Tests (npm test)
                └──► 4. Build & Deploy (using GitHub Secrets, never hardcoded keys)
```

#### Basic GitHub Actions Syntax (`.github/workflows/ci.yml`)
```yaml
name: CI Pipeline              # Workflow name
on:                            # Trigger: when to run
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest     # Virtual machine OS
    steps:
      - uses: actions/checkout@v4          # 1. Pull repo code
      - uses: actions/setup-node@v4        # 2. Install Node.js
        with:
          node-version: 20
      - run: npm ci                        # 3. Clean install deps
      - run: npm test                      # 4. Run tests
      - run: npm run build                 # 5. Build project
        env:
          API_KEY: ${{ secrets.API_KEY }}  # 6. Use encrypted GitHub Secrets
```

---

### **OWASP Security (Bugcrowd Bounty)**
| Vulnerability | What It Is (Simple) | How to Fix |
| :--- | :--- | :--- |
| **Horizontal Privilege Escalation (IDOR)** | User A views User B's data by changing `/api/user/123` to `/124` | Always check `resource.userId === req.user.id` on the server |
| **Vertical Privilege Escalation** | Normal user accesses Admin endpoints | Enforce role-based access control (RBAC) middleware on server |
| **SQL Injection (SQLi)** | Attacker types SQL into a form to steal/delete data | Use parameterized queries / prepared statements / ORM |
| **XSS (Cross-Site Scripting)** | Attacker injects malicious JS into a page | Sanitize/escape output, use React's default escaping, strict CSP |
| **CSRF** | Malicious site tricks your browser into sending a request while logged in | `SameSite=Lax/Strict` cookies + CSRF tokens |

---

## 5. Bonus Stacks (Beginner Crash Course)

### **PHP & Laravel (For Complete Beginners)**
**PHP** is a server-side scripting language built specifically for the web (powers WordPress, Facebook's early days, and many Mohali agency backends). **Laravel** is the most popular PHP framework—think of it like **Express.js + Mongoose + Auth + CLI** all bundled together cleanly.

#### 1. How Laravel Works (MVC Architecture)
```text
User Request (/users)
   │
   ▼
routes/web.php (or api.php) ──► Routes URL to a Controller
   │
   ▼
Controller (Logic) ──► Talks to Model (Eloquent ORM / Database)
   │
   ▼
View (Blade Template / JSON) ──► Sent back to Browser
```

#### 2. Key Laravel Concepts (Know These Words)
| Concept | What It Means (Simple) |
| :--- | :--- |
| **Artisan (`php artisan`)** | Laravel's CLI tool (e.g., `php artisan serve`, `php artisan make:model User`) |
| **Eloquent ORM** | Lets you query SQL tables using PHP objects instead of raw SQL (`User::find(1)`) |
| **Migrations** | Version control for your database tables (`php artisan migrate`) |
| **Blade** | Laravel's HTML templating engine (`{{ $user->name }}`) |
| **Composer** | Package manager for PHP (just like `npm` for Node.js) |

#### 3. Basic PHP & Laravel Syntax
```php
// routes/api.php
Route::get('/hello', function () {
    return response()->json(['message' => 'Hello from Laravel!']);
});
```

---

### **Dart & Flutter (For Complete Beginners)**
**Dart** is a strongly typed, fast language created by Google (feels like a mix of Java + JavaScript). **Flutter** is Google's UI toolkit for building **Android, iOS, Web, and Desktop apps from a single codebase** using Dart.

#### 1. Core Flutter Idea: "Everything Is a Widget"
In Flutter, buttons, text, padding, rows, columns, and entire screens are all **Widgets** nested together like a tree (similar to React components).

#### 2. `StatelessWidget` vs `StatefulWidget` (Classic Interview Question)
| Widget Type | Can It Change on Screen? | Example |
| :--- | :--- | :--- |
| **`StatelessWidget`** | **No** (static UI, only depends on props passed in) | App logo, static text, icon |
| **`StatefulWidget`** | **Yes** (has mutable state; call `setState()` to redraw UI) | Counter button, form input, toggle |

#### 3. Hot Reload vs Hot Restart
- **Hot Reload:** Injects updated code in `< 1 second` **without losing app state** (e.g., keeps you on the same screen).
- **Hot Restart:** Restarts the whole app from `main()` and resets all state.

#### 4. Key Files & Tools
- **`pubspec.yaml`:** Just like `package.json` in Node—lists your Flutter dependencies, fonts, and images.
- **`pub get`:** Installs packages (like `npm install`).

#### 5. Basic Dart / Flutter Syntax
```dart
class MyButton extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => print("Clicked!"),
      child: Text("Press Me"),
    );
  }
}
```

---

### **React Native (For Complete Beginners)**
**React Native** lets you build **real iOS and Android mobile apps** using React and JavaScript/TypeScript. Unlike hybrid/WebView apps, React Native renders **actual native mobile UI components** (`UIView` on iOS, `android.view` on Android).

#### 1. React (Web) vs React Native (Mobile)
| Concept | React (Web) | React Native (Mobile) |
| :--- | :--- | :--- |
| **Container** | `<div>` | `<View>` |
| **Text** | `<p>`, `<span>`, `<h1>` | `<Text>` (all text *must* be inside `<Text>`) |
| **Button / Click** | `<button onClick={...}>` | `<Pressable onPress={...}>` or `<Button>` |
| **Scrollable List** | `overflow: scroll` | `<ScrollView>` or `<FlatList>` (for long lists) |
| **Styling** | CSS / Tailwind | `StyleSheet.create({...})` (uses Flexbox by default) |

#### 2. Expo vs React Native CLI
- **Expo (Recommended for beginners/startups):** Gives you camera, notifications, builds, and instant phone preview via QR code without touching Xcode or Android Studio.
- **React Native CLI:** Bare-metal setup when you need custom native Swift/Kotlin code.

#### 3. Basic React Native Syntax
```tsx
import { View, Text, Pressable, StyleSheet } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Hello Mobile!</Text>
      <Pressable onPress={() => alert('Tapped!')}>
        <Text>Tap Me</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  title: { fontSize: 20, fontWeight: 'bold' },
});
```

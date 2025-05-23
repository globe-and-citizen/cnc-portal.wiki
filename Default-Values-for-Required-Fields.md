## 🧠 Why You Should Set Default Values for Required Fields When Updating Your Prisma Database Schema

When working with **Prisma** and updating your database schema, especially by **adding new required fields**, it's crucial to **think carefully about default values**.

### 🚨 The Problem

If you **add a new required field** (e.g., `isActive Boolean @default(true)`), and your database **already has existing records**, Prisma (and your database) will **require that field to have a value** for all records.

If you **don’t provide a default value**, any existing rows **will be invalid** because they lack data for that required column. This can lead to:

* ❌ Migration errors (e.g., `null value in column "isActive" violates not-null constraint`)
* ❌ Runtime application crashes
* ❌ Data inconsistency

---

### ✅ The Solution: Use Default Values

When adding a new **required field** in your Prisma schema, **always consider using `@default(...)`**, especially if you already have data in the table.

```ts
model User {
  id        Int     @id @default(autoincrement())
  email     String  @unique
  isActive  Boolean @default(true) // ✅ Safe default
}
```

This tells Prisma to apply a sensible default for all **new and existing** records when running the migration.

---

### 🛠️ When to Think About Defaults

You **must** think about defaults when:

1. ➕ Adding a new required field to an existing model
2. 🔄 Changing an optional field to required
3. 📦 Running a migration on a table that already has data

---

### 🧰 Tips for Safe Migrations

* Use `@default(...)` on required fields when possible.
* If no sensible default exists, add the field as **optional first**, update the data manually, then make it required.
* Always run migrations on a staging copy of your DB first.
* Use Prisma Migrate’s preview command:

  ```bash
  npx prisma migrate dev --preview-feature
  ```

---

### 📌 Summary

Adding a required field without a default value to a populated database is risky. Avoid migration issues and data errors by **setting defaults** or **planning manual data updates** in advance.


---

### 📚 Resources

* 📘 [Defining a Default Value – Prisma Docs](https://www.prisma.io/docs/orm/prisma-schema/data-model/models#defining-a-default-value)
* 📘 [Prisma Migrate – Overview](https://www.prisma.io/docs/orm/migrating)
* 📘 [How to Safely Change a Field to Required – Prisma GitHub Discussions](https://github.com/prisma/prisma/discussions/4279)
* 📘 [Prisma Schema Reference](https://www.prisma.io/docs/reference/api-reference/prisma-schema-reference)
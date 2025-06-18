## ✅ Should this change be in a separate branch and PR?

Ask yourself the following questions:

1. **Is this change unrelated to the current work in the branch?**
   → ✅ Yes → **Put it in a separate branch and PR**
   → ❌ No → Go to next question

2. **Is the change tightly coupled with the current work?**
   → ✅ Yes → Go to next question
   → ❌ No → **Put it in a separate branch and PR**

3. **Is this change likely to be needed by other teammates soon (e.g., shared component, helper, refactor)?**
   → ✅ Yes → **Put it in a separate branch and PR**, and **prioritize its delivery**
   → ❌ No → You can **include it in the current PR**, but clearly explain the dependency

---

## ⚡ Quick Rules of Thumb

* 🔧 **Bug fix that's unrelated** → Separate PR
* 🌱 **New feature** → Always a separate PR
* 🧹 **General-purpose refactor** → Separate PR
* ♻️ **Refactor required for the feature** → Can be in same PR
* 🎯 **Change is useful to others immediately** → Separate PR, deliver it first
* 🪄 **Small polish tied to main feature** → Same PR

---

## 📌 Why this matters

* ✅ Keeps PRs focused, smaller, easier to review
* 🧪 Enables independent testing and CI feedback
* 🔁 Allows other team members to reuse work sooner
* 🧼 Maintains a clean and understandable Git history
* 🚀 Makes releases and hotfixes safer and faster

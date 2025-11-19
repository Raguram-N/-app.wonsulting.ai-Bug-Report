# 🐞 Bug Report: Inconsistent "Learn More" Link Behavior

## 📌 Description
There is an inconsistency in how the "Learn More" links behave on the homepage of **app.wonsulting.ai**.  
Two links open in a new tab, while one opens in the same tab, causing a mismatch in user experience.

---

## 🔍 Affected Sections
| Section       | "Learn More" Behavior |
|---------------|------------------------|
| User Guide    | Opens in new tab |
| Help Center   | Opens in new tab |
| Learning Hub  | **Opens in same tab (Bug)** |

---

## 🧪 Steps to Reproduce
1. Go to `https://app.wonsulting.ai`
2. Scroll to the section with:
   - User Guide  
   - Learning Hub  
   - Help Center  
3. Click each **Learn More** link.
4. Observe tab behavior.

---

## 🎯 Expected Behavior
All "Learn More" links should open in a **new tab**, following consistent UI behavior.

---

## ❗ Actual Behavior
The **Learning Hub → Learn More** link opens in the **same tab**, while the other two open in new tabs.

---

## 📈 Impact
- Breaks UI consistency  
- Causes confusion for users  
- Likely missing: `target="_blank"`

---

## 🏷️ Severity & Priority
- **Severity:** Low  
- **Priority:** Medium  

---

## ✔ Suggested Fix
Ensure the Learning Hub "Learn More" link includes:

```html
target="_blank"

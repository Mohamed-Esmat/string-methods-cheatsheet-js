# 📘 JavaScript Strings Deep Dive (Junior → Mid-Level Friendly)

Strings are **everywhere** in JavaScript: user input, API responses, URLs, HTML, JSON, etc. Understanding string methods makes your life easier when working with text.

---

## 🔑 Core Facts About Strings

* **Immutable**: you can’t change a string in place — every method returns a **new string**.

  ```js
  let name = "Ali";
  name[0] = "O";   // ❌ does nothing
  name = "Oli";    // ✅ you must reassign
  ```
* **UTF-16 Encoding**: strings are sequences of 16-bit code units.

  * Most normal letters are fine: `'A'.length === 1`.
  * Some emojis are stored as **two units**: `'💩'.length === 2`.

---

## 📏 Length & Character Access

```js
const word = "Hello";

// Length (code units, not always characters)
console.log(word.length); // 5

// Character at position
console.log(word.charAt(1)); // "e"
console.log(word[1]);        // "e" (modern, simpler)

// Unicode values
console.log(word.charCodeAt(1)); // 101 ("e")
console.log("💩".charCodeAt(0)); // 55357 (part of emoji)
console.log("💩".codePointAt(0)); // 128169 (full emoji)
```

👉 Use `.codePointAt` for emojis or rare characters.

---

## 🔍 Searching Inside Strings

```js
const text = "JavaScript is fun";

// indexOf / lastIndexOf
console.log(text.indexOf("Script")); // 4
console.log(text.indexOf("Python")); // -1 (not found)
console.log(text.lastIndexOf("a"));  // 3

// includes
console.log(text.includes("Java")); // true
console.log(text.includes("java")); // false (case-sensitive)

// startsWith / endsWith
console.log(text.startsWith("Java")); // true
console.log(text.endsWith("fun"));    // true
```

---

## ✂️ Extracting Pieces

```js
const lang = "JavaScript";

// slice(start, end)
console.log(lang.slice(0, 4));   // "Java"
console.log(lang.slice(-6));     // "Script"

// substring(start, end) → older
console.log(lang.substring(4, 10)); // "Script"

// substr(start, length) → deprecated (avoid)
```

👉 Use **slice** — it’s the most consistent.

---

## 🧩 Splitting & Joining

```js
const csv = "Ali,Mona,Hosam";
const arr = csv.split(",");
console.log(arr); // ["Ali", "Mona", "Hosam"]

console.log(arr.join(" | ")); // "Ali | Mona | Hosam"
```

---

## 🔁 Repeating & Padding

```js
console.log("ha".repeat(3)); // "hahaha"

console.log("5".padStart(3, "0")); // "005"
console.log("5".padEnd(3, "*"));   // "5**"
```

---

## 🧹 Trimming

```js
const messy = "   hello   ";
console.log(messy.trim());      // "hello"
console.log(messy.trimStart()); // "hello   "
console.log(messy.trimEnd());   // "   hello"
```

---

## 🔠 Changing Case

```js
console.log("hello".toUpperCase()); // "HELLO"
console.log("WORLD".toLowerCase()); // "world"

// Locale-aware (e.g., Turkish "i" problem)
console.log("i".toLocaleUpperCase("tr")); // "İ"
```

---

## 🔄 Replacing Text

```js
const phrase = "dog and dog";

// replace (first match only)
console.log(phrase.replace("dog", "cat")); // "cat and dog"

// replaceAll (all matches)
console.log(phrase.replaceAll("dog", "cat")); // "cat and cat"

// Regex with global flag
console.log("a1b2c3".replace(/\d/g, "#")); // "a#b#c#"
```

👉 `replaceAll` is great for simple cases.
👉 If you need capturing groups, regex + `replace` works best.

---

## 🎯 Matching Patterns

```js
const str = "x=1;y=2;z=3";

// match (first match or array of all if /g used)
console.log(str.match(/\d/g)); // ["1","2","3"]

// matchAll (iterator with groups)
for (const match of str.matchAll(/([a-z])=(\d+)/g)) {
  console.log(match[1], match[2]);
  // x 1
  // y 2
  // z 3
}
```

---

## 📝 Template Strings

```js
const user = "Mona";
console.log(`Hello, ${user}!`); // "Hello, Mona!"

// Multiline
const poem = `Roses are red,
Violets are blue.`;
```

---

## 🌍 Comparing Strings (Locales)

```js
console.log("ä".localeCompare("z", "de")); // -1 (German rules)
console.log("ä".localeCompare("z", "sv")); // +1 (Swedish rules)
```

👉 Use `localeCompare` or `Intl.Collator` when sorting names in different languages.

---

## 🔧 Unicode Helpers

```js
// Normalize (avoid hidden differences)
console.log("é".normalize() === "e\u0301".normalize()); // true

// Safe from broken surrogates
console.log("💩".isWellFormed());   // true
console.log("💩".toWellFormed());   // "💩"
```

---

## 🔗 Quick Summary of Methods

* **Info**: `length`, `charAt`, `codePointAt`
* **Search**: `indexOf`, `includes`, `startsWith`, `endsWith`
* **Extract**: `slice`, `substring`
* **Modify**: `replace`, `replaceAll`, `toUpperCase`, `toLowerCase`
* **Split/Join**: `split`, `join`
* **Other**: `repeat`, `padStart`, `trim`, `localeCompare`, `normalize`

---

## ⚠️ Gotchas for Juniors

1. `'💩'.length === 2` → because it’s 2 code units.
2. `replace()` changes only the **first match** (unless regex with `/g`).
3. `substring()` swaps arguments if start > end (weird behavior).
4. `substr()` is deprecated — don’t use it.
5. String methods don’t modify the original string — always return a **new one**.

---

✅ With these tools you can handle 95% of real-world text problems in JavaScript.
For **advanced stuff** (emoji, grapheme clusters, internationalization), look into `Intl.Segmenter` and `Intl.Collator`.

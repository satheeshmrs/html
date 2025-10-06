# 🧩 HTML5 Interview Questions and Answers

## 🌱 Basic / Core Questions

### 1️⃣ What is HTML5?
HTML5 is the **latest version** of HyperText Markup Language, used for structuring and presenting content on the web.
It introduced:
- New semantic elements (`<header>`, `<footer>`, `<article>`, `<section>`, etc.)
- Audio & video support (`<audio>`, `<video>`)
- Canvas & SVG for graphics
- Local storage APIs
- Form enhancements (like `<datalist>`, `<input type="email">`)
- Offline capabilities (Service Workers, Cache Manifest)

### 2️⃣ What are semantic elements?
Semantic elements **clearly describe their meaning** to both the browser and developer.

Examples:
```html
<header>
<nav>
<article>
<section>
<footer>
```

### 3️⃣ Difference between `<div>` and `<section>`
| `<div>` | `<section>` |
|----------|--------------|
| Generic container | Thematic grouping of content |
| No semantic meaning | Has semantic meaning |
| Often used for layout | Used for structuring document content |

### 4️⃣ What are void (self-closing) elements?
Elements that **cannot have child elements or closing tags**.

Examples:
```html
<img>, <br>, <hr>, <input>, <meta>, <link>
```

## 🎨 Intermediate Questions

### 5️⃣ What’s new in HTML5 forms?
HTML5 introduced new input types and attributes:
- **New types:** `email`, `url`, `number`, `range`, `date`, `time`, `color`
- **New attributes:** `placeholder`, `required`, `pattern`, `autofocus`, `autocomplete`, `min`, `max`, `step`

### 6️⃣ What are HTML5 APIs?
| API | Purpose |
|-----|----------|
| Canvas API | Draw graphics & animations |
| Web Storage API | Store data on the client (`localStorage`, `sessionStorage`) |
| Geolocation API | Get user’s location |
| Web Workers | Run background scripts |
| Drag and Drop API | Native drag/drop interactions |
| WebSockets | Persistent bi-directional communication |

### 7️⃣ Difference between `localStorage` and `sessionStorage`
| Feature | localStorage | sessionStorage |
|----------|---------------|----------------|
| Lifetime | Until manually cleared | Until tab/browser is closed |
| Shared across tabs? | Yes (same origin) | No |
| Storage limit | ~5–10 MB | ~5 MB |
| Use case | Save user prefs | Temporary data like form progress |

### 8️⃣ Explain `<canvas>` and `<svg>`
| Feature | `<canvas>` | `<svg>` |
|----------|-------------|---------|
| Type | Raster-based | Vector-based |
| Performance | Better for many objects (games) | Better for static images |
| Accessible? | No | Yes |
| Example | `context.fillRect(10,10,50,50)` | `<circle cx="50" cy="50" r="40"/>` |

### 9️⃣ How does HTML5 handle multimedia?
HTML5 added:
```html
<video controls>
  <source src="movie.mp4" type="video/mp4">
</video>

<audio controls>
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

### 🔟 Difference between `<script>`, `<script async>`, `<script defer>`
| Attribute | When It Runs | Use Case |
|------------|---------------|-----------|
| none | Immediately (blocks HTML parsing) | Small inline scripts |
| `async` | As soon as script loads | Independent scripts (analytics) |
| `defer` | After HTML parsed | DOM-dependent scripts |

## ⚡ Advanced / Scenario-Based Questions

### 1️⃣1️⃣ What are Web Workers?
A **Web Worker** lets you run JavaScript **in the background**, without blocking the main UI thread.

### 1️⃣2️⃣ Difference between cookies, localStorage, and sessionStorage
| Feature | Cookie | localStorage | sessionStorage |
|----------|----------|---------------|----------------|
| Size limit | 4 KB | ~10 MB | ~5 MB |
| Expiration | Manually set | Never | Ends with session |
| Sent with requests? | ✅ Yes | ❌ No | ❌ No |
| Accessible from JS | ✅ Yes | ✅ Yes | ✅ Yes |

### 1️⃣3️⃣ How does HTML5 support offline applications?
Through **Service Workers** and the **Cache API** for caching assets and running offline.

### 1️⃣4️⃣ What are `data-*` attributes?
Used to store custom data in HTML elements.

```html
<div data-user-id="42" data-role="admin"></div>
<script>
  const div = document.querySelector("div");
  console.log(div.dataset.userId);
</script>
```

### 1️⃣5️⃣ What are some SEO & accessibility benefits of HTML5?
- Semantic elements improve **SEO**.
- Better **ARIA** support.
- Clean, structured markup improves usability.

## 🧠 Summary Table

| Topic | Example / API | Interview Angle |
|--------|----------------|----------------|
| Semantic Tags | `<header>`, `<footer>`, `<article>` | Accessibility / SEO |
| Form Enhancements | `<input type="email">`, `required` | Validation |
| Storage APIs | `localStorage`, `sessionStorage` | State management |
| Multimedia | `<audio>`, `<video>` | Replacing Flash |
| Graphics | `<canvas>`, `<svg>` | Animations |
| Scripting | `async`, `defer` | Performance |
| Web Workers | Background JS | Multithreading |
| Geolocation | `navigator.geolocation.getCurrentPosition()` | Web apps |
| Offline Support | Service Worker + Cache API | PWA design |

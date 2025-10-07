# 🧩 Lexia Agent Streaming Template (Centrifugo Version)

## Overview

The **Lexia chat frontend** renders streamed agent responses in **Markdown**, enriched with **Lexia markdowns** for dynamic content such as images, videos, and YouTube links.

Your agent should **only send plain UTF-8 text chunks**.
Each chunk can contain Markdown and/or Lexia markdowns.
The **frontend handles rendering, parsing, and animation**.

---

## 📡 Transport Protocol: Centrifugo

Lexia uses **Centrifugo** as the streaming transport.

Each chunk should be sent as a simple JSON envelope like this:

```json
{
  "channel": "xxxx",
  "delta": "Hello, how can I help you today?\n"
}
```

### The frontend ends the stream when:

- The Centrifugo connection closes, or

- You explicitly send 
```json
{
  "channel": "xxxx",
  "delta": "",
  "finished":true
}
```

### The frontend block the stream when:


- You explicitly send 
```json
{
  "channel": "xxxx",
  "delta": "",
  "block":true
}
```

### The frontend remove the stream when:


- You explicitly send 
```json
{
  "channel": "xxxx",
  "delta": "",
  "remove":true
}
```     

-----

# 🔖 Lexia Markdowns

Lexia markdowns are case-sensitive and must be emitted exactly as defined.
## 🔄  Loading


| Purpose                 | Start                   | End                   |
| ----------------------- | ----------------------- | --------------------- |
| Global loading sequence | `[lexia.loading.start]` | `[lexia.loading.end]` |
| Image loading placeholder | `[lexia.loading.image.start]` | `[lexia.loading.image.end]` |
| Video loading placeholder | `[lexia.loading.video.start]` | `[lexia.loading.video.end]` |

### Example:
```text 
[lexia.loading.start].....[lexia.loading.end]
[lexia.loading.image.start][lexia.loading.image.end]
[lexia.loading.video.start][lexia.loading.video.end]
```

## 🖼️ Image

| Purpose                   | Start                         | End                         |
| ------------------------- | ----------------------------- | --------------------------- |
| Final image (URL inside)  | `[lexia.image.start]`         | `[lexia.image.end]`         |


### Example Loading:
  ```text
 [lexia.loading.image.start][lexia.loading.image.end]
```

### Example:
  ```text
  [lexia.image.start]https://cdn.example.com/image.png[lexia.image.end]
```

### Example Multi Image:
  ```text
  [lexia.image.start]https://cdn.example.com/image1.png[lexia.image.end]
  [lexia.image.start]https://cdn.example.com/image2.png[lexia.image.end]
  any markdown or embed or text
  [lexia.image.start]https://cdn.example.com/image3.png[lexia.image.end]
  [lexia.image.start]https://cdn.example.com/image4.png[lexia.image.end]
  [lexia.image.start]https://cdn.example.com/image5.png[lexia.image.end]
  [lexia.image.start]https://cdn.example.com/image6.png[lexia.image.end]
```

## 🎥 Video (MP4)
| Purpose                   | Start                         | End                         |
| ------------------------- | ----------------------------- | --------------------------- |
| Final video (URL inside)  | `[lexia.video.start]`         | `[lexia.video.end]`         |

### Example Loading:
```text 
[lexia.loading.video.start][lexia.loading.video.end]
```
### Example:
```text 
[lexia.video.start]https://cdn.example.com/clip.mp4[lexia.video.end]
```

## ▶️ YouTube

| Purpose                          | Start                           | End                           |
| -------------------------------- | ------------------------------- | ----------------------------- |
| Final YouTube video (URL inside) | `[lexia.youtube.start]`         | `[lexia.youtube.end]`         |

### Example Loading:
```text 
[lexia.loading.video.start][lexia.loading.video.end]
```
### Example:

```text
[lexia.youtube.start]https://www.youtube.com/watch?v=ABC123XYZ[lexia.youtube.end]
```

----

# ⚙️ Streaming Rules

- For better result markdowns should be  atomic — never split them across multiple chunks.

❌ Bad:
```text
"[lexia.imag"
"e.start]https://..."
```

✅ Good:
```text
"[lexia.image.start]https://... [lexia.image.end]"
```
- Prefer sending entire markdown blocks together (e.g., [lexia.loading.image.start][lexia.loading.image.end]).
- Markdown text may be streamed progressively — headings, paragraphs, lists, code blocks.
- For code blocks:
  - Send the opening fence (e.g., ```js) in one chunk.
  - Stream code lines normally.
  - Send the closing fence (```) in one chunk.
- URLs inside markdowns must be absolute and HTTPS.
- Do not send HTML — only Markdown + Lexia markdowns.
- To escape a literal markdown, wrap it in backticks:
```text
`[lexia.image.start]`
```
- End of stream is detected automatically when the Centrifugo channel closes.
Optionally, you may send 
```json
{
  "channel": "xxxx",
  "delta": "",
  "finished":true
}
```
 to signal completion.
- Recommended chunk size: 50–800 characters.
- Avoid chunks smaller than 10 characters or larger than 1 KB.
- Stream as soon as chunks are ready — no batching delays.
----
# 🧱 Recommended Stream Sequences
## 1️⃣ Progressive Text
 ```text
  Hello, I’m analyzing your request...
Here are some suggestions:
- Option A
- Option B

  ```
  ## 2️⃣ Image Placeholder → Final Image
  ```text
[lexia.loading.image.start][lexia.loading.image.end]
[lexia.image.start]https://cdn.example.com/result.png[lexia.image.end]

  ```
## 3️⃣ Video Placeholder → Final Video
```text
[lexia.loading.video.start][lexia.loading.video.end]
[lexia.video.start]https://cdn.example.com/demo.mp4[lexia.video.end]

```

## 4️⃣ YouTube Example
```text
[lexia.loading.video.start][lexia.loading.video.end]
[lexia.youtube.start]https://www.youtube.com/watch?v=ABC123XYZ[lexia.youtube.end]
```
## 5️⃣ Code Block (Progressive)

```js
console.log('streaming line 1')
console.log('streaming line 2')
```
## 6️⃣ Full Example Stream

```text
[lexia.loading.start]
Analyzing your input...
[lexia.loading.image.start][lexia.loading.image.end]
Here’s what I found:
[lexia.image.start]https://cdn.example.com/chart.png[lexia.image.end]
And here’s a code sample:
"```py
print("done")
```"
[lexia.loading.video.start][lexia.loading.video.end]
[lexia.video.start]https://cdn.example.com/chart.video[lexia.video.end]


[lexia.loading.video.start][lexia.loading.video.end]
[lexia.youtube.start]https://cdn.example.com/chart.video[lexia.youtube.end]


[lexia.loading.image.start][lexia.loading.image.end]
[lexia.image.start]https://cdn.example.com/chart.png[lexia.image.end]
placeholder image1



[lexia.loading.image.start][lexia.loading.image.end]
[lexia.image.start]https://cdn.example.com/chart2.png[lexia.image.end]
placeholder image2





[lexia.loading.end]
```
---


# 💡 Summary

The agent only needs to emit structured text that follows this Markdown + Lexia markdown convention.

No need for:
  - Metadata

  - HTML

  - Extra JSON fields beyond "delta"



The frontend automatically detects markdown and renders:

- Markdown text

- Code blocks

- Images, videos, YouTube embeds

- Loading placeholders

✅ This protocol ensures clean separation between backend generation and frontend rendering while maintaining smooth, real-time streaming behavior using Centrifugo.

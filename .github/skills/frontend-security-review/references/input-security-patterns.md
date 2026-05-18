# Input Security Patterns

Safe patterns for handling user input across front-end frameworks. Use during Step 2 and Step 3 of the Front-End Security Review.

---

## React

### Text Rendering — Always Use JSX Auto-Escaping

```tsx
// ✅ Safe — JSX auto-escapes text content
const UserGreeting = ({ name }: { name: string }) => (
  <p>Welcome, {name}</p>
);

// ❌ Unsafe — bypasses React's escaping, XSS risk
const UserGreeting = ({ name }: { name: string }) => (
  <p dangerouslySetInnerHTML={{ __html: `Welcome, ${name}` }} />
);
```

### When HTML Rendering Is Required (dangerouslySetInnerHTML)

```tsx
// ✅ Sanitize first with DOMPurify
import DOMPurify from 'dompurify';

const RichContent = ({ html }: { html: string }) => (
  <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
);
```

### Controlled Inputs — Validate on Change

```tsx
// ✅ Validate and constrain input before updating state
const [quantity, setQuantity] = useState<number>(1);

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  const value = parseInt(e.target.value, 10);
  if (!isNaN(value) && value >= 1 && value <= 100) {
    setQuantity(value);
  }
};

<input type="number" value={quantity} onChange={handleChange} min={1} max={100} />
```

### Safe URL Construction

```tsx
// ✅ Validate URL scheme before using in href
const SafeLink = ({ url, label }: { url: string; label: string }) => {
  const isSafe = url.startsWith('https://') || url.startsWith('/');
  return isSafe
    ? <a href={url}>{label}</a>
    : <span>{label}</span>; // Reject unsafe schemes like javascript: or data:
};
```

---

## Vue 3

### Text Rendering — Use Mustache Syntax (Auto-Escaped)

```vue
<!-- ✅ Safe — mustache auto-escapes -->
<template>
  <p>Welcome, {{ userName }}</p>
</template>

<!-- ❌ Unsafe — v-html does NOT escape, XSS risk -->
<template>
  <p v-html="`Welcome, ${userName}`"></p>
</template>
```

### When v-html Is Required

```vue
<template>
  <!-- ✅ Sanitize first -->
  <div v-html="sanitizedContent"></div>
</template>

<script setup lang="ts">
import DOMPurify from 'dompurify';
import { computed } from 'vue';

const props = defineProps<{ rawHtml: string }>();
const sanitizedContent = computed(() => DOMPurify.sanitize(props.rawHtml));
</script>
```

### Input Validation with v-model

```vue
<template>
  <input v-model="email" type="email" maxlength="254" @blur="validateEmail" />
  <span v-if="emailError">{{ emailError }}</span>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const email = ref('');
const emailError = ref('');

const validateEmail = () => {
  const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  emailError.value = pattern.test(email.value) ? '' : 'Invalid email address';
};
</script>
```

---

## Angular

### Text Rendering — Use Interpolation (Auto-Escaped)

```html
<!-- ✅ Safe — Angular interpolation auto-escapes -->
<p>Welcome, {{ userName }}</p>

<!-- ❌ Unsafe — bypasses Angular's DomSanitizer -->
<p [innerHTML]="userName"></p>
```

### When [innerHTML] Is Required

```typescript
// ✅ Use Angular's DomSanitizer — but only for trusted sources
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-rich-content',
  template: '<div [innerHTML]="safeHtml"></div>'
})
export class RichContentComponent {
  safeHtml: SafeHtml;

  constructor(private sanitizer: DomSanitizer) {}

  @Input() set html(value: string) {
    // Only use bypassSecurityTrustHtml for content from fully trusted sources
    // For user-generated content, sanitize with DOMPurify first
    this.safeHtml = this.sanitizer.bypassSecurityTrustHtml(
      DOMPurify.sanitize(value)
    );
  }
}
```

### Reactive Form Validation

```typescript
// ✅ Use Angular Validators — enforce at the form layer
import { FormBuilder, Validators } from '@angular/forms';

@Component({ ... })
export class OrderFormComponent {
  form = this.fb.group({
    email: ['', [Validators.required, Validators.email, Validators.maxLength(254)]],
    quantity: [1, [Validators.required, Validators.min(1), Validators.max(100)]],
    notes: ['', [Validators.maxLength(500)]]
  });

  constructor(private fb: FormBuilder) {}
}
```

---

## Vanilla JavaScript / TypeScript

### Text Rendering

```javascript
// ✅ Safe
element.textContent = userInput;

// ❌ Unsafe — XSS risk
element.innerHTML = userInput;
```

### When HTML Rendering Is Required

```javascript
// ✅ Sanitize with DOMPurify
import DOMPurify from 'dompurify';

element.innerHTML = DOMPurify.sanitize(userInput, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a'],
  ALLOWED_ATTR: ['href']
});
```

### URL Validation Before Assignment

```javascript
// ✅ Validate scheme before using in href or src
function isSafeUrl(url) {
  try {
    const parsed = new URL(url, window.location.origin);
    return ['https:', 'http:'].includes(parsed.protocol);
  } catch {
    return false;
  }
}

if (isSafeUrl(userProvidedUrl)) {
  anchor.href = userProvidedUrl;
}
```

### Input Sanitization Utility

```typescript
// ✅ Strip dangerous characters from plain-text user input
function sanitizePlainText(input: string, maxLength: number = 255): string {
  return input
    .trim()
    .slice(0, maxLength)
    .replace(/[<>"'`]/g, ''); // Remove characters with HTML significance
}
```

---

## File Upload Validation

```typescript
// ✅ Validate MIME type, extension, and size before uploading
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
const ALLOWED_EXTENSIONS = ['.jpg', '.jpeg', '.png', '.webp'];
const MAX_SIZE_BYTES = 5 * 1024 * 1024; // 5 MB

function validateFile(file: File): string | null {
  const ext = file.name.toLowerCase().slice(file.name.lastIndexOf('.'));

  if (!ALLOWED_TYPES.includes(file.type)) {
    return `File type not allowed: ${file.type}`;
  }
  if (!ALLOWED_EXTENSIONS.includes(ext)) {
    return `File extension not allowed: ${ext}`;
  }
  if (file.size > MAX_SIZE_BYTES) {
    return `File exceeds maximum size of 5 MB`;
  }
  return null; // Valid
}
```

---

## DOMPurify Configuration Reference

```typescript
import DOMPurify from 'dompurify';

// Strict — plain text only (strips all HTML)
DOMPurify.sanitize(input, { ALLOWED_TAGS: [], ALLOWED_ATTR: [] });

// Basic rich text — bold, italic, links (no scripts, no events)
DOMPurify.sanitize(input, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'ul', 'ol', 'li', 'p', 'br', 'a'],
  ALLOWED_ATTR: ['href'],
  ALLOW_DATA_ATTR: false
});

// Force all links to open in a new tab safely
DOMPurify.addHook('afterSanitizeAttributes', (node) => {
  if (node.tagName === 'A') {
    node.setAttribute('target', '_blank');
    node.setAttribute('rel', 'noopener noreferrer');
  }
});
```

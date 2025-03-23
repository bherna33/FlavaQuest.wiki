## InputBox Component (`InputBox.tsx`)
The `InputBox.tsx` file defines a styled input field with a title.

### InputBox (`InputBox`)
A reusable text input field component with a placeholder and title.

#### Props
| Prop         | Type     | Description |
|-------------|---------|-------------|
| `placeholder` | `string` | Placeholder text displayed inside the input field. |
| `title` | `string` | Label for the input field. |
| `textStyles` | `string` | Custom styles for the title text. |

#### Example Usage
```tsx
import { InputBox } from "@/components/UI";

<InputBox
  placeholder="Enter your name"
  title="Name"
  textStyles="text-lg font-bold"
/>
```

---

### Behavior
- Uses React state to manage input value.
- Displays the entered text below the input field.
- Supports dynamic styling through the `textStyles` prop.

---

## SearchBar Component (`SearchBar.tsx`)
The `SearchBar.tsx` file defines a simple search input field.

### SearchBar (`SearchBar`)
A minimalistic search input component.

#### **🛠 Props**
| Prop         | Type     | Description |
|-------------|---------|-------------|
| `placeholder` | `string` | Placeholder text for the search bar. |

#### Example Usage
```tsx
import { SearchBar } from "@/components/UI";

<SearchBar placeholder="Search for items..." />
```

---

### Behavior
- Styled as a rounded input field with padding.
- Displays placeholder text in gray.


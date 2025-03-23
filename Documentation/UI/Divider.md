## Divider Component (`Divider.tsx`)
The `Divider.tsx` file defines a simple horizontal divider component and an "or" divider component.

### Divider (`Divider`)
A reusable horizontal line component to separate sections visually.

#### Props
| Prop           | Type     | Description |
|---------------|---------|-------------|
| `borderStyles` | `string` | Additional border styles for customization. |

#### Example Usage
```tsx
import { Divider } from "@/components/UI";

<Divider borderStyles="border-gray-400" />
```

### OrDivider (`OrDivider`)
A special divider that displays the word "or" in the center.

#### Example Usage
```tsx
import { OrDivider } from "@/components/UI/Divider";

<OrDivider />
```

### How It Works
- The `Divider` component creates a full-width horizontal line.
- The `OrDivider` component wraps the `Divider` and overlays a centered "or" text element.


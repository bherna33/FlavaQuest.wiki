## Carousel Component (`Carousel.tsx`)
The `Carousel.tsx` file defines a horizontally scrollable carousel that displays a list of React components.

---

### Carousel (`Carousel`)
This component allows users to scroll through multiple items horizontally.

#### Props
| Prop     | Type               | Description |
|----------|--------------------|-------------|
| `items`  | `React.ReactNode[]` | An array of React elements to be displayed in the carousel. |

#### Example Usage
```tsx
import { Carousel } from "@/components/UI";
import { View, Text } from "react-native";

<Carousel 
  items={[
    <View className="bg-red-500 p-4 m-2 rounded-lg"><Text className="text-white">Item 1</Text></View>,
    <View className="bg-blue-500 p-4 m-2 rounded-lg"><Text className="text-white">Item 2</Text></View>,
    <View className="bg-green-500 p-4 m-2 rounded-lg"><Text className="text-white">Item 3</Text></View>
  ]} 
/>
```

---

### Scroll Behavior
- The `ScrollView` is set to `horizontal` mode.
- `showsHorizontalScrollIndicator` is disabled to keep the UI clean.
- Items are wrapped inside individual `View` components.

---

## Best Practices
- Ensure `items` contain valid React components.
- Wrap each item inside a `View` to prevent layout inconsistencies.
- Use `className` for styling and spacing between items.


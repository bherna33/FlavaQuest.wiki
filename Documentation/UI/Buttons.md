##  Button Components (`Button.tsx`)

The `Button.tsx` file defines three types of buttons used throughout the app:

1. **Standard Button:** A customizable button with haptic feedback.
2. **Route Button:** A button that navigates to a specific route using Expo Router.
3. **Icon Button:** A button that displays an icon and triggers an action.

---

###  Standard Button 

This button is a basic touchable button with text, customizable styles, and haptic feedback when pressed.

#### **Props**

| Prop           | Type          | Description                                               |
| -------------- | ------------- | --------------------------------------------------------- |
| `title`        | `string`      | The text displayed on the button.                         |
| `buttonStyles` | `string`      | Tailwind CSS classes for button styling.                  |
| `textStyles`   | `string?`     | (Optional) Tailwind CSS classes for text styling.         |
| `onPress`      | `() => void?` | (Optional) Function triggered when the button is clicked. |

#### **Example Usage**

```tsx
import { Button } from "@/components/UI/Button";

<Button
  title="Click Me"
  buttonStyles="bg-blue-500 px-4 py-2 rounded-lg"
  textStyles="text-white text-lg"
  onPress={() => console.log("Button Pressed")}
/>
```

---

### **Route Button**

This button navigates to a specific route using `expo-router` and displays text.

#### **Props**

| Prop    | Type                 | Description                           |
| ------- | -------------------- | ------------------------------------- |
| `route` | `RelativePathString` | The destination route for navigation. |
| `text`  | `string`             | The text displayed inside the button. |

#### **Example Usage**

```tsx
import { RouteButton } from "@/components/UI/Button";

<RouteButton route="/home" text="Go to Home" />
```

---

### **Icon Button**

This button displays an icon and executes an action when pressed.

#### **Props**

| Prop              | Type         | Description                                               |
| ----------------- | ------------ | --------------------------------------------------------- |
| `icon`            | `ReactNode`  | The icon element to be displayed.                         |
| `containerStyles` | `string?`    | (Optional) Tailwind CSS classes for the button container. |
| `onPress`         | `() => void` | Function triggered when the button is clicked.            |

#### **Example Usage**

```tsx
import { IconButton } from "@/components/UI/Button";
import { FontAwesome } from "@expo/vector-icons";

<IconButton
  icon={<FontAwesome name="home" size={24} color="white" />}
  containerStyles="bg-gray-700 p-3 rounded-full"
  onPress={() => console.log("Icon Pressed")}
/>
```

---

### **Haptic Feedback**

Each button uses **Expo Haptics** to provide subtle vibrations (`Haptics.impactAsync`) when pressed, enhancing the user experience.

```tsx
import * as Haptics from 'expo-haptics';

Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
```

---

## **Best Practices**

- Use `Button` for general actions (e.g., submitting forms, confirming actions).
- Use `RouteButton` for navigation-related actions.
- Use `IconButton` when you need an icon-based trigger (e.g., menu, close buttons).
- Always define `buttonStyles` and `textStyles` using **Tailwind CSS** for consistent styling.

---

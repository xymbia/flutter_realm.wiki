# Solid Principles

Each widget should follow patterns and architectural decisions outlined by the SOLID principles. We will go through each principle and show good and
bad widget implementations based on that principle.
For the purpose of demonstration, we will consider following widget for showcasing all principles.

```
   class CustomFAB extends StatelessWidget {
   final VoidCallback onPressed;
   final IconData? icon;
   final bool isReturnFAB;

   CustomFAB({
      required this.onPressed,
      this.icon,
      this.isReturnFAB = false,
   });

   @override
   Widget build(BuildContext context) {
      final colorScheme = Theme.of(context).colorScheme;
      return FloatingActionButton(
         onPressed: onPressed,
         child: Icon(
         isReturnFAB ? Icons.keyboard_return : icon ?? Icons.add_outlined,
         size: 24.sp,
         ),
         heroTag: new Object(),
         elevation: 0.0,
         highlightElevation: 0.0,
         backgroundColor: colorScheme.secondaryContainer,
      );
   }
   }
```

## Single Responsibility

The widget should have one and only one reason to change, meaning it should focus on a single functionality.

# WRONG IMPLEMENTATION

```
   class CustomFAB extends StatelessWidget {
   final VoidCallback onPressed;
   final IconData? icon;
   final bool isReturnFAB;

   CustomFAB({
      required this.onPressed,
      this.icon,
      this.isReturnFAB = false,
   });

   @override
   Widget build(BuildContext context) {
      final colorScheme = Theme.of(context).colorScheme;
      return FloatingActionButton(
         onPressed: onPressed,
         child: Icon(
         isReturnFAB ? Icons.keyboard_return : icon ?? Icons.add_outlined,
         size: 24.sp,
         ),
         heroTag: new Object(),
         elevation: 0.0,
         highlightElevation: 0.0,
         backgroundColor: colorScheme.secondaryContainer,
      );
   }
   }
```

Problems with above widget:

1. Decides what icon to display (isReturnFAB vs icon logic).
2. Relies on external logic (isReturnFAB) tightly coupled with UI.
3. Manages the visual appearance, including the theme and styling.

# CORRECT IMPLEMENTATION

Step 1: Create a FAB Icon Selector

```
   class FABIcon extends StatelessWidget {
   final IconData? icon;
   final bool isReturnFAB;

   FABIcon({this.icon, this.isReturnFAB = false});

   @override
   Widget build(BuildContext context) {
      return Icon(
         isReturnFAB ? Icons.keyboard_return : icon ?? Icons.add_outlined,
         size: 24.0,
      );
   }
   }
```

Step 2: Create a FAB Styling Wrapper

```
   class FABStyler extends StatelessWidget {
   final Widget child;
   final VoidCallback onPressed;

   FABStyler({required this.child, required this.onPressed});

   @override
   Widget build(BuildContext context) {
      final colorScheme = Theme.of(context).colorScheme;
      return FloatingActionButton(
         onPressed: onPressed,
         child: child,
         heroTag: Object(),
         elevation: 0.0,
         highlightElevation: 0.0,
         backgroundColor: colorScheme.secondaryContainer,
      );
   }
   }
```

Step 3: Combine Components in the CustomFAB

```
   class CustomFAB extends StatelessWidget {
   final VoidCallback onPressed;
   final IconData? icon;
   final bool isReturnFAB;

   CustomFAB({
      required this.onPressed,
      this.icon,
      this.isReturnFAB = false,
   });

   @override
   Widget build(BuildContext context) {
      return FABStyler(
         onPressed: onPressed,
         child: FABIcon(
         icon: icon,
         isReturnFAB: isReturnFAB,
         ),
      );
   }
   }
```

## Open/Closed Principle

A class/module should be open for extension but closed for modification

# WRONG IMPLEMENTATION

```
   class CustomFAB extends StatelessWidget {
   final VoidCallback onPressed;
   final IconData? icon;
   final bool isReturnFAB;
   final bool isCancelFAB;

   CustomFAB({
      required this.onPressed,
      this.icon,
      this.isReturnFAB = false,
      this.isCancelFAB = false,
   });

   @override
   Widget build(BuildContext context) {
      final colorScheme = Theme.of(context).colorScheme;
      return FloatingActionButton(
         onPressed: onPressed,
         child: Icon(
         isReturnFAB
               ? Icons.keyboard_return
               : isCancelFAB
                  ? Icons.cancel
                  : icon ?? Icons.add_outlined,
         size: 24.0,
         ),
         heroTag: Object(),
         elevation: 0.0,
         highlightElevation: 0.0,
         backgroundColor: colorScheme.secondaryContainer,
      );
   }
   }
```

Problems with above widget:

1. Adding a new FAB type requires modifying this class by introducing another boolean or condition.
2. The conditions for different types of FABs become more complex as new types are added.
3. The widget becomes a block of code that handles multiple responsibilities.

# CORRECT IMPLEMENTATION

Step 1: Define an Interface for FAB Icon Selection

```
   abstract class FABIconStrategy {
   Icon buildIcon();
   }
```

Step 2: Implement Different Icon Strategies

```
   class ReturnFABIconStrategy implements FABIconStrategy {
   @override
   Icon buildIcon() {
      return Icon(Icons.keyboard_return, size: 24.0);
   }
   }

   class CancelFABIconStrategy implements FABIconStrategy {
   @override
   Icon buildIcon() {
      return Icon(Icons.cancel, size: 24.0);
   }
   }

   class DefaultFABIconStrategy implements FABIconStrategy {
   @override
   Icon buildIcon() {
      return Icon(Icons.add_outlined, size: 24.0);
   }
   }
```

Step 3: Update the CustomFAB

```
   class CustomFAB extends StatelessWidget {
   final VoidCallback onPressed;
   final FABIconStrategy iconStrategy;

   CustomFAB({
      required this.onPressed,
      required this.iconStrategy,
   });

   @override
   Widget build(BuildContext context) {
      final colorScheme = Theme.of(context).colorScheme;
      return FloatingActionButton(
         onPressed: onPressed,
         child: iconStrategy.buildIcon(),
         heroTag: Object(),
         elevation: 0.0,
         highlightElevation: 0.0,
         backgroundColor: colorScheme.secondaryContainer,
      );
   }
   }
```

Step 4: Use the CustomFAB with Different Strategies

```
   class MyScreen extends StatelessWidget {
   @override
   Widget build(BuildContext context) {
      return Scaffold(
         floatingActionButton: Column(
         mainAxisSize: MainAxisSize.min,
         children: [
            CustomFAB(
               onPressed: () => print("Return FAB pressed"),
               iconStrategy: ReturnFABIconStrategy(),
            ),
            SizedBox(height: 16),
            CustomFAB(
               onPressed: () => print("Cancel FAB pressed"),
               iconStrategy: CancelFABIconStrategy(),
            ),
            SizedBox(height: 16),
            CustomFAB(
               onPressed: () => print("Default FAB pressed"),
               iconStrategy: DefaultFABIconStrategy(),
            ),
         ],
         ),
      );
   }
   }
```

## Liskov Substitution Principle

Objects of a superclass should be replaceable with objects of a subclass without changing the required properties of the program

# WRONG IMPLEMENTATION

```
   class CustomFAB extends StatelessWidget {
   final VoidCallback onPressed;
   final FABIconStrategy iconStrategy;

   CustomFAB({
      required this.onPressed,
      required this.iconStrategy,
   });

   @override
   Widget build(BuildContext context) {
      final colorScheme = Theme.of(context).colorScheme;
      return FloatingActionButton(
         onPressed: onPressed,
         child: iconStrategy.buildIcon(),
         heroTag: Object(),
         elevation: 0.0,
         highlightElevation: 0.0,
         backgroundColor: colorScheme.secondaryContainer,
      );
   }
   }

   // Violating LSP: Modifies behavior in an unexpected way
   class DisabledFAB extends CustomFAB {
   DisabledFAB() : super(onPressed: () {}, iconStrategy: DefaultFABIconStrategy());

   @override
   Widget build(BuildContext context) {
      // Overriding behavior to disable FAB
      return FloatingActionButton(
         onPressed: null, // Disabled FAB
         child: iconStrategy.buildIcon(),
         backgroundColor: Colors.grey, // Changes color unexpectedly
      );
   }
   }
```

Problems with above widget:

1. Replacing CustomFAB with DisabledFAB breaks the expected behavior because onPressed is unexpectedly disabled.
2. CustomFAB guarantees an active onPressed function, but DisabledFAB nullifies it, violating the principle.
3. Anywhere CustomFAB is used, substituting DisabledFAB will lead to unexpected results.

# CORRECT IMPLEMENTATION

```
class CustomFAB extends StatelessWidget {
  final VoidCallback onPressed;
  final FABIconStrategy iconStrategy;

  CustomFAB({
    required this.onPressed,
    required this.iconStrategy,
  });

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    return FloatingActionButton(
      onPressed: onPressed,
      child: iconStrategy.buildIcon(),
      heroTag: Object(),
      elevation: 0.0,
      highlightElevation: 0.0,
      backgroundColor: colorScheme.secondaryContainer,
    );
  }
}

// Extends behavior while maintaining substitutability
class ThemedFAB extends CustomFAB {
  final Color backgroundColor;

  ThemedFAB({
    required VoidCallback onPressed,
    required FABIconStrategy iconStrategy,
    required this.backgroundColor,
  }) : super(onPressed: onPressed, iconStrategy: iconStrategy);

  @override
  Widget build(BuildContext context) {
    return FloatingActionButton(
      onPressed: onPressed,
      child: iconStrategy.buildIcon(),
      backgroundColor: backgroundColor, // Uses the specified background color
      heroTag: Object(),
      elevation: 0.0,
      highlightElevation: 0.0,
    );
  }
}
```

The ThemedFAB can substitute CustomFAB without breaking the expected behavior.

```
class MyScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      floatingActionButton: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          // Using CustomFAB
          CustomFAB(
            onPressed: () => print("Default FAB pressed"),
            iconStrategy: DefaultFABIconStrategy(),
          ),
          SizedBox(height: 16),
          // Substituting ThemedFAB for CustomFAB
          ThemedFAB(
            onPressed: () => print("Themed FAB pressed"),
            iconStrategy: ReturnFABIconStrategy(),
            backgroundColor: Colors.blue, // Custom theme
          ),
        ],
      ),
    );
  }
}
```

## Interface Segregation Principle

A class should not be forced to implement interfaces it does not use

# WRONG IMPLEMENTATION

```
class CustomFAB extends StatelessWidget {
  final VoidCallback onPressed;
  final IconData? icon;
  final bool isThemed;
  final Color? customBackgroundColor;
  final bool showLabel;
  final String? label;

  CustomFAB({
    required this.onPressed,
    this.icon,
    this.isThemed = false,
    this.customBackgroundColor,
    this.showLabel = false,
    this.label,
  });

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    return FloatingActionButton.extended(
      onPressed: onPressed,
      label: showLabel ? Text(label ?? '') : null,
      icon: Icon(icon ?? Icons.add_outlined),
      backgroundColor:
          isThemed ? customBackgroundColor ?? colorScheme.secondaryContainer : colorScheme.primaryContainer,
    );
  }
}
```

Problems with above widget:

1. Not all FABs require a label or theming. However, every instance of CustomFAB must deal with these properties, even when they are irrelevant.
2. Combining multiple responsibilities (handling labels, themes, and icons).
3. Clients have to interact with properties that are not relevant to their specific use case.

# CORRECT IMPLEMENTATION

Step 1: Create Focused Base Widgets

```
class BaseFAB extends StatelessWidget {
  final VoidCallback onPressed;
  final Icon icon;
  final Color backgroundColor;

  BaseFAB({
    required this.onPressed,
    required this.icon,
    required this.backgroundColor,
  });

  @override
  Widget build(BuildContext context) {
    return FloatingActionButton(
      onPressed: onPressed,
      child: icon,
      backgroundColor: backgroundColor,
    );
  }
}
```

Step 2: Add Extended Widgets for Specific Use Cases

Themed FAB:

```
class ThemedFAB extends StatelessWidget {
  final VoidCallback onPressed;
  final Icon icon;

  ThemedFAB({
    required this.onPressed,
    required this.icon,
  });

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    return BaseFAB(
      onPressed: onPressed,
      icon: icon,
      backgroundColor: colorScheme.secondaryContainer,
    );
  }
}
```

Labeled FAB:

```
class LabeledFAB extends StatelessWidget {
  final VoidCallback onPressed;
  final Icon icon;
  final String label;
  final Color backgroundColor;

  LabeledFAB({
    required this.onPressed,
    required this.icon,
    required this.label,
    required this.backgroundColor,
  });

  @override
  Widget build(BuildContext context) {
    return FloatingActionButton.extended(
      onPressed: onPressed,
      icon: icon,
      label: Text(label),
      backgroundColor: backgroundColor,
    );
  }
}
```

Step 3: Use Widgets Based on Specific Needs

```
class MyScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      floatingActionButton: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          // Basic FAB
          BaseFAB(
            onPressed: () => print("Base FAB pressed"),
            icon: Icon(Icons.add_outlined),
            backgroundColor: Colors.blue,
          ),
          SizedBox(height: 16),
          // Themed FAB
          ThemedFAB(
            onPressed: () => print("Themed FAB pressed"),
            icon: Icon(Icons.keyboard_return),
          ),
          SizedBox(height: 16),
          // Labeled FAB
          LabeledFAB(
            onPressed: () => print("Labeled FAB pressed"),
            icon: Icon(Icons.save),
            label: "Save",
            backgroundColor: Colors.green,
          ),
        ],
      ),
    );
  }
}
```
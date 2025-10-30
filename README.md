# Flutter Design System Workshop: From Props to Theme Extensions

## Workshop Overview
Learn how to evolve from prop-based styling to a theme-driven design system with Widgetbook integration.

---

## Part 1: Component Evolution - From Props to Theme

### Step 1.1: Create a New Flutter Project
```bash
flutter create design_system_workshop
cd design_system_workshop
```

### Step 1.2: Simple Component with Props

Create `lib/props_example.dart`:
```dart
import 'package:flutter/material.dart';

/// A button component where ALL styling is passed via constructor
class PropsButton extends StatelessWidget {
  final String label;
  final VoidCallback? onPressed;
  final Color backgroundColor;
  final Color textColor;
  final double borderRadius;
  final EdgeInsets padding;
  final TextStyle textStyle;
  final double elevation;
  final Color shadowColor;
  final Border? border;

  const PropsButton({
    super.key,
    required this.label,
    required this.onPressed,
    required this.backgroundColor,
    required this.textColor,
    required this.borderRadius,
    required this.padding,
    required this.textStyle,
    required this.elevation,
    required this.shadowColor,
    this.border,
  });

  @override
  Widget build(BuildContext context) {
    return Material(
      elevation: elevation,
      shadowColor: shadowColor,
      borderRadius: BorderRadius.circular(borderRadius),
      color: backgroundColor,
      child: InkWell(
        onTap: onPressed,
        borderRadius: BorderRadius.circular(borderRadius),
        child: Container(
          padding: padding,
          decoration: BoxDecoration(
            border: border,
            borderRadius: BorderRadius.circular(borderRadius),
          ),
          child: Text(
            label,
            style: textStyle.copyWith(color: textColor),
          ),
        ),
      ),
    );
  }
}

// Usage example - Look how messy this gets!
class PropsExample extends StatelessWidget {
  const PropsExample({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            PropsButton(
              label: 'Primary Button',
              onPressed: () {},
              backgroundColor: Colors.blue,
              textColor: Colors.white,
              borderRadius: 8,
              padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 12),
              textStyle: const TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
              elevation: 2,
              shadowColor: Colors.black26,
            ),
            const SizedBox(height: 16),
            PropsButton(
              label: 'Secondary Button',
              onPressed: () {},
              backgroundColor: Colors.white,
              textColor: Colors.blue,
              borderRadius: 8,
              padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 12),
              textStyle: const TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
              elevation: 0,
              shadowColor: Colors.transparent,
              border: Border.all(color: Colors.blue, width: 2),
            ),
          ],
        ),
      ),
    );
  }
}
```

### Step 1.3: Same Component with Theme Extensions

Create `lib/theme_example.dart`:
```dart
import 'package:flutter/material.dart';

/// First, define our theme extension
@immutable
class ButtonThemeData extends ThemeExtension<ButtonThemeData> {
  final Color? primaryBackground;
  final Color? primaryText;
  final Color? secondaryBackground;
  final Color? secondaryText;
  final Color? borderColor;
  final double? borderRadius;
  final EdgeInsets? padding;
  final TextStyle? textStyle;
  final double? elevation;

  const ButtonThemeData({
    this.primaryBackground,
    this.primaryText,
    this.secondaryBackground,
    this.secondaryText,
    this.borderColor,
    this.borderRadius,
    this.padding,
    this.textStyle,
    this.elevation,
  });

  @override
  ButtonThemeData copyWith({
    Color? primaryBackground,
    Color? primaryText,
    Color? secondaryBackground,
    Color? secondaryText,
    Color? borderColor,
    double? borderRadius,
    EdgeInsets? padding,
    TextStyle? textStyle,
    double? elevation,
  }) {
    return ButtonThemeData(
      primaryBackground: primaryBackground ?? this.primaryBackground,
      primaryText: primaryText ?? this.primaryText,
      secondaryBackground: secondaryBackground ?? this.secondaryBackground,
      secondaryText: secondaryText ?? this.secondaryText,
      borderColor: borderColor ?? this.borderColor,
      borderRadius: borderRadius ?? this.borderRadius,
      padding: padding ?? this.padding,
      textStyle: textStyle ?? this.textStyle,
      elevation: elevation ?? this.elevation,
    );
  }

  @override
  ThemeExtension<ButtonThemeData> lerp(
    covariant ThemeExtension<ButtonThemeData>? other,
    double t,
  ) {
    if (other is! ButtonThemeData) return this;
    
    return ButtonThemeData(
      primaryBackground: Color.lerp(primaryBackground, other.primaryBackground, t),
      primaryText: Color.lerp(primaryText, other.primaryText, t),
      secondaryBackground: Color.lerp(secondaryBackground, other.secondaryBackground, t),
      secondaryText: Color.lerp(secondaryText, other.secondaryText, t),
      borderColor: Color.lerp(borderColor, other.borderColor, t),
      borderRadius: t < 0.5 ? borderRadius : other.borderRadius,
      padding: t < 0.5 ? padding : other.padding,
      textStyle: TextStyle.lerp(textStyle, other.textStyle, t),
      elevation: t < 0.5 ? elevation : other.elevation,
    );
  }

  static const light = ButtonThemeData(
    primaryBackground: Color(0xFF2196F3),
    primaryText: Colors.white,
    secondaryBackground: Colors.white,
    secondaryText: Color(0xFF2196F3),
    borderColor: Color(0xFF2196F3),
    borderRadius: 8,
    padding: EdgeInsets.symmetric(horizontal: 24, vertical: 12),
    textStyle: TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
    elevation: 2,
  );

  static const dark = ButtonThemeData(
    primaryBackground: Color(0xFF90CAF9),
    primaryText: Color(0xFF0D47A1),
    secondaryBackground: Color(0xFF1E1E1E),
    secondaryText: Color(0xFF90CAF9),
    borderColor: Color(0xFF90CAF9),
    borderRadius: 8,
    padding: EdgeInsets.symmetric(horizontal: 24, vertical: 12),
    textStyle: TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
    elevation: 2,
  );
}

/// Button that uses theme extension
enum ButtonVariant { primary, secondary }

class ThemedButton extends StatelessWidget {
  final String label;
  final VoidCallback? onPressed;
  final ButtonVariant variant;

  const ThemedButton({
    super.key,
    required this.label,
    required this.onPressed,
    this.variant = ButtonVariant.primary,
  });

  @override
  Widget build(BuildContext context) {
    final buttonTheme = Theme.of(context).extension<ButtonThemeData>()!;
    
    final backgroundColor = variant == ButtonVariant.primary
        ? buttonTheme.primaryBackground!
        : buttonTheme.secondaryBackground!;
    
    final textColor = variant == ButtonVariant.primary
        ? buttonTheme.primaryText!
        : buttonTheme.secondaryText!;
    
    final elevation = variant == ButtonVariant.primary
        ? buttonTheme.elevation!
        : 0.0;
    
    final border = variant == ButtonVariant.secondary
        ? Border.all(color: buttonTheme.borderColor!, width: 2)
        : null;

    return Material(
      elevation: elevation,
      borderRadius: BorderRadius.circular(buttonTheme.borderRadius!),
      color: backgroundColor,
      child: InkWell(
        onTap: onPressed,
        borderRadius: BorderRadius.circular(buttonTheme.borderRadius!),
        child: Container(
          padding: buttonTheme.padding,
          decoration: BoxDecoration(
            border: border,
            borderRadius: BorderRadius.circular(buttonTheme.borderRadius!),
          ),
          child: Text(
            label,
            style: buttonTheme.textStyle!.copyWith(color: textColor),
          ),
        ),
      ),
    );
  }
}

// Usage example - Much cleaner!
class ThemeExample extends StatelessWidget {
  const ThemeExample({super.key});

  @override
  Widget build(BuildContext context) {
    return Theme(
      data: Theme.of(context).copyWith(
        extensions: [ButtonThemeData.light],
      ),
      child: Scaffold(
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              ThemedButton(
                label: 'Primary Button',
                onPressed: () {},
                variant: ButtonVariant.primary,
              ),
              const SizedBox(height: 16),
              ThemedButton(
                label: 'Secondary Button',
                onPressed: () {},
                variant: ButtonVariant.secondary,
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## Part 2: Building a Simple Design System

### Step 2.1: Create Design System Structure

Create the following folder structure:
```
lib/
├── design_system/
│   ├── tokens/
│   │   ├── colors.dart
│   │   ├── typography.dart
│   │   └── effects.dart
│   ├── theme/
│   │   └── app_theme.dart
│   └── components/
│       ├── button.dart
│       └── card.dart
```

### Step 2.2: Color Tokens

Create `lib/design_system/tokens/colors.dart`:
```dart
import 'package:flutter/material.dart';

/// Design System Color Tokens
class DSColors {
  // Primary colors
  static const Color primary = Color(0xFF6366F1);     // Indigo
  static const Color onPrimary = Color(0xFFFFFFFF);   // White
  
  // Surface colors
  static const Color surface = Color(0xFFFFFFFF);     // White
  static const Color onSurface = Color(0xFF1F2937);   // Gray 800
  
  // Background colors
  static const Color background = Color(0xFFF9FAFB);  // Gray 50
  static const Color onBackground = Color(0xFF111827); // Gray 900
  
  // Error colors
  static const Color error = Color(0xFFEF4444);       // Red
  static const Color onError = Color(0xFFFFFFFF);     // White
  
  // Border color
  static const Color border = Color(0xFFE5E7EB);      // Gray 200
}

/// Dark theme colors
class DSColorsDark {
  static const Color primary = Color(0xFF818CF8);     // Indigo 400
  static const Color onPrimary = Color(0xFF1E1B4B);   // Indigo 950
  
  static const Color surface = Color(0xFF1F2937);     // Gray 800
  static const Color onSurface = Color(0xFFF9FAFB);   // Gray 50
  
  static const Color background = Color(0xFF111827);  // Gray 900
  static const Color onBackground = Color(0xFFF9FAFB); // Gray 50
  
  static const Color error = Color(0xFFF87171);       // Red 400
  static const Color onError = Color(0xFF7F1D1D);     // Red 950
  
  static const Color border = Color(0xFF374151);      // Gray 700
}
```

### Step 2.3: Typography Tokens

Create `lib/design_system/tokens/typography.dart`:
```dart
import 'package:flutter/material.dart';

/// Design System Typography Tokens
class DSTypography {
  // Headline - for primary headings
  static const TextStyle headline = TextStyle(
    fontSize: 32,
    fontWeight: FontWeight.w700,
    height: 1.2,
    letterSpacing: -0.5,
  );
  
  // Body - for body text
  static const TextStyle body = TextStyle(
    fontSize: 16,
    fontWeight: FontWeight.w400,
    height: 1.5,
    letterSpacing: 0,
  );
  
  // Label - for buttons and small UI elements
  static const TextStyle label = TextStyle(
    fontSize: 14,
    fontWeight: FontWeight.w500,
    height: 1.4,
    letterSpacing: 0.1,
  );
}
```

### Step 2.4: Effect Tokens

Create `lib/design_system/tokens/effects.dart`:
```dart
import 'package:flutter/material.dart';

/// Design System Effect Tokens
class DSEffects {
  // Elevation shadows
  static const List<BoxShadow> elevationLow = [
    BoxShadow(
      color: Color(0x1A000000),
      blurRadius: 4,
      offset: Offset(0, 2),
    ),
  ];
  
  static const List<BoxShadow> elevationMedium = [
    BoxShadow(
      color: Color(0x1A000000),
      blurRadius: 12,
      offset: Offset(0, 4),
    ),
  ];
  
  static const List<BoxShadow> elevationHigh = [
    BoxShadow(
      color: Color(0x1A000000),
      blurRadius: 24,
      offset: Offset(0, 8),
    ),
  ];
  
  // Border radius
  static const BorderRadius radiusSmall = BorderRadius.all(Radius.circular(4));
  static const BorderRadius radiusMedium = BorderRadius.all(Radius.circular(8));
  static const BorderRadius radiusLarge = BorderRadius.all(Radius.circular(16));
  
  // Transitions
  static const Duration durationQuick = Duration(milliseconds: 150);
  static const Duration durationNormal = Duration(milliseconds: 250);
  static const Duration durationSlow = Duration(milliseconds: 350);
  
  static const Curve curveDefault = Curves.easeInOut;
}
```

### Step 2.5: Theme Configuration

Create `lib/design_system/theme/app_theme.dart`:
```dart
import 'package:flutter/material.dart';
import '../tokens/colors.dart';
import '../tokens/typography.dart';

/// Theme extensions for our design system
@immutable
class DSThemeExtension extends ThemeExtension<DSThemeExtension> {
  final Color primary;
  final Color onPrimary;
  final Color surface;
  final Color onSurface;
  final Color background;
  final Color onBackground;
  final Color error;
  final Color onError;
  final Color border;
  
  const DSThemeExtension({
    required this.primary,
    required this.onPrimary,
    required this.surface,
    required this.onSurface,
    required this.background,
    required this.onBackground,
    required this.error,
    required this.onError,
    required this.border,
  });
  
  @override
  DSThemeExtension copyWith({
    Color? primary,
    Color? onPrimary,
    Color? surface,
    Color? onSurface,
    Color? background,
    Color? onBackground,
    Color? error,
    Color? onError,
    Color? border,
  }) {
    return DSThemeExtension(
      primary: primary ?? this.primary,
      onPrimary: onPrimary ?? this.onPrimary,
      surface: surface ?? this.surface,
      onSurface: onSurface ?? this.onSurface,
      background: background ?? this.background,
      onBackground: onBackground ?? this.onBackground,
      error: error ?? this.error,
      onError: onError ?? this.onError,
      border: border ?? this.border,
    );
  }
  
  @override
  ThemeExtension<DSThemeExtension> lerp(
    covariant ThemeExtension<DSThemeExtension>? other,
    double t,
  ) {
    if (other is! DSThemeExtension) return this;
    
    return DSThemeExtension(
      primary: Color.lerp(primary, other.primary, t)!,
      onPrimary: Color.lerp(onPrimary, other.onPrimary, t)!,
      surface: Color.lerp(surface, other.surface, t)!,
      onSurface: Color.lerp(onSurface, other.onSurface, t)!,
      background: Color.lerp(background, other.background, t)!,
      onBackground: Color.lerp(onBackground, other.onBackground, t)!,
      error: Color.lerp(error, other.error, t)!,
      onError: Color.lerp(onError, other.onError, t)!,
      border: Color.lerp(border, other.border, t)!,
    );
  }
  
  static const light = DSThemeExtension(
    primary: DSColors.primary,
    onPrimary: DSColors.onPrimary,
    surface: DSColors.surface,
    onSurface: DSColors.onSurface,
    background: DSColors.background,
    onBackground: DSColors.onBackground,
    error: DSColors.error,
    onError: DSColors.onError,
    border: DSColors.border,
  );
  
  static const dark = DSThemeExtension(
    primary: DSColorsDark.primary,
    onPrimary: DSColorsDark.onPrimary,
    surface: DSColorsDark.surface,
    onSurface: DSColorsDark.onSurface,
    background: DSColorsDark.background,
    onBackground: DSColorsDark.onBackground,
    error: DSColorsDark.error,
    onError: DSColorsDark.onError,
    border: DSColorsDark.border,
  );
}

/// Helper to access theme extension
extension DSTheme on BuildContext {
  DSThemeExtension get dsTheme {
    return Theme.of(this).extension<DSThemeExtension>()!;
  }
}

/// App theme configuration
class AppTheme {
  static ThemeData light = ThemeData(
    brightness: Brightness.light,
    extensions: const [DSThemeExtension.light],
    scaffoldBackgroundColor: DSColors.background,
  );
  
  static ThemeData dark = ThemeData(
    brightness: Brightness.dark,
    extensions: const [DSThemeExtension.dark],
    scaffoldBackgroundColor: DSColorsDark.background,
  );
}
```

---

## Part 3: Creating Components

### Step 3.1: DS Button Component

Create `lib/design_system/components/button.dart`:
```dart
import 'package:flutter/material.dart';
import '../tokens/typography.dart';
import '../tokens/effects.dart';
import '../theme/app_theme.dart';

enum DSButtonVariant { filled, outlined, text }
enum DSButtonSize { small, medium, large }

class DSButton extends StatefulWidget {
  final String label;
  final VoidCallback? onPressed;
  final DSButtonVariant variant;
  final DSButtonSize size;
  final IconData? icon;
  final bool isLoading;

  const DSButton({
    super.key,
    required this.label,
    this.onPressed,
    this.variant = DSButtonVariant.filled,
    this.size = DSButtonSize.medium,
    this.icon,
    this.isLoading = false,
  });

  @override
  State<DSButton> createState() => _DSButtonState();
}

class _DSButtonState extends State<DSButton> {
  bool _isPressed = false;

  EdgeInsets get _padding {
    switch (widget.size) {
      case DSButtonSize.small:
        return const EdgeInsets.symmetric(horizontal: 12, vertical: 6);
      case DSButtonSize.medium:
        return const EdgeInsets.symmetric(horizontal: 16, vertical: 8);
      case DSButtonSize.large:
        return const EdgeInsets.symmetric(horizontal: 24, vertical: 12);
    }
  }

  TextStyle get _textStyle {
    final baseStyle = DSTypography.label;
    final scale = widget.size == DSButtonSize.small ? 0.9 : 
                  widget.size == DSButtonSize.large ? 1.1 : 1.0;
    return baseStyle.copyWith(
      fontSize: baseStyle.fontSize! * scale,
    );
  }

  @override
  Widget build(BuildContext context) {
    final theme = context.dsTheme;
    final isDisabled = widget.onPressed == null || widget.isLoading;
    
    Color backgroundColor;
    Color textColor;
    Color borderColor = Colors.transparent;
    List<BoxShadow>? shadows;
    
    switch (widget.variant) {
      case DSButtonVariant.filled:
        backgroundColor = isDisabled 
            ? theme.border 
            : _isPressed 
                ? theme.primary.withOpacity(0.8)
                : theme.primary;
        textColor = isDisabled 
            ? theme.onSurface.withOpacity(0.5)
            : theme.onPrimary;
        shadows = isDisabled ? null : DSEffects.elevationLow;
        break;
        
      case DSButtonVariant.outlined:
        backgroundColor = Colors.transparent;
        textColor = isDisabled 
            ? theme.onSurface.withOpacity(0.5)
            : theme.primary;
        borderColor = isDisabled 
            ? theme.border 
            : theme.primary;
        break;
        
      case DSButtonVariant.text:
        backgroundColor = _isPressed 
            ? theme.primary.withOpacity(0.1)
            : Colors.transparent;
        textColor = isDisabled 
            ? theme.onSurface.withOpacity(0.5)
            : theme.primary;
        break;
    }
    
    return GestureDetector(
      onTapDown: isDisabled ? null : (_) => setState(() => _isPressed = true),
      onTapUp: isDisabled ? null : (_) => setState(() => _isPressed = false),
      onTapCancel: () => setState(() => _isPressed = false),
      onTap: isDisabled ? null : widget.onPressed,
      child: AnimatedContainer(
        duration: DSEffects.durationQuick,
        curve: DSEffects.curveDefault,
        padding: _padding,
        decoration: BoxDecoration(
          color: backgroundColor,
          borderRadius: DSEffects.radiusMedium,
          border: borderColor != Colors.transparent 
              ? Border.all(color: borderColor, width: 1.5)
              : null,
          boxShadow: shadows,
        ),
        child: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            if (widget.isLoading) ...[
              SizedBox(
                width: 14,
                height: 14,
                child: CircularProgressIndicator(
                  strokeWidth: 2,
                  valueColor: AlwaysStoppedAnimation<Color>(textColor),
                ),
              ),
              const SizedBox(width: 8),
            ] else if (widget.icon != null) ...[
              Icon(widget.icon, size: 18, color: textColor),
              const SizedBox(width: 8),
            ],
            Text(
              widget.label,
              style: _textStyle.copyWith(color: textColor),
            ),
          ],
        ),
      ),
    );
  }
}
```

### Step 3.2: DS Card Component

Create `lib/design_system/components/card.dart`:
```dart
import 'package:flutter/material.dart';
import '../tokens/effects.dart';
import '../theme/app_theme.dart';

enum DSCardVariant { elevated, outlined, filled }

class DSCard extends StatelessWidget {
  final Widget child;
  final DSCardVariant variant;
  final EdgeInsets? padding;
  final VoidCallback? onTap;

  const DSCard({
    super.key,
    required this.child,
    this.variant = DSCardVariant.elevated,
    this.padding,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    final theme = context.dsTheme;
    
    Color backgroundColor;
    List<BoxShadow>? shadows;
    Border? border;
    
    switch (variant) {
      case DSCardVariant.elevated:
        backgroundColor = theme.surface;
        shadows = DSEffects.elevationMedium;
        break;
        
      case DSCardVariant.outlined:
        backgroundColor = theme.surface;
        border = Border.all(color: theme.border, width: 1);
        break;
        
      case DSCardVariant.filled:
        backgroundColor = theme.surface.withOpacity(0.5);
        break;
    }
    
    Widget card = AnimatedContainer(
      duration: DSEffects.durationQuick,
      curve: DSEffects.curveDefault,
      padding: padding ?? const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: backgroundColor,
        borderRadius: DSEffects.radiusLarge,
        border: border,
        boxShadow: shadows,
      ),
      child: child,
    );
    
    if (onTap != null) {
      return InkWell(
        onTap: onTap,
        borderRadius: DSEffects.radiusLarge,
        child: card,
      );
    }
    
    return card;
  }
}
```

---

## Part 4: Widgetbook Setup

### Step 4.1: Add Widgetbook Dependencies

Add to `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter

dev_dependencies:
  flutter_test:
    sdk: flutter
  widgetbook: ^3.9.0
  widgetbook_annotation: ^3.2.0
  build_runner: ^2.4.8
  widgetbook_generator: ^3.9.0
```

Run:
```bash
flutter pub get
```

### Step 4.2: Create Widgetbook App

Create `lib/widgetbook/widgetbook.dart`:
```dart
import 'package:flutter/material.dart';
import 'package:widgetbook/widgetbook.dart';
import '../design_system/theme/app_theme.dart';
import '../design_system/tokens/colors.dart';
import '../design_system/tokens/typography.dart';
import '../design_system/tokens/effects.dart';
import '../design_system/components/button.dart';
import '../design_system/components/card.dart';

class WidgetbookApp extends StatelessWidget {
  const WidgetbookApp({super.key});

  @override
  Widget build(BuildContext context) {
    return Widgetbook.material(
      name: 'Design System',
      themes: [
        WidgetbookTheme(
          name: 'Light',
          data: AppTheme.light,
        ),
        WidgetbookTheme(
          name: 'Dark', 
          data: AppTheme.dark,
        ),
      ],
      directories: [
        WidgetbookCategory(
          name: 'Tokens',
          children: [
            WidgetbookFolder(
              name: 'Colors',
              children: [
                WidgetbookComponent(
                  name: 'Color Palette',
                  useCases: [
                    WidgetbookUseCase(
                      name: 'All Colors',
                      builder: (context) => const ColorShowcase(),
                    ),
                  ],
                ),
              ],
            ),
            WidgetbookFolder(
              name: 'Typography',
              children: [
                WidgetbookComponent(
                  name: 'Text Styles',
                  useCases: [
                    WidgetbookUseCase(
                      name: 'All Styles',
                      builder: (context) => const TypographyShowcase(),
                    ),
                  ],
                ),
              ],
            ),
            WidgetbookFolder(
              name: 'Effects',
              children: [
                WidgetbookComponent(
                  name: 'Shadows & Radius',
                  useCases: [
                    WidgetbookUseCase(
                      name: 'All Effects',
                      builder: (context) => const EffectsShowcase(),
                    ),
                  ],
                ),
              ],
            ),
          ],
        ),
        WidgetbookCategory(
          name: 'Components',
          children: [
            WidgetbookComponent(
              name: 'DSButton',
              useCases: [
                WidgetbookUseCase(
                  name: 'Playground',
                  builder: (context) => ButtonPlayground(context),
                ),
                WidgetbookUseCase(
                  name: 'All Variants',
                  builder: (context) => const ButtonShowcase(),
                ),
              ],
            ),
            WidgetbookComponent(
              name: 'DSCard',
              useCases: [
                WidgetbookUseCase(
                  name: 'Playground',
                  builder: (context) => CardPlayground(context),
                ),
                WidgetbookUseCase(
                  name: 'All Variants',
                  builder: (context) => const CardShowcase(),
                ),
              ],
            ),
          ],
        ),
      ],
      appBuilder: (context, child) {
        return MaterialApp(
          debugShowCheckedModeBanner: false,
          home: Scaffold(
            body: Center(child: child),
          ),
        );
      },
    );
  }
}
```

### Step 4.3: Create Token Showcases

Create `lib/widgetbook/showcases.dart`:
```dart
import 'package:flutter/material.dart';
import '../design_system/tokens/colors.dart';
import '../design_system/tokens/typography.dart';
import '../design_system/tokens/effects.dart';
import '../design_system/theme/app_theme.dart';
import '../design_system/components/button.dart';
import '../design_system/components/card.dart';

/// Color Token Showcase
class ColorShowcase extends StatelessWidget {
  const ColorShowcase({super.key});

  @override
  Widget build(BuildContext context) {
    final theme = context.dsTheme;
    
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text('Color Tokens', style: DSTypography.headline),
          const SizedBox(height: 24),
          Wrap(
            spacing: 16,
            runSpacing: 16,
            children: [
              _ColorSwatch('Primary', theme.primary, theme.onPrimary),
              _ColorSwatch('Surface', theme.surface, theme.onSurface),
              _ColorSwatch('Background', theme.background, theme.onBackground),
              _ColorSwatch('Error', theme.error, theme.onError),
              _ColorSwatch('Border', theme.border, theme.onSurface),
            ],
          ),
        ],
      ),
    );
  }
}

class _ColorSwatch extends StatelessWidget {
  final String name;
  final Color color;
  final Color textColor;

  const _ColorSwatch(this.name, this.color, this.textColor);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 120,
      height: 120,
      decoration: BoxDecoration(
        color: color,
        borderRadius: DSEffects.radiusMedium,
        border: Border.all(color: Colors.grey.shade300),
      ),
      padding: const EdgeInsets.all(12),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.end,
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            name,
            style: DSTypography.label.copyWith(color: textColor),
          ),
          Text(
            '#${color.value.toRadixString(16).substring(2).toUpperCase()}',
            style: DSTypography.label.copyWith(
              color: textColor.withOpacity(0.7),
              fontSize: 11,
            ),
          ),
        ],
      ),
    );
  }
}

/// Typography Token Showcase
class TypographyShowcase extends StatelessWidget {
  const TypographyShowcase({super.key});

  @override
  Widget build(BuildContext context) {
    final theme = context.dsTheme;
    
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            'Typography Tokens',
            style: DSTypography.headline.copyWith(color: theme.onBackground),
          ),
          const SizedBox(height: 24),
          _TypeExample(
            'Headline',
            'The quick brown fox',
            DSTypography.headline,
            theme.onBackground,
          ),
          const SizedBox(height: 16),
          _TypeExample(
            'Body',
            'The quick brown fox jumps over the lazy dog',
            DSTypography.body,
            theme.onBackground,
          ),
          const SizedBox(height: 16),
          _TypeExample(
            'Label',
            'The quick brown fox jumps',
            DSTypography.label,
            theme.onBackground,
          ),
        ],
      ),
    );
  }
}

class _TypeExample extends StatelessWidget {
  final String name;
  final String sample;
  final TextStyle style;
  final Color color;

  const _TypeExample(this.name, this.sample, this.style, this.color);

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text(
          name,
          style: DSTypography.label.copyWith(
            color: color.withOpacity(0.6),
          ),
        ),
        const SizedBox(height: 4),
        Text(
          sample,
          style: style.copyWith(color: color),
        ),
      ],
    );
  }
}

/// Effects Token Showcase
class EffectsShowcase extends StatelessWidget {
  const EffectsShowcase({super.key});

  @override
  Widget build(BuildContext context) {
    final theme = context.dsTheme;
    
    return SingleChildScrollView(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            'Effect Tokens',
            style: DSTypography.headline.copyWith(color: theme.onBackground),
          ),
          const SizedBox(height: 24),
          Text(
            'Elevations',
            style: DSTypography.label.copyWith(color: theme.onBackground),
          ),
          const SizedBox(height: 16),
          Wrap(
            spacing: 16,
            runSpacing: 16,
            children: [
              _EffectBox('Low', DSEffects.elevationLow, theme),
              _EffectBox('Medium', DSEffects.elevationMedium, theme),
              _EffectBox('High', DSEffects.elevationHigh, theme),
            ],
          ),
          const SizedBox(height: 32),
          Text(
            'Border Radius',
            style: DSTypography.label.copyWith(color: theme.onBackground),
          ),
          const SizedBox(height: 16),
          Wrap(
            spacing: 16,
            runSpacing: 16,
            children: [
              _RadiusBox('Small', DSEffects.radiusSmall, theme),
              _RadiusBox('Medium', DSEffects.radiusMedium, theme),
              _RadiusBox('Large', DSEffects.radiusLarge, theme),
            ],
          ),
        ],
      ),
    );
  }
}

class _EffectBox extends StatelessWidget {
  final String name;
  final List<BoxShadow> shadows;
  final DSThemeExtension theme;

  const _EffectBox(this.name, this.shadows, this.theme);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 100,
      height: 100,
      decoration: BoxDecoration(
        color: theme.surface,
        borderRadius: DSEffects.radiusMedium,
        boxShadow: shadows,
      ),
      alignment: Alignment.center,
      child: Text(
        name,
        style: DSTypography.label.copyWith(color: theme.onSurface),
      ),
    );
  }
}

class _RadiusBox extends StatelessWidget {
  final String name;
  final BorderRadius radius;
  final DSThemeExtension theme;

  const _RadiusBox(this.name, this.radius, this.theme);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 100,
      height: 100,
      decoration: BoxDecoration(
        color: theme.primary.withOpacity(0.1),
        border: Border.all(color: theme.primary, width: 2),
        borderRadius: radius,
      ),
      alignment: Alignment.center,
      child: Text(
        name,
        style: DSTypography.label.copyWith(color: theme.primary),
      ),
    );
  }
}
```

### Step 4.4: Create Component Playgrounds

Add to `lib/widgetbook/showcases.dart`:
```dart
/// Button Playground with Knobs
Widget ButtonPlayground(BuildContext context) {
  return DSButton(
    label: context.knobs.string(
      label: 'Label',
      initialValue: 'Click me',
    ),
    variant: context.knobs.list(
      label: 'Variant',
      options: DSButtonVariant.values,
      labelBuilder: (value) => value.name,
    ),
    size: context.knobs.list(
      label: 'Size',
      options: DSButtonSize.values,
      labelBuilder: (value) => value.name,
    ),
    isLoading: context.knobs.boolean(
      label: 'Loading',
      initialValue: false,
    ),
    icon: context.knobs.boolean(
      label: 'Show Icon',
      initialValue: false,
    ) ? Icons.star : null,
    onPressed: context.knobs.boolean(
      label: 'Enabled',
      initialValue: true,
    ) ? () {} : null,
  );
}

/// Button Showcase
class ButtonShowcase extends StatelessWidget {
  const ButtonShowcase({super.key});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        mainAxisSize: MainAxisSize.min,
        children: [
          const Text('Variants', style: DSTypography.label),
          const SizedBox(height: 16),
          Wrap(
            spacing: 12,
            runSpacing: 12,
            children: [
              DSButton(label: 'Filled', onPressed: () {}),
              DSButton(
                label: 'Outlined',
                variant: DSButtonVariant.outlined,
                onPressed: () {},
              ),
              DSButton(
                label: 'Text',
                variant: DSButtonVariant.text,
                onPressed: () {},
              ),
              DSButton(label: 'Disabled'),
              DSButton(label: 'Loading', isLoading: true, onPressed: () {}),
              DSButton(label: 'With Icon', icon: Icons.send, onPressed: () {}),
            ],
          ),
          const SizedBox(height: 32),
          const Text('Sizes', style: DSTypography.label),
          const SizedBox(height: 16),
          Wrap(
            spacing: 12,
            runSpacing: 12,
            crossAxisAlignment: WrapCrossAlignment.center,
            children: [
              DSButton(
                label: 'Small',
                size: DSButtonSize.small,
                onPressed: () {},
              ),
              DSButton(
                label: 'Medium',
                size: DSButtonSize.medium,
                onPressed: () {},
              ),
              DSButton(
                label: 'Large',
                size: DSButtonSize.large,
                onPressed: () {},
              ),
            ],
          ),
        ],
      ),
    );
  }
}

/// Card Playground
Widget CardPlayground(BuildContext context) {
  final theme = context.dsTheme;
  
  return Container(
    width: 300,
    child: DSCard(
      variant: context.knobs.list(
        label: 'Variant',
        options: DSCardVariant.values,
        labelBuilder: (value) => value.name,
      ),
      onTap: context.knobs.boolean(
        label: 'Clickable',
        initialValue: false,
      ) ? () {} : null,
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(
            'Card Title',
            style: DSTypography.label.copyWith(
              fontSize: 18,
              color: theme.onSurface,
            ),
          ),
          const SizedBox(height: 8),
          Text(
            'This is a sample card component from our design system.',
            style: DSTypography.body.copyWith(
              color: theme.onSurface.withOpacity(0.7),
            ),
          ),
        ],
      ),
    ),
  );
}

/// Card Showcase
class CardShowcase extends StatelessWidget {
  const CardShowcase({super.key});

  @override
  Widget build(BuildContext context) {
    final theme = context.dsTheme;
    
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        mainAxisSize: MainAxisSize.min,
        children: [
          const Text('Card Variants', style: DSTypography.label),
          const SizedBox(height: 16),
          SizedBox(
            width: 300,
            child: Column(
              children: [
                DSCard(
                  variant: DSCardVariant.elevated,
                  child: _SampleContent(theme),
                ),
                const SizedBox(height: 16),
                DSCard(
                  variant: DSCardVariant.outlined,
                  child: _SampleContent(theme),
                ),
                const SizedBox(height: 16),
                DSCard(
                  variant: DSCardVariant.filled,
                  child: _SampleContent(theme),
                ),
                const SizedBox(height: 16),
                DSCard(
                  variant: DSCardVariant.elevated,
                  onTap: () {},
                  child: Row(
                    children: [
                      Expanded(child: _SampleContent(theme)),
                      Icon(Icons.arrow_forward, color: theme.primary),
                    ],
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
  
  Widget _SampleContent(DSThemeExtension theme) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      mainAxisSize: MainAxisSize.min,
      children: [
        Text(
          'Card Title',
          style: DSTypography.label.copyWith(
            fontSize: 16,
            color: theme.onSurface,
          ),
        ),
        const SizedBox(height: 4),
        Text(
          'Sample card content',
          style: DSTypography.body.copyWith(
            color: theme.onSurface.withOpacity(0.7),
            fontSize: 14,
          ),
        ),
      ],
    );
  }
}
```

### Step 4.5: Create Widgetbook Main File

Create `lib/main_widgetbook.dart`:
```dart
import 'package:flutter/material.dart';
import 'widgetbook/widgetbook.dart';

void main() {
  runApp(const WidgetbookApp());
}
```

---

## Part 5: Running the Project

### Step 5.1: Update Main App

Update `lib/main.dart`:
```dart
import 'package:flutter/material.dart';
import 'design_system/theme/app_theme.dart';
import 'design_system/components/button.dart';
import 'design_system/components/card.dart';
import 'design_system/tokens/typography.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Design System Demo',
      theme: AppTheme.light,
      darkTheme: AppTheme.dark,
      home: const HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Design System Workshop'),
      ),
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              DSCard(
                child: Column(
                  children: [
                    Text(
                      'Welcome to the Design System',
                      style: DSTypography.headline,
                    ),
                    const SizedBox(height: 16),
                    Text(
                      'This is a demo of our component library',
                      style: DSTypography.body,
                    ),
                    const SizedBox(height: 24),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        DSButton(
                          label: 'Get Started',
                          onPressed: () {},
                        ),
                        const SizedBox(width: 12),
                        DSButton(
                          label: 'Learn More',
                          variant: DSButtonVariant.outlined,
                          onPressed: () {},
                        ),
                      ],
                    ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Step 5.2: Run Commands
```bash
# Run the main app
flutter run

# Run Widgetbook (in a separate terminal or choose device)
flutter run -t lib/main_widgetbook.dart
```

---

## Summary

You've now built a complete design system with:

1. **Evolution from Props to Themes**: Demonstrated the difference between prop-based and theme-based components
2. **Design Tokens**: Created a simple token system with colors, typography, and effects
3. **Theme Extensions**: Implemented Flutter's theme extension system for consistent theming
4. **Components**: Built two reusable components (Button and Card) using the design system
5. **Widgetbook Integration**: Set up a living documentation site for your design system

### Key Takeaways

- **Props-based styling** is verbose and leads to inconsistency
- **Theme extensions** provide a centralized way to manage design tokens
- **Design tokens** create a consistent visual language
- **Widgetbook** helps document and test components in isolation

### Next Steps

- Learn more
- Create component composition patterns
- Set up automated visual regression testing

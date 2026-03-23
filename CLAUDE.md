# CLAUDE.md — iCarousel Codebase Guide

## Project Overview

iCarousel is a class designed to simplify the implementation of various types of carousels on iOS and Mac OS. It supports a broad set of built-in carousel types (Linear, CoverFlow, Cylinder, Wheel, etc.) and allows fully custom 3D transforms. The library is written in Objective-C, supports Swift via bridging, and works on both iOS (4.3+) and macOS (10.6+).

**Version:** 1.8.1 (last released October 2014)
**License:** zlib (permissive)
**Language:** Objective-C (Swift-compatible)

---

## Repository Structure

```
iCarousel/
├── iCarousel/              # Core library source (only 2 files)
│   ├── iCarousel.h         # Public header — protocols, properties, interface
│   └── iCarousel.m         # Full implementation (~2,323 lines)
├── Examples/               # 20+ Xcode example projects
│   ├── Basic iOS Example/
│   ├── Advanced iOS Demo/
│   ├── Swift Example/      # Shows Swift usage via bridging
│   ├── Mac Demo/
│   ├── Chameleon Demo/     # iOS→Mac bridge demo
│   └── ...                 # Controls, Tables, Fading, Nested, etc.
├── Tests/                  # Test Xcode projects (not XCTest)
│   ├── Controls/
│   ├── Events/
│   └── Scrolling/
├── iCarousel.podspec.json  # CocoaPods spec
├── README.md               # Comprehensive API reference (~58KB)
└── LICENCE.md              # zlib license
```

---

## Core Library Files

### `iCarousel/iCarousel.h`

The public interface. Key sections:
- **`iCarouselDataSource` protocol** — 2 required methods + 2 optional
  - `numberOfItemsInCarousel:` *(required)*
  - `carousel:viewForItemAtIndex:reusingView:` *(required)*
  - `numberOfPlaceholdersInCarousel:` *(optional)*
  - `carousel:placeholderViewAtIndex:reusingView:` *(optional)*
- **`iCarouselDelegate` protocol** — 12 optional methods for scroll lifecycle, taps, and layout
- **`iCarousel` class** — 40+ properties, 31 public methods

### `iCarousel/iCarousel.m`

The entire implementation in a single file. Organized with `#pragma mark` sections:
1. **Initialisation** — setup, default values
2. **View management** — layout, transform computation
3. **View queuing** — recycling reuse pool (UITableView-style)
4. **View loading** — calling the data source
5. **Scrolling** — gesture handling, deceleration physics
6. **Animation** — toggle/selection animations
7. **Gestures and taps** — iOS touch handling
8. **Mouse control** — macOS mouse input
9. **Keyboard control** — macOS keyboard navigation

---

## Carousel Types

12 built-in types defined in the `iCarouselType` enum:

| Type | Description |
|---|---|
| `iCarouselTypeLinear` | Flat horizontal scroll |
| `iCarouselTypeRotary` | Circular ring of items |
| `iCarouselTypeInvertedRotary` | Inverted ring |
| `iCarouselTypeCylinder` | 3D cylinder |
| `iCarouselTypeInvertedCylinder` | Inverted 3D cylinder |
| `iCarouselTypeWheel` | Spinning wheel |
| `iCarouselTypeInvertedWheel` | Inverted wheel |
| `iCarouselTypeCoverFlow` | Apple-style coverflow |
| `iCarouselTypeCoverFlow2` | Enhanced coverflow |
| `iCarouselTypeTimeMachine` | Time Machine effect |
| `iCarouselTypeInvertedTimeMachine` | Inverted time machine |
| `iCarouselTypeCustom` | Custom transforms via delegate |

---

## Key Internal Constants

Defined at the top of `iCarousel.m`:

```objc
#define MIN_TOGGLE_DURATION     0.2
#define MAX_TOGGLE_DURATION     0.4
#define SCROLL_DURATION         0.4
#define DECELERATE_THRESHOLD    0.1
#define SCROLL_SPEED_THRESHOLD  2.0
#define DECELERATION_MULTIPLIER 30.0
#define MAX_VISIBLE_ITEMS       30   // iOS (50 on Mac)
```

---

## Platform Handling

The codebase uses preprocessor macros to split iOS and macOS code paths:

```objc
#if defined(__IPHONE_OS_VERSION_MAX_ALLOWED)
    #define ICAROUSEL_IOS 1
#else
    #define ICAROUSEL_MACOS 1
#endif
```

Use `#ifdef ICAROUSEL_IOS` / `#ifdef ICAROUSEL_MACOS` when adding platform-specific code. Do not use runtime checks for this.

Chameleon support (iOS UIKit on Mac) is gated with `#ifdef USING_CHAMELEON`.

---

## Patterns and Conventions

### Naming
- Class/type prefix: `iCarousel` (lowercase `i`, uppercase `C`)
- Methods follow Apple conventions: `carousel:didSelectItemAtIndex:` style
- Delegate methods always take the carousel as the first argument
- Constants use `UPPER_SNAKE_CASE` for macros, `iCarouselOptionXxx` for enums

### View Recycling
Follows UITableView's dequeue pattern. Always check the `reusingView` parameter in the data source before creating new views:

```objc
- (UIView *)carousel:(iCarousel *)carousel
    viewForItemAtIndex:(NSInteger)index
          reusingView:(UIView *)view {
    if (!view) {
        view = /* create new view */;
    }
    // configure and return view
    return view;
}
```

### Memory Management
- ARC is **required** (enabled via `requires_arc: true` in podspec)
- Delegate/dataSource properties use `weak` references (or `__unsafe_unretained` for pre-ARC compatibility via a preprocessor shim in the header)
- Non-ARC projects must add `-fobjc-arc` to the specific file in Build Phases

### Thread Safety
All carousel operations **must be called from the main thread**. The library does no internal thread synchronization.

### 3D Transforms
Custom carousel types use `CATransform3D` (QuartzCore). The framework is a required dependency. When implementing custom transforms via `carousel:itemTransformForOffset:baseTransform:`, always start from the provided `baseTransform`.

---

## CocoaPods Integration

Spec: `iCarousel.podspec.json`

```json
{
  "name": "iCarousel",
  "source_files": "iCarousel/iCarousel.{h,m}",
  "requires_arc": true,
  "frameworks": "QuartzCore",
  "platforms": { "ios": "4.3", "osx": "10.6" }
}
```

To install in a project:
```ruby
pod 'iCarousel'
```

---

## Building and Running Examples

Each example is a standalone Xcode project. To run one:

1. Open the `.xcodeproj` inside the relevant `Examples/<name>/` folder.
2. Select a simulator or device target.
3. Build and run with Xcode (Cmd+R).

No shared workspace or dependency manager is needed for examples — they reference the library source directly.

### Swift Example

`Examples/Swift Example/` demonstrates usage from Swift via a bridging header. See the bridging header there for the required import.

### Mac Examples

`Examples/Mac Demo/` and `Examples/Chameleon Demo/` target macOS. The Mac build requires `NSView` semantics — note that some iOS-only properties (like `isPagingEnabled`) behave differently on Mac.

---

## Tests

Tests live in `Tests/` and are split into three behavioral categories:

| Directory | What It Tests |
|---|---|
| `Tests/Controls/` | Carousel control interactions |
| `Tests/Events/` | Delegate event firing |
| `Tests/Scrolling/` | Scrolling physics and behavior |

Each test is a standalone Xcode app project (not XCTest). Tests are run manually by building and observing behavior in the simulator. There is no automated CI test runner.

---

## Development Workflow

### Branching
- `master` — stable release branch
- Feature/fix branches: use descriptive names

### Making Changes

1. Edit `iCarousel/iCarousel.h` (public API) and/or `iCarousel/iCarousel.m` (implementation).
2. Verify in at least one relevant example project.
3. For new features, consider adding or updating an example.
4. Update `README.md` if the public API changes.
5. Bump `version` in `iCarousel.podspec.json` for releases.

### Code Style
- Follow existing Objective-C style in `iCarousel.m` — Allman-adjacent brace style, spaces around operators
- Keep `#pragma mark` section headers when adding major new sections
- Avoid adding new external dependencies

### Commit Messages
Write clear, descriptive commit messages in imperative form:
- `Fix crash when removing last item during scroll`
- `Add support for vertical linear layout`

---

## Common Gotchas

- **Calling `reloadData` during a scroll** can cause visual glitches — stop scrolling first or defer the reload.
- **Index out of bounds**: `itemViewAtIndex:` returns `nil` for non-visible items — always nil-check.
- **Dynamic item count changes**: call `reloadData`, `insertItemAtIndex:animated:`, or `removeItemAtIndex:animated:` — never mutate the data source without a matching carousel update call.
- **Custom type without delegate method**: If `iCarouselTypeCustom` is set but `carousel:itemTransformForOffset:baseTransform:` is not implemented, items will not appear.
- **`wrapEnabled` with fewer than ~3 items** can produce visual artifacts in some carousel types.

---

## Key API Reference (Quick Lookup)

### Data Source (required)
```objc
- (NSInteger)numberOfItemsInCarousel:(iCarousel *)carousel;
- (UIView *)carousel:(iCarousel *)carousel viewForItemAtIndex:(NSInteger)index reusingView:(nullable UIView *)view;
```

### Scrolling Methods
```objc
- (void)scrollToItemAtIndex:(NSInteger)index animated:(BOOL)animated;
- (void)scrollToItemAtIndex:(NSInteger)index duration:(NSTimeInterval)scrollDuration;
- (void)scrollByOffset:(CGFloat)offset duration:(NSTimeInterval)duration;
```

### View Lookup
```objc
- (nullable UIView *)itemViewAtIndex:(NSInteger)index;
- (NSInteger)indexOfItemView:(UIView *)view;
- (NSInteger)indexOfItemViewOrSubview:(UIView *)view;
```

### Data Mutation
```objc
- (void)reloadData;
- (void)reloadItemAtIndex:(NSInteger)index animated:(BOOL)animated;
- (void)insertItemAtIndex:(NSInteger)index animated:(BOOL)animated;
- (void)removeItemAtIndex:(NSInteger)index animated:(BOOL)animated;
```

### Key Properties
```objc
@property (nonatomic, assign) iCarouselType type;
@property (nonatomic, assign) NSInteger currentItemIndex;
@property (nonatomic, assign) BOOL wrapEnabled;
@property (nonatomic, assign) BOOL scrollEnabled;
@property (nonatomic, assign) BOOL pagingEnabled;
@property (nonatomic, assign) CGFloat decelerationRate;    // 0.0–1.0
@property (nonatomic, assign) CGFloat scrollSpeed;
@property (nonatomic, assign) CGFloat bounceDistance;
@property (nonatomic, assign) BOOL bounces;
@property (nonatomic, readonly) BOOL isDragging;
@property (nonatomic, readonly) BOOL isDecelerating;
@property (nonatomic, readonly) BOOL isScrolling;
```

---

## Resources

- **README.md** — Full API documentation, all properties, delegate methods, and carousel options explained in depth
- **Examples/** — Working Xcode projects covering every major feature
- **CocoaPods:** `pod 'iCarousel'`

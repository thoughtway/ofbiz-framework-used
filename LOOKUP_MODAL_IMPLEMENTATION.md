# Lookup Modal Link Implementation

## Overview
This implementation adds a new `lookup-modal` link type to OFBiz screen widgets that provides modal dialog functionality similar to the `lookupField` macro used in forms. The lookup-modal links create jQuery UI modal dialogs that support AJAX form submissions and result area rendering, exactly like the existing form lookup fields.

## Features
- Modal jQuery UI dialog popup
- AJAX form submission within the modal
- Result area rendering for pagination and search results
- Consistent behavior with existing lookupField macros
- Customizable dialog dimensions and appearance

## Usage

### Basic Syntax
```xml
<link text="Select Item" 
      target="LookupScreen"
      link-type="lookup-modal"
      lookup-form-name="parentFormName"
      width="800" 
      height="600"/>
```

### Attributes

#### Required Attributes
- `target`: The screen to load in the modal (e.g., "LookupProduct", "LookupProductCategory")
- `link-type`: Must be set to "lookup-modal"

#### Optional Lookup-Specific Attributes
- `lookup-form-name`: Name of the parent form (used for field targeting)
- `lookup-description-field`: Name of description field to update
- `lookup-presentation`: Modal presentation type ("layer" or "window", default: "layer")
- `lookup-position`: Modal position ("center", "top", etc., default: "center")
- `lookup-fade-background`: Whether to fade background (true/false, default: true)
- `lookup-show-description`: Whether to show descriptions (true/false, default: false)

#### Standard Link Attributes
- `text`: Button/link text
- `style`: CSS class for styling
- `width`: Modal width in pixels (default: from theme)
- `height`: Modal height in pixels (default: from theme)

### Examples

#### Product Category Lookup
```xml
<link text="Select Category" 
      target="LookupProductCategory"
      link-type="lookup-modal"
      lookup-form-name="productForm"
      lookup-presentation="layer"
      lookup-fade-background="true"
      lookup-show-description="true"
      width="800" 
      height="600"
      style="buttontext"/>
```

#### Product Lookup
```xml
<link text="Choose Product" 
      target="LookupProduct"
      link-type="lookup-modal"
      lookup-form-name="orderForm"
      lookup-description-field="productDescription"
      width="900" 
      height="700"
      style="button"/>
```

#### Simple Lookup
```xml
<link text="🔍" 
      target="LookupParty"
      link-type="lookup-modal"
      lookup-form-name="contactForm"/>
```

## Implementation Details

### Code Changes Made

1. **CommonWidgetModels.Link class** - Added lookup-specific fields and getters
2. **ModelScreenWidget.ScreenLink class** - Added lookup getters delegation
3. **MacroScreenRenderer.renderLink()** - Added lookup-modal handling
4. **HtmlScreenMacroLibrary.ftl** - Added lookup-modal case in renderLink macro

### Generated HTML Structure
The lookup-modal link generates HTML compatible with the existing fieldlookup.js:

```html
<span class="field-lookup">
    <input type="hidden" id="uniqueId_lookup" 
           data-lookup-ajax-enabled="true"
           data-lookup-presentation="layer"
           data-lookup-request-url="LookupScreen"
           ... other data attributes ... />
    <a href="javascript:void(0);" id="uniqueId_button">Select Item</a>
</span>
<script>
    // JavaScript to initialize FieldLookup functionality
</script>
```

### Integration with Existing System
- Uses existing fieldlookup.js for modal functionality
- Compatible with existing lookup screens (LookupProduct, LookupProductCategory, etc.)
- Supports the same AJAX form submission and pagination features
- Follows the same styling and theming conventions

## Comparison with Other Link Types

| Link Type | Use Case | Modal Type | AJAX Forms | Form Integration |
|-----------|----------|------------|------------|------------------|
| `anchor` | Simple links | None | No | No |
| `layered-modal` | Simple modal content | jQuery UI | No | No |
| `lookup-modal` | Interactive lookup | jQuery UI | Yes | Yes |
| `hidden-form` | Form submission | None | No | Yes |

## Benefits
1. **Consistency**: Lookup behavior matches form lookupField macros
2. **Flexibility**: Can be used in any screen widget, not just forms
3. **Reusability**: Leverages existing lookup screens and JavaScript
4. **Minimal Impact**: Small, focused changes to existing code
5. **Extensibility**: Easy to add more lookup-specific features in the future
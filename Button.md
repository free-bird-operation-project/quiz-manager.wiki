# Button

This document details the `Button` component, a reusable element providing interactive user controls.

## Functionality

Buttons serve as crucial elements for initiating user actions within an interface. They offer a visual representation of triggers for specific functionalities.

## Properties

The `Button` component accepts a single argument, a configuration object named `config`. This object provides customization options for the button's appearance and behavior.

### Configuration Parameters

Within the `config` object, you can define various properties to tailor the button:

| Parameter    | Type            | Description                                                                 | Optional |
|--------------|-----------------|-----------------------------------------------------------------------------|----------|
| `type`       | `string`        | Button style: `'rounded-square'`, `'slab'`, or `'transparent'` (default)    | Yes      |
| `icon`       | `string`        | Path or name of the icon to display on the button (required for some types) | Yes      |
| `text`       | `string`        | Text content displayed within the button (required for some types)          | Yes      |
| `events`     | `Array<Object>` | Array of event objects `{ event_name: string, func: function }`             | No       |
| `id`         | `string`        | Unique identifier for the button                                            | No       |
| `class_name` | `string`        | CSS class(es) to style the button                                           | Yes      |

### Events

Events are functions associated with buttons, making them functional. The `events` variable is an array of objects structured like this:

```js
const events = [
  {
    event_name: 'click',
    func: () => {
      // Some logic here
    }
  },
  {
    event_name: 'hover',
    func: () => {
      // Some logic here
    }
  },
  // And more
];
```

### Types

The type determines the visual design of the button:

- `transparent` (default):
  - Suitable for components like modals, cards, and tabs.
  - Requires at least one of text, icon, or both.

- `slab`:
  - Button with both icon and text.
  - Requires text (mandatory), icon (optional).

- `rounded-square`:
  - Button with only an icon.
  - Requires icon (mandatory).

## Usage

The Button component thrives in scenarios where:

Users need to initiate specific actions (e.g., submitting forms, triggering updates, navigating).
A clear visual cue is preferred to guide user interaction.

```js
import { Button } from '@components/button.js';

const config = {
  id: 'sample-button',
  type: 'slab',
  text: 'Submit!',
  icon: 'check',
  events: [
    {
      event_name: 'click',
      func: () => {
        console.log('Submitted!');
      }
    }
  ]
};

const button = new Button(config).create();
document.body.appendChild(button);
```

## Methods

- `create()`: Generates the button's HTML structure based on the provided configuration.
- `remove()`: Removes the button element from the DOM, along with associated event listeners.

[Back to **Components**](https://github.com/free-bird-operation-project/quiz-manager/wiki/Components)

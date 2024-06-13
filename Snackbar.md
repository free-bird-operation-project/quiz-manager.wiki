# Snackbar

This document describes the `Snackbar` component, which provides a mechanism for displaying temporary messages or notifications in a web application.

## Functionality

A Snackbar is a temporary notification that appears at the bottom of the screen to inform users of a process completion, status update, or other important messages.

## Properties

The `Snackbar` component accepts a configuration object (`config`) with the following properties:

| Parameter | Type     | Description                                 | Optional |
|-----------|----------|---------------------------------------------|----------|
| `message` | `string` | The message to be displayed in the snackbar | No       |

### Usage Example

```javascript
import { Snackbar } from './path/to/Snackbar.js';

Snackbar.renderThenRemove({ message: 'Action completed successfully!' });
```

## Method

- `renderThenRemove()`: Enqueues a message to display in the snackbar and manages its display.

[Back to **Components**](https://github.com/free-bird-operation-project/quiz-manager/wiki/Components)'

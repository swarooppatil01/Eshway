# Conditional Option Conflicts

## Problem Description

In complex Command Line Interfaces (CLIs), options often interact in subtle ways. While `commander.js` supports simple mutual exclusion via `.conflicts('otherOption')`, it lacks the ability to define conflicts based on *values*.

For example, imagine a CLI with an `--output <format>` option and a `--pretty` flag.
-   If `--output json` is selected, `--pretty` might be forbidden (or redundant).
-   If `--output text` is selected, `--pretty` is allowed.

Currently, you can only declare that `--pretty` conflicts with `--output` *entirely*, regardless of the value.

## Your Task

Extend `commander.js` to support **conditional conflicts**. You must modify the `Option` and `Command` classes to allow defining conflicts that only trigger when a specific value is present.

### Requirements

1.  **API Extension**: Update `Option.prototype.conflicts()` to accept an object structure in addition to strings:
    -   `{ option: 'optionName', value: 'requiredValue' }`
    -   When this structure is used, a conflict error should ONLY be thrown if the conflicting `optionName` is present AND its value strictly equals `requiredValue`.

2.  **Backward Compatibility**: Existing string-based conflicts (`.conflicts('other')`) must continue to work as "always conflicts if present".

3.  **Error Handling**: The error message for a conditional conflict can be the standard conflict error message.

### Example Usage

```javascript
const program = new Command();
program
  .option('--trigger <value>')
  .option('--subject')
  .conflicts({ option: 'trigger', value: 'bad' });

program.parse(['--trigger', 'good', '--subject']); // OK
program.parse(['--trigger', 'bad', '--subject']);  // Throws Error
```

### Constraints

-   You must implement this logic within `lib/option.js` and `lib/command.js` (or relevant files).
-   Do not introduce any external dependencies.
-   The comparison for `value` should be strict equality (`===`).

## Testing

A test suite is provided.
-   Run `./test.sh base` to ensure no regressions in existing functionality.
-   Run `./test.sh new` to verify your implementation of conditional conflicts.

## How to use `<Select />`

Our `<Select />` element is a special kind of `<Select />`. The HTML `select` is not really worth using because it has the following issues:

1. It's hard or impossible to style
2. It doesn't behave like Windows `COMBOBOX`
3. It requires a lot of DOM modification to make options dynamic

Most of other libraries select do have issues (performance, styling, accessibility, etc...)

Our `<Select />` provide the following to users:

1. _Tab_ access: since it's regular `<input />` element, it can just be tabbed into.
2. Search: when user type in text, it'll reduce the list of option to values/label that matches what user typed in.
3. Navigation: when user press UP/DOWN they can select an option without using the mouse. (It requires pressing ENTER to validate the choice).
4. Performance: Option only show when relevant and the drop-down is virtualised using `react-virtualized`.
5. Openness to tooltips: each options can optionally provide a tooltip text that will be shown as tooltip when hovering the option (in the future, see [Tooltip (popover)](Tooltip-(popover))).

### How to use in the code?

The properties of the `<Select />` component is a mix of HTMLInput properties and its own properties.

| Property | Description |
|---------:|:------------|
| options  | List of options following the `SelectOption<T>` shape.
| _chooseValue_ | String value of the "please choose" value when you want the select to not have an initial value.
| _className_ | CSS class applied to the container wrapping the `<input />` and drop-down.
| _notFoundLabel_ | Error label to show when the value does not exist in the options.
| _value_ | Current value of the select (if you use the controlled mode).
| _defaultValue_ | Initial value of the select (if you do not use the controlled mode).
| _optionRef_ | Reference to the current value of the select (Value, ChooseValue or undefined).
| _onChange_ | Function receiving the new value when user selects a value.
| _disabled_ | Boolean to use if you want to disable the select manually. (It gets disabled if no options is empty).
| _name_ | Name of the hidden input containing the current value of the select. (Note: value is empty string when neither value or defaultValue exists).

Italic props are optional.

### `SelectOption<T>`

This type is shaped like:

```ts
export type SelectOption<Value extends string> = {
  value: Value;
  label: string;
  tooltip?: string;
};
```

Example:
```ts
  const options = [
    { value: 'value1', label: 'Value 1' },
    { value: 'value2', label: 'Value 2' }
  ] as const;

  return <Select options={options} defaultValue="value2" />
```

### Where to find the examples?

When clicking on the Pokémon Studio logo, you can access the Design System examples. It's under **Select**. The code for the example is located at `src/designSystem/Select/Examples.tsx`.

## Problem we faced in the past

As you may know the current `<Select />` solution yield pretty bad UX performances.

It has the following major flaws:
1. Search is not available in all `<Select />`
2. ToolTip integrate pretty badly with most `<Select />`
3. It relies on a state to function, this causes undesired states that needs to be handled separately from the whole other inputs
4. It doesn't listen to navigation (you can't use Up/Down+Enter to choose your option)

How can we solve that?

First of all we can virtualise the drop-down into a single React.portal() which is responsive of showing the options of the select. There's no reason to show/compute all the select options until the user actually focus the select.

Then, we can use a basic input tag, in fact two.
1. A hidden input tag holding the value of the currently selected entity (once it's committed by click or Enter)
2. A visible input tag holding the text of the value where the user can type whatever they'd like to refine the results in the drop-down when the input is focussed.

The hidden input will have the name of the value while the visible input will have no name or a composite name (eg. `{name}-search`), this way the `useForm` can freely access the required data for basic form management.
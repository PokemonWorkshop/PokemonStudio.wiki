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
Currently the tooltip solution is kind of messy. We have to use hooks or component to make them while it's actually not required at all.

## Example
We can simplify the tooltip stuff by making it automatic. Here's an example with tooltip showing the element text if it overflows:

Code to put in a global component:
```ts
// outside component:
let popoverEntity: HTMLElement | null = null;
const onMouseOver = (e: MouseEvent) => {
  const target = e.target;
  if (!(target instanceof HTMLElement) || target.offsetWidth >= target.scrollWidth) return;

  popoverEntity = target;
  const tooltip = document.getElementById('super-tooltip');
  if (tooltip) {
    const clientPos = target.getBoundingClientRect();
    tooltip.innerText = target.innerText;
    tooltip.style.top = `${clientPos.top}px`;
    tooltip.style.left = `${clientPos.right}px`;
    tooltip.showPopover();
  }
};
const onMouseOut = (e: MouseEvent) => {
  if (!(e.target instanceof HTMLElement) || e.target !== popoverEntity) return;

  const tooltip = document.getElementById('super-tooltip');
  if (tooltip) {
    tooltip.innerText = '';
    tooltip.hidePopover();
  }
  popoverEntity = null;
};
// ---
// In component:
  useEffect(() => {
    window.addEventListener('mouseover', onMouseOver, { capture: true, passive: true });
    window.addEventListener('mouseout', onMouseOut, { capture: true, passive: true });
    return () => {
      window.removeEventListener('mouseover', onMouseOver);
      window.removeEventListener('mouseout', onMouseOut);
    };
  }, []);
```
Code in index.html:
```html
<div id="super-tooltip" popover="manual" style="margin: 0"></div>
```

Result (if discord let you see the vid): https://cdn.discordapp.com/attachments/1183505210333737071/1183505214230237184/Untitled.mp4?ex=65b6b89f&is=65a4439f&hm=1c102c9e32a86fb186c7f1cc44812d98a9f837de4b8deada2b1ec2288d547b52&

As you can see it works pretty well. 

## What are the benefits of popovers

The popover behave a bit like dialogs but instead of making the background unavailable it just shows its own content on top of everything (inc. other dialogs).
This can be pretty beneficial to avoid some weird fixes!

Docs:
- https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/popover
- https://developer.mozilla.org/en-US/docs/Web/API/Popover_API

## What kind of automatic process can we have for popover?

We have 2 kind of popover:
1. The full text of an overflowing text
2. Hint to the user when the text is not helping or has to be shorter

To automate that we can use `data-` attributes:
- `data-tooltip-overflow`: To tell the tooltip engine to show overflowing text in the tooltip
- `data-tooltip-text="Some text"`: To tell the tooltip engine to show the given text
- ~~`data-tooltip-content-id="some_div_id"`: To tell the tooltip engine to copy the inner html of an element by id (if you need fancy display).~~

Unlike our previous example, the global tooltip hook will only care about elements that have the `data-tooltip-xxx` attribute and avoid showing text of random html tag.
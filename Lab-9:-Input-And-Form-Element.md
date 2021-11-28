_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-8`_

## Lab

In the last lab, the first composite component has crept into our design system - without us even noticing it! The ButtonIcon variant has united the IconComponent with the ButtonComponent to form a new button spice.
Now that we've already learned how to include external modules with the `moduleMetadata` decorator, we can set us up another composite component.
But first, let's start on the atomic level, with the `InputComponent`

- [x] Generate the InputComponent

```sh
ng g @ngx-storybook/schematics:c input
```

- [x] Implement the input component according to the specification in the Figma reference library

Locate the `Input` component in the [Figma reference library](https://www.figma.com/file/X1JRLUCEp6JnoeKAxRPNeF/?node-id=0%3A1) and implement the `InputComponent`.
Try to figure out the component API on your own!

<details>
<summary>Hint: These are the needed inputs</summary>
<div>

`src/app/input/input.component.ts`

```ts
  @Input() type: InputType = InputType.text;
  @Input() placeholder: string | undefined;
  @Input() value: string | undefined;
```

</div>
</details>

- [x] Generate the FormElementComponent

Next, we want to generate a component that wraps the input and adds a label to it. Since it should augment all the properties of the input, make sure to include the same component inputs.

_Hint: This can be checked at compile time by including an interface!_

- [x] Implement hover and focus state

- [x] Accessibility: Generate a unique id for each input to make labels clickable

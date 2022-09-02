_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-8`_

## Lab

In the last lab, the first composite component has crept into our design system - without us even noticing it! The ButtonIcon variant has united the IconComponent with the ButtonComponent to form a new button spice.
Now that we've already learned how to include external modules with the `moduleMetadata` decorator, we can set us up another composite component.
But first, let's start on the atomic level, with the `InputComponent`

- [x] Generate the InputComponent

```sh
ng g @ngx-storybook/schematics:component input
```

- [x] Implement the input component according to the specification in the Figma reference library

Locate the `Input` component in the [Figma reference library](https://www.figma.com/file/X1JRLUCEp6JnoeKAxRPNeF/?node-id=0%3A1) and implement the `InputComponent`.
Try to figure out the component API on your own!

<details>
<summary>Hint: These are the component inputs</summary>
<div>

`src/app/input/input.component.ts`

```ts
  @Input() inputType: InputType = InputType.text;
  @Input() placeholder: string | undefined;
  @Input() value: string | undefined;
  @Input() id?: string;
```

</div>
</details>

Once you're done, the InputComponent should be accessible through Storybooks controls and look like this:

[[lab-9-input-solution.png]]

- [x] Generate the FormElementComponent

Next, we want to generate a component that wraps the input and adds a label to it. Since it should augment all the properties of the input, make sure to include the same component inputs.

_Hint: This can be checked at compile time by implementing an interface!_

```sh
ng g @ngx-storybook/schematics:component form-element
```

- [x] Implement hover and focus state

Much like the InputComponent, the FormElementComponent has various states. Using the `:host` selector in our SCSS file, we can react to events on the host component (`<app-form-element>`) and style the label accordingly:

```scss
@import "../../styles/colors";
@import "../../styles/typo";

:host {
  display: flex;
  flex-direction: column;

  label {
    @include body-typo();

    cursor: pointer;
    padding-bottom: 10px;
  }

  &:hover,
  &:focus {
    label {
      color: $blue-400;
    }
  }
}
```

- [x] Accessibility: Generate a unique id for each input to make labels clickable

Taking a first step towards accessible components is easy with the FormElementComponent. All we have to do is configure a unique ID that is then used for the `id` attribute of the InputComponent, as well as the `for` attribute of the label. The browser will then do the rest of the work for us and link these elements up, so that screenreaders and keyboard users can access this component and it's respective information more easily.
In modern browsers, we can use `crypto.randomUUID()` to generate a UUID:

```diff
export class FormElementComponent implements OnInit, InputApi {
+  uuid: string;

  @Input() inputType: InputType = InputType.text;
  @Input() placeholder?: string;
  @Input() value?: string;
  @Input() label = 'Input Label';

  constructor() {
+    this.uuid = crypto.randomUUID();
  }

  ngOnInit(): void {}
}
```

Once everything is linked up, your `:hover` and `:focus` should be toggleable by the label and input alike:

[[lab-9-label-link.png]]

- [x] Docs: Set specific argTypes to make controls more convenient

Generally speaking, Storybook does a pretty good job of guessing the right control types from the component's inputs. In some cases, however, we need to help out a little and specify the control types manually.
This can be achieved by using the `argTypes` property on the story:

```ts
export const DefaultInput = Template.bind({});

DefaultInput.args = {};
DefaultInput.argTypes = {
  placeholder: { control: "text" },
  value: { control: "text" },
};
```

This is helpful, when input values are optional and therefore could be undefined. We can then tell Storybook what control we need most often - in this case a simple `text` input.

You might have noticed now, that the text in the input labels looks not very much like the one in Figma. That's because Storybook doesn't know anything about our global `styles.scss` yet. Let's change that!

- [x] add `styles.css` import to `.storybook/preview.js`

`.storybook/preview.js`
```diff
+import "../src/styles.scss";
import { setCompodocJson } from "@storybook/addon-docs/angular";
import docJson from "../documentation.json";
setCompodocJson(docJson);

export const parameters = {
  actions: { argTypesRegex: "^on[A-Z].*" },
  controls: {
    matchers: {
      color: /(background|color)$/i,
      date: /Date$/,
    },
  },
  docs: { inlineStories: true },
};
```

- [x] add a font for the body text in `_typo.scss`

`src/styles/_typo.scss`
```diff
@import "colors";

+body {
+  font-family: "SF Pro Display", Arial, Helvetica, sans-serif;
+}

...
```

# Self check

- [x] The InputComponent with it's `hover` and `focus` states is implemented in Storybook
- [x] The InputComponent's `@Input`'s can be controlled via Storybook
- [x] The FormElementComponent with it's `hover` and `focus` states is implemented in Storybook
- [x] The FormElementComponent's `@Input`'s can be controlled via Storybook

## Solutions

### InputComponent

<details>
<summary>Input HTML file</summary>
<div>

`src/app/input/input.component.html`

```html
<input
  [type]="inputType"
  [placeholder]="placeholder"
  [value]="value"
  [attr.id]="id"
/>
```

</div>
</details>

<details>
<summary>Input SCSS file</summary>
<div>

`src/app/input/input.component.scss`

```scss
@import "../../styles/colors";
@import "../../styles/effects";

:host {
  display: flex;
}

input {
  background: $white;

  height: 40px;

  border: 1px solid $gray-200;
  box-sizing: border-box;
  border-radius: 10px;
  color: $text-color;
  padding: 12px;

  &:hover {
    @include hover-shadow();
  }

  &:focus {
    @include hover-shadow();

    border-color: $blue-400;
    outline: none;
  }
}
```

</div>
</details>

<details>
<summary>Input component file</summary>
<div>

`src/app/input/input.component.ts`

```ts
import { Component, Input, OnInit } from '@angular/core';

export enum InputType {
  button = 'button',
  checkbox = 'checkbox',
  color = 'color',
  date = 'date',
  datetimelocal = 'datetime-local',
  email = 'email',
  file = 'file',
  hidden = 'hidden',
  image = 'image',
  month = 'month',
  number = 'number',
  password = 'password',
  radio = 'radio',
  range = 'range',
  reset = 'reset',
  search = 'search',
  submit = 'submit',
  tel = 'tel',
  text = 'text',
  time = 'time',
  url = 'url',
  week = 'week',
}

export interface InputApi {
  inputType: InputType;
  placeholder?: string;
  value?: string;
}

@Component({
  selector: 'app-input',
  templateUrl: './input.component.html',
  styleUrls: ['./input.component.scss'],
})
export class InputComponent implements OnInit {
  @Input() inputType: InputType = InputType.text;
  @Input() placeholder = 'Input Placeholder';
  @Input() value = '';
  @Input() id?: string;

  constructor() {}

  ngOnInit(): void {}
}
```

</div>
</details>

<details>
<summary>Input module file</summary>
<div>

`src/app/input/input.module.ts`

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { InputComponent } from './input.component';

@NgModule({
  declarations: [InputComponent],
  imports: [CommonModule],
  exports: [InputComponent],
})
export class InputModule {}
```

</div>
</details>

<details>
<summary>Input stories file</summary>
<div>

`src/app/input/input.stories.ts`

```ts
import { InputComponent } from './input.component';
import { Story } from '@storybook/angular';

const Template: Story<InputComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Input',
  component: InputComponent,
};

export const DefaultInput = Template.bind({});

DefaultInput.args = {};
DefaultInput.argTypes = {
  placeholder: { control: 'text' },
  value: { control: 'text' },
};
```

</div>
</details>

### FormElementComponent

<details>
<summary>FormElement HTML file</summary>
<div>

`src/app/form-element/form-element.component.html`

```html
<label [for]="uuid">{{ label }}</label>
<app-input
  [placeholder]="placeholder"
  [inputType]="inputType"
  [value]="value"
  [id]="uuid"
></app-input>
```

</div>
</details>

<details>
<summary>FormElement SCSS file</summary>
<div>

`src/app/form-element/form-element.component.scss`

```scss
@import "../../styles/colors";
@import "../../styles/typo";

:host {
  display: flex;
  flex-direction: column;

  label {
    @include body-typo();

    cursor: pointer;
    padding-bottom: 10px;
  }

  &:hover,
  &:focus {
    label {
      color: $blue-400;
    }
  }
}
```

</div>
</details>

<details>
<summary>FormElement component file</summary>
<div>

`src/app/form-element/form-element.component.ts`

```ts
import { Component, Input, OnInit } from '@angular/core';
import { InputApi, InputType } from '../input/input.component';

@Component({
  selector: 'app-form-element',
  templateUrl: './form-element.component.html',
  styleUrls: ['./form-element.component.scss'],
})
export class FormElementComponent implements OnInit, InputApi {
  uuid: string;

  @Input() inputType: InputType = InputType.text;
  @Input() placeholder: string = 'Form Element Placeholder';
  @Input() value = '';
  @Input() label = 'Input Label';

  constructor() {
    this.uuid = crypto.randomUUID();
  }

  ngOnInit(): void {}
}
```

</div>
</details>

<details>
<summary>FormElement module file</summary>
<div>

`src/app/form-element/form-element.module.ts`

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormElementComponent } from './form-element.component';
import { InputModule } from '../input/input.module';

@NgModule({
  declarations: [FormElementComponent],
  imports: [CommonModule, InputModule],
  exports: [FormElementComponent],
})
export class FormElementModule {}
```

</div>
</details>

<details>
<summary>FormElement stories file</summary>
<div>

`src/app/form-element/form-element.stories.ts`

```ts
import { FormElementComponent } from './form-element.component';
import { moduleMetadata, Story } from '@storybook/angular';
import { FormElementModule } from './form-element.module';

const Template: Story<FormElementComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/FormElement',
  component: FormElementComponent,
  decorators: [
    moduleMetadata({
      imports: [FormElementModule],
    }),
  ],
};

export const DefaultFormElement = Template.bind({});

DefaultFormElement.args = {};
```

</div>
</details>

<details>
<summary>Storybook Config</summary>
<div>

`.storybook/preview.js`

```js
import "../src/styles.scss";
import { setCompodocJson } from "@storybook/addon-docs/angular";
import docJson from "../documentation.json";
setCompodocJson(docJson);

export const parameters = {
  actions: { argTypesRegex: "^on[A-Z].*" },
  controls: {
    matchers: {
      color: /(background|color)$/i,
      date: /Date$/,
    },
  },
  docs: { inlineStories: true },
};
```

</div>
</details>

<details>
<summary>Typo SCSS</summary>
<div>

`src/styles/_typo.scss`

```scss
@import "colors";

body {
  font-family: "SF Pro Display", Arial, Helvetica, sans-serif;
}

// Global typography

@mixin body-typo() {
  font-size: 14px;
  font-style: normal;
  font-weight: 400;
  line-height: 22px;
  letter-spacing: 0em;
  text-align: left;
}

@mixin heading-typo() {
  font-size: 18px;
  font-style: normal;
  font-weight: 400;
  line-height: 21px;
  letter-spacing: 0em;
  text-align: left;
}

@mixin link-typo() {
  font-size: 14px;
  font-style: normal;
  font-weight: 400;
  line-height: 22px;
  text-align: left;
  color: $blue-400;
}

body {
  @include body-typo();
}

h1 {
  @include heading-typo();
}

a {
  @include link-typo();
}
```

</div>
</details>

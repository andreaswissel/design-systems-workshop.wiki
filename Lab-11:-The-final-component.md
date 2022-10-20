_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-10`_

## Lab

This is it! The final strech, the last mile, the finishing line! We will now implement the `LoginComponent` where all the hard work you've done in the last days comes together! 
With everything you've learned so far, you'll now walk a few steps on your own. So some of these action items don't contain all steps. You can always look up the model solution at the end, though.

- [x] Generate and implement a `CardComponent`

This is the background layer of our `LoginComponent`. It should contain a heading element and a slot for content projection.

- [x] Generate and implement a `LoginComponent`

This component composes the components we've built before, to make up the login layout and dispatch the `login()` action, once the button is pressed.

- [x] Use the `FormLayoutComponent` to display and layout the inputs in the `LoginComponent`

We've done this once before - see the `FormLayoutComponent` stories for reference!

[[lab-11-login.png]]

- [x] Access the `InputComponent`s value

This would be done through `ControlValueAccessor` in a real project. For simplicity's sake, we're just passing around the native `input`'s value.

For that, we need to make a few adjustments to our `InputComponent` and `FormElementComponent`:

1. Read the value from the native input

`src/app/input/input.component.html`

```diff
<input
  [type]="type"
  [placeholder]="placeholder"
  [value]="value"
  [attr.id]="id"
+  #input
/>
```

`src/app/input/input.component.ts`

```diff
export class InputComponent implements OnInit {
  @Input() inputType: InputType = InputType.text;
  @Input() placeholder = 'Input Placeholder';
  @Input() value = '';
  @Input() id?: string;
+  @ViewChild('input', { static: false }) input!: ElementRef<HTMLInputElement>;

  constructor() {}

  ngOnInit(): void {}

+  get text(): string {
+    return this.input.nativeElement.value;
+  }
}
```

2. Access the InputComponent value in the FormElementComponent

`src/app/form-element/form-element.component.ts`

```diff
export class FormElementComponent implements OnInit, InputApi {
  uuid: string;
  inputValue = '';

+  @ViewChild(InputComponent, { static: false }) input!: InputComponent;

  @Input() type: InputType = InputType.text;
  @Input() placeholder?: string;
  @Input()
  set value(val: string) {
    this.inputValue = val.length > 0 ? val : '';
  }
  @Input() label = 'Input Label';

  constructor() {
    // @ts-ignore
    this.uuid = crypto.randomUUID();
  }

  ngOnInit(): void {}

+  get text(): string {
+    return this.input.text;
+  }
}
```

- [x] Implement a `LoginService` which will be called by a submit button

To get started, we want to generate a service located in our `LoginModule` directory.

```sh
ng g s login/login
```

Then, we implement a `login` method, which throws an error. In a real world scenario, this would usually

```diff
export class LoginService {
+  login(username: string, password: string): Observable<boolean> {
+    return throwError(() => new Error('Not implemented.'));
+  }
}
```

- [x] Call the `LoginService` on button click

`src/app/login/login.component.html`

```diff
<app-card [title]="'Login'">
  <app-form-layout [columns]="1">
    <app-form-element
      [type]="'text'"
      [label]="'Username'"
      [placeholder]="'jane.doe@gmail.com'"
+      #user
    ></app-form-element>
    <app-form-element
      [type]="'password'"
      [label]="'Password'"
      [placeholder]="'secure123'"
+      #pw
    ></app-form-element>
  </app-form-layout>
  <app-button
    [label]="'Submit'"
+    (click)="login(user.text, pw.text)"
  ></app-button>
</app-card>

```

[[lab-11-login-service.png]]

- [x] Implement a `MockLoginService` which responds true when user matches password

Currently, we're responding with an error whenever someone tries click the button on our `LoginComponent`. In a real world scenario, this would lead to a lot of failed HTTP requests from Storybook users. So let's go ahead and fix that by providing a `MockLoginService` which always responds with a sensible value.

First, we want to generate a mock service. We can generate it just like any other service:

```sh
ng g s login/mocks/mock-login
```

Then, we want to add a method to the service that always responds with some value. I chose to respond with true, whenever the username matches password and false when it doesn't. You can come up with your own solution, though! Here's mine:

```diff
export class MockLoginService {
+  login(username: string, password: string): Observable<boolean> {
+    return of(!!username && username === password);
+  }
}
```

Then, we want to make sure that this service is being used in the stories.

`src/app/login/login.stories.ts`

```diff
import { LoginComponent } from './login.component';
import { moduleMetadata, Story } from '@storybook/angular';
import { LoginModule } from './login.module';
+import { LoginService } from './login.service';
+import { MockLoginService } from './mocks/mock-login.service';

const Template: Story<LoginComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Login',
  component: LoginComponent,
  decorators: [
    moduleMetadata({
      imports: [LoginModule],
+      providers: [
+        {
+          provide: LoginService,
+          useClass: MockLoginService,
+        },
      ],
    }),
  ],
};

export const DefaultLogin = Template.bind({});

DefaultLogin.args = {};
```

[[lab-11-mock-service.png]]

- [x] Bonus level: Polishing

There's a few not-so-pretty spots left in the `LoginComponent`. For example, the input currently shows up with the value `undefined` because we're never checking for this case. Also, the layouting on the `InputComponent` isn't perfect yet.
Can you spot and fix the issues? Try it yourself!

- [x] Bonus level: Implement `ControlValueAccessor`

Just passing the input's value around is fine for testing purposes, but it won't stand the test of time in a real world application. What we really want here is Angular's `ControlValueAccessor`. Try and implement it on your own!
See [the ControlValueAccessor docs](https://angular.io/api/forms/ControlValueAccessor) for reference.



<details>
<summary>Card Component HTML</summary>
<div>

`src/app/card/card.component.html`

```html
<h1>{{ title }}</h1>
<ng-content></ng-content>
```

</div>
</details>

<details>
<summary>Card Component SCSS</summary>
<div>

`src/app/card/card.component.scss`

```scss
@import "../../styles/colors";
@import "../../styles/effects";
@import "../../styles/typo";

:host {
  background-color: $white;
  border: 1px solid $gray-100;

  min-width: 300px;

  border-radius: 10px;
  display: inline-flex;
  flex-direction: column;
  padding: 24px;

  @include elevated-shadow();
}

h1 {
  margin-top: 8px;
  @include heading-typo();
}
```

</div>
</details>

<details>
<summary>Card Component TS</summary>
<div>

`src/app/card/card.component.ts`

```ts
import { Component, Input, OnInit } from '@angular/core';

@Component({
  selector: 'app-card',
  templateUrl: './card.component.html',
  styleUrls: ['./card.component.scss'],
})
export class CardComponent implements OnInit {
  @Input() title?: string;

  constructor() {}

  ngOnInit(): void {}
}
```

</div>
</details>

<details>
<summary>Card Component Stories</summary>
<div>

`src/app/card/card.stories.ts`

```ts
import { CardComponent } from './card.component';
import { Story } from '@storybook/angular';

const Template: Story<CardComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Card',
  component: CardComponent,
};

export const DefaultCard = Template.bind({});

DefaultCard.args = {};
```

</div>
</details>

<details>
<summary>Card Component Module</summary>
<div>

`src/app/card/card.module.ts`

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CardComponent } from './card.component';

@NgModule({
  declarations: [CardComponent],
  imports: [CommonModule],
  exports: [CardComponent],
})
export class CardModule {}
```

</div>
</details>

<details>
<summary>Input Component HTML</summary>
<div>

`src/app/input/input.component.html`

```diff
<input
  [type]="inputType"
  [placeholder]="placeholder"
  [value]="value"
  [attr.id]="id"
  #input
/>
```

</div>
</details>


<details>
<summary>Input Component TS</summary>
<div>

`src/app/input/input.component.ts`

```diff
import { Component, ElementRef, Input, OnInit, ViewChild } from '@angular/core';

export enum InputType {
  button = 'button',
  checkbox = 'checkbox',
  color = 'color',
  date = 'date',
  datetimelocal = 'datetime-local',
...
```

```diff
export class InputComponent implements OnInit {
  @Input() inputType: InputType = InputType.text;
  @Input() placeholder = 'Input Placeholder';
  @Input() value = '';
  @Input() id?: string;

  @ViewChild('input', { static: false }) input!: ElementRef<HTMLInputElement>;

  constructor() {}

  ngOnInit(): void {}

  get text(): string {
    return this.input.nativeElement.value;
  }
}
```

</div>
</details>

<details>
<summary>Input Component HTML</summary>
<div>

`src/app/input/input.component.html`

```ts
<input
  [type]="inputType"
  [placeholder]="placeholder"
  [value]="value"
  [attr.id]="id"
  #input
/>
```

</div>
</details>

<details>
<summary>Login Component HTML</summary>
<div>

`src/app/login/login.component.html`

```html
<app-card [title]="'Login'">
  <app-form-layout [columns]="1">
    <app-form-element
      [inputType]="'text'"
      [label]="'Username'"
      [placeholder]="'jane.doe@gmail.com'"
      #user
    ></app-form-element>
    <app-form-element
      [inputType]="'password'"
      [label]="'Password'"
      [placeholder]="'secure123'"
      #pw
    ></app-form-element>
  </app-form-layout>
  <app-button
    [label]="'Submit'"
    (click)="login(user.text, pw.text)"
  ></app-button>
</app-card>
```

</div>
</details>

<details>
<summary>Login Component SCSS</summary>
<div>

`src/app/login/login.component.scss`

```scss
app-button {
  margin-left: auto;
  margin-top: 30px;
}
```

</div>
</details>

<details>
<summary>Login Component TS</summary>
<div>

`src/app/login/login.component.ts`

```ts
import { Component, OnInit } from '@angular/core';
import { LoginService } from './login.service';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.scss'],
})
export class LoginComponent implements OnInit {
  constructor(private loginService: LoginService) {}

  ngOnInit(): void {}

  login(username: string, password: string) {
    this.loginService
      .login(username, password)
      .subscribe((result) => console.log(result));
  }
}

```

</div>
</details>

<details>
<summary>Login Module</summary>
<div>

`src/app/login/login.module.ts`

```ts
import { CommonModule } from '@angular/common';
import { NgModule } from '@angular/core';
import { ButtonModule } from '../button/button.module';
import { CardModule } from '../card/card.module';
import { FormElementModule } from '../form-element/form-element.module';
import { FormLayoutModule } from '../form-layout/form-layout.module';
import { LoginComponent } from './login.component';
import { LoginService } from './login.service';
import { MockLoginService } from './mocks/mock-login.service';

@NgModule({
  declarations: [LoginComponent],
  imports: [
    CommonModule,
    FormLayoutModule,
    FormElementModule,
    ButtonModule,
    CardModule,
  ],
  exports: [LoginComponent],
})
export class LoginModule {}
```

</div>
</details>

<details>
<summary>Login Stories</summary>
<div>

`src/app/login/login.stories.ts`

```ts
import { LoginComponent } from './login.component';
import { moduleMetadata, Story } from '@storybook/angular';
import { LoginModule } from './login.module';
import { LoginService } from './login.service';
import { MockLoginService } from './mocks/mock-login.service';

const Template: Story<LoginComponent> = (args) => ({
  props: args,
});

export default {
  title: 'Components/Login',
  component: LoginComponent,
  decorators: [
    moduleMetadata({
      imports: [LoginModule],
      providers: [
        {
          provide: LoginService,
          useClass: MockLoginService,
        },
      ],
    }),
  ],
};

export const DefaultLogin = Template.bind({});

DefaultLogin.args = {};
```

</div>
</details>

<details>
<summary>Login Service</summary>
<div>

`src/app/login/login.service.ts`

```ts
import { Injectable } from '@angular/core';
import { Observable, throwError } from 'rxjs';

@Injectable({
  providedIn: 'root',
})
export class LoginService {
  login(username: string, password: string): Observable<boolean> {
    return throwError(() => new Error('Not implemented.'));
  }
}
```

</div>
</details>

<details>
<summary>Login Service Mock</summary>
<div>

`src/app/login/mocks/mock-login.service.ts`

```ts
import { Injectable } from '@angular/core';
import { Observable, of } from 'rxjs';

@Injectable({
  providedIn: 'root',
})
export class MockLoginService {
  login(username: string, password: string): Observable<boolean> {
    return of(!!username && username === password);
  }
}
```

</div>
</details>



